# Lab

## Installing Floci

Floci is a program that runs in a single Docker container and pretends to be Amazon Web Services on your own server. Tools like Terraform and the aws CLI can’t tell the difference, so you can build S3 buckets, databases, and virtual servers without an AWS account or paying anything

### Create n directory

```bash
mkdir ~/sys350-terraform/floci-aws
cd ~/sys350-terraform/floci-aws
nano docker-compose.yml
```

### Docker compose

```bash
# docker-compose.yml
services:
  floci:
    image: floci/floci:latest
    ports:
      - "4566:4566"
      - "7001:7001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLOCI_SERVICES_UI_ENABLED=false
```

### Spin it up + Check

```bash
docker compose up -d
curl http://localhost:4566/_floci/health
```

## Terraform Config

```bash
nano ~/sys350-terraform/floci-aws/main.tf
```

```bash
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"

  # Point at floci instead of real AWS
  endpoints {
    s3      = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda  = "http://localhost:4566"
    iam     = "http://localhost:4566"
  }

  # Use dummy credentials for local testing
  access_key = "test"
  secret_key = "test"

  # Skip real AWS validation
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  # Required for S3 path-style access
  s3_use_path_style = true
}
```

| Setting | Why it's there |
|---|---|
| `endpoints` | Sends each service's API calls to floci instead of Amazon. Any service not listed here would go to real AWS, which is why later lessons add `ec2` and `rds`. |
| `access_key`/`secret_key = "test"` | floci accepts any credentials, but the provider refuses to run without some. |
| `skip_*` flags | Stop the provider from checking these credentials with real AWS, which would fail. |
| `s3_use_path_style` | Uses `localhost:4566/bucket-name` instead of `bucket-name.localhost`, which wouldn't resolve. |


## Create a static website Part 1

### Making the website files 

```bash
# Create the site directory
mkdir ~/sys350-terraform/floci-aws/site

# The page served for the index document

cat > site/index.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>SYS-350 Course Site</title></head>
<body>
  <h1>Hello from S3!</h1>
  <p>This file lives on disk and is uploaded by Terraform.</p>
</body>
</html>
HTML

# The page the website configuration names as the error document

cat > site/error.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>404 - Not Found</title></head>
<body>
  <h1>404 - Page Not Found</h1>
  <p>The requested key does not exist in this bucket.</p>
</body>
</html>
HTML
```

## Additional Terraform configuration #2

```bash
# Create the S3 bucket
resource "aws_s3_bucket" "website" {
  bucket = "my-course-website"
}

# Enable versioning
resource "aws_s3_bucket_versioning" "website" {
  bucket = aws_s3_bucket.website.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Configure static website hosting
resource "aws_s3_bucket_website_configuration" "website" {
  bucket = aws_s3_bucket.website.id
  index_document {
    suffix = "index.html"
  }
  error_document {
    key = "error.html"
  }
}

# Upload the local files to the bucket
resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.website.id
  key          = "index.html"
  source       = "${path.module}/site/index.html"
  source_hash  = filemd5("${path.module}/site/index.html")
  content_type = "text/html"
}

# The website configuration points error_document at this key
resource "aws_s3_object" "error" {
  bucket       = aws_s3_bucket.website.id
  key          = "error.html"
  source       = "${path.module}/site/error.html"
  source_hash  = filemd5("${path.module}/site/error.html")
  content_type = "text/html"
}
```

| Resource | What it does |
|---|---|
| `aws_s3_bucket` | Creates the bucket, the container that holds the files. |
| `aws_s3_bucket_versioning` | Keeps old copies of a file when you overwrite it. |
| `aws_s3_bucket_website_configuration` | Tells S3 which file to serve as the home page (`index.html`) and which to serve on errors (`error.html`). |
| `aws_s3_object` (index) | Uploads `site/index.html` into the bucket. |
| `aws_s3_object` (error) | Uploads `site/error.html` into the bucket. |
| `source` | Points Terraform at the file on disk, so page content stays in files instead of in the HCL. |
| `source_hash` | The file's MD5 checksum. If you edit a page, the next plan sees the change and re-uploads it. |
| `content_type` | Labels the file as `text/html` so browsers show it as a page instead of downloading it. |

### Deploy and test

```bash
terraform init
terraform apply -auto-approve

# Both objects should be in state
terraform state list | grep aws_s3_object
aws_s3_object.error
aws_s3_object.index

# Test the website (path-style access)
curl http://localhost:4566/my-course-website/index.html
curl http://localhost:4566/my-course-website/error.html

# Test with virtual-hosted-style (Host header)
curl -H "Host: my-course-website.s3.amazonaws.com" \
     http://localhost:4566/
```

<img width="1468" height="586" alt="image" src="https://github.com/user-attachments/assets/cf0683ae-edfe-4e2d-b3e8-234b5744577e" />

## DynamoDB + Lamba

`DynamoDB`: Amazon’s managed NoSQL database. It stores data as items in a table, and each item is looked up by a key (here, id). There are no fixed columns or SQL, and AWS handles the servers and scaling for you  

`Lamba`: Amazon’s serverless functions. You upload code, and AWS runs it only when something triggers it, like a web request or a new file. There’s no server for you to manage, and you pay only for the time the code actually runs.

### Package the Lamba function

```bash
# The handler file (handler = lambda_function.lambda_handler)

mkdir ~/sys350-terraform/floci-aws/lamba
cat > lambda/lambda_function.py <<'PY'
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}
PY

# Zip it into lambda.zip next to main.tf
cd lambda && zip ../lambda.zip lambda_function.py
cd ..
``` 

### Additional terraform configuration #3

```bash
nano ~/sys350-terraform/floci-aws/main.tf
```

```bash
# DynamoDB Table
resource "aws_dynamodb_table" "items" {
  name         = "CourseItems"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

# IAM role for the Lambda execution
resource "aws_iam_role" "lambda" {
  name = "lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

# Lambda Function
resource "aws_lambda_function" "api" {
  function_name = "items-api"
  role          = aws_iam_role.lambda.arn
  runtime       = "python3.12"
  handler       = "lambda_function.lambda_handler"
  filename      = "${path.module}/lambda.zip"
}
```

| Resource | What it does |
|---|---|
| `aws_dynamodb_table` | A NoSQL table called `CourseItems`. Every row needs an `id`, and `"S"` means `id` is a string. `PAY_PER_REQUEST` means you don't have to set a capacity up front. |
| `aws_iam_role` | A role the Lambda service is allowed to take on. A function can't run without one. |
| `aws_lambda_function` | Uploads `lambda.zip` and runs it on Python 3.12. `handler` says which file and function to call: `lambda_function.py` and `lambda_handler()`. |

### Verify resources 

```bash
terraform apply -auto-approve

# Check floci health (shows all services)
curl http://localhost:4566/_floci/health | python3 -m json.tool

# Point the AWS CLI at floci with dummy credentials
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1

# List DynamoDB tables
aws dynamodb list-tables --endpoint-url http://localhost:4566
```

<img width="951" height="870" alt="image" src="https://github.com/user-attachments/assets/66be7e97-f1cb-4ebd-899d-ce10715579f1" />

## EC2 Instances

An `EC2 instance` is a virtual server you rent from AWS: you pick an image (the OS) and a size, and it boots for you to log into and run software. Here, floci fakes that by running each “instance” as a Docker container on your lab server, so your Terraform launches, replaces, and SSHes into it exactly as it would on real AWS.

### Additional terraform configuration #4

```bash
nano ~/sys350-terraform/floci-aws/main.tf
```

Add `ec2` to the `endpoints` block in your provider configuration 

```bash
  endpoints {
    s3      = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda  = "http://localhost:4566"
    iam     = "http://localhost:4566"
    # New for this lesson:
    ec2     = "http://localhost:4566"
  }
```

### Additional terraform configuration #5 (AMI lookup)

```bash
nano ~/sys350-terraform/floci-aws/main.tf
```

An `AMI` (Amazon Machine Image) is the base OS image an EC2 instance boots from, like an ISO or template for a VM. The lookup is a data block that searches for an existing image matching your filter, here the newest Amazon Linux 2023, and gives you its ID, so you don’t have to hardcode one.

```bash
# Look up the latest Amazon Linux 2023 AMI
data "aws_ami" amazon_linux {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023*-kernel-*-x86_64"]
  }
}
```

### Security Group and Instance 

```bash
nano ~/sys350-terraform/floci-aws/main.tf
```

Create a security group that allows inbound HTTP, then launch an instance using the resolved AMI:

```bash
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow HTTP"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]

  tags = {
    Name = "test-web"
  }
}
```

### Deploy and verify

```bash
terraform apply -auto-approve

# Check instance state from Terraform
terraform state show aws_instance.web | grep -E "instance_state|public_ip|private_ip"

# Inspect with the AWS CLI pointed at floci
aws ec2 describe-instances --endpoint-url http://localhost:4566

# Find the instance's backing container (named <floci-container-name>-ec2-i-<instance-id>)
docker ps | grep ec2-i-
docker exec <container-id> cat /etc/os-release
```

<img width="1470" height="363" alt="image" src="https://github.com/user-attachments/assets/4c328a60-44a3-4062-872c-c141e224f2c6" />

### SSH into the instance 

#### Generate key pair

```bash
cd ~/sys350-terraform/floci-aws
ssh-keygen -t ed25519 -f lab-key -N ""
```

#### Additional terraform configuration #6 (Appending key pair)

```bash
resource "aws_key_pair" "lab" {
  key_name   = "lab-key"
  public_key = file("${path.module}/lab-key.pub")
}
```
In `main.tf`, specifically, `aws_instance.web`, add:
  `key_name = aws_key_pair.lab.key_name`

<img width="446" height="160" alt="image" src="https://github.com/user-attachments/assets/2dd4aaeb-4fec-4bec-96da-ed2f7c525101" />

### Apply + Verify

```bash
# Find the instance's backing container and its SSH port
terraform apply -auto-approve
docker ps | grep ec2-i-
docker port floci-ec2-i-<instance-id>
```

<img width="1466" height="114" alt="image" src="https://github.com/user-attachments/assets/3fca663c-c62e-4b7d-b42c-366436f7b83e" />

### SSH into the instance

```bash
ssh -i lab-key -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/dev/null -p 2200 root@localhost
cat /etc/hostname
cat /etc/os-release | head -2
```

<img width="1063" height="286" alt="image" src="https://github.com/user-attachments/assets/1f9e81c4-a02c-44c4-b9a1-3404b591d02c" />

## RDS Databases

`RDS` is AWS’s managed database service: you ask for a database like Postgres or MySQL, and AWS runs the server, backups, and patching for you. In this lab, floci stands in for AWS, so your Terraform’s aws_db_instance starts a real Postgres container on your server that you connect to with psql and query like any real database.

### Additional terraform configuration #7 (RDS endpoint addition + PostgreSQL instance)

```bash
nano ~/sys350-terraform/floci-aws/nano.tf
```

```bash
# Add rds to the endpoints block
  endpoints {
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    iam      = "http://localhost:4566"
    ec2      = "http://localhost:4566"
    # New for this lesson:
    rds      = "http://localhost:4566"
  }

# Create a PostgreSQL database
resource "aws_db_instance" "postgres" {
  identifier     = "student-postgres"
  engine         = "postgres"
  engine_version = "16.3"
  instance_class = "db.t3.micro"

  allocated_storage = 20
  db_name           = "appdb"
  username          = "admin"
  password          = "StudentPass123!"

  skip_final_snapshot = true
}

# Output the endpoint so you know where to connect
output "db_endpoint" {
  value = aws_db_instance.postgres.endpoint
}
```

### Apply + Check status and read endpoint

```bash
terraform apply

# Watch the status until it reports available
aws rds describe-db-instances --endpoint-url http://localhost:4566

# Read the connection details from Terraform output
terraform output db_endpoint
```

<img width="548" height="53" alt="image" src="https://github.com/user-attachments/assets/21ee6d86-3419-49af-a250-0219a9341996" />

### Connect and run queries 

```bash
# Connect with psql (port 7001 is mapped to the host in Lesson 2)
docker run --rm -i --network host postgres:16-alpine \
  psql "host=127.0.0.1 port=7001 user=admin dbname=appdb password=StudentPass123!"
```

#### Running the queries

Once connected, you have a real PostgreSQL 16 container. Create a table, insert rows, and query them

```sql
-- Create a table
CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  name VARCHAR(50),
  enrolled DATE DEFAULT CURRENT_DATE
);

-- Insert rows
INSERT INTO students (name) VALUES ('Alice'), ('Bob');

-- Query them back
SELECT * FROM students;
```

<img width="767" height="542" alt="image" src="https://github.com/user-attachments/assets/ed299152-1c6e-4066-9ccc-9a483c9705d0" />

## PHP + Apache on EC2


```bash
nano ~/sys350-terraform/floci-aws/main.tf
```

```bash
resource "aws_instance" "php" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]

  # user_data runs inside the container at boot
  user_data = <<-EOF
              #!/bin/bash
              dnf install -y httpd php php-mysqlnd
              cat > /var/www/html/index.php <<'PHP'
              <?php
              echo "<h1>Hello from PHP " . phpversion() . " on Apache</h1>";
              ?>
              PHP
              mkdir -p /run/php-fpm
              /usr/sbin/php-fpm --nodaemonize &
              sleep 1
              sed -i 's/^Listen 80$/Listen 8080/' /etc/httpd/conf/httpd.conf
              /usr/sbin/httpd
              echo "PHP-APP-READY" > /tmp/php-ready
              EOF

  tags = {
    Name = "php-web"
  }
}
```

| Line | What it does |
|---|---|
| `dnf install -y httpd php php-mysqlnd` | Installs Apache, PHP, and PHP's MySQL driver. |
| `cat > ... <<'PHP'` | Writes `index.php`, a page that prints the PHP version. |
| `mkdir -p /run/php-fpm` + `php-fpm --nodaemonize &` | Starts PHP-FPM, the program that actually runs `.php` files, in the background. Apache passes PHP requests to it. |
| `sed ... Listen 8080` | Moves Apache from port 80 to 8080. Inside the container, floci's metadata service already holds port 80. |
| `/usr/sbin/httpd` | Starts Apache by its full path. The container has no `systemctl`. |
| `echo PHP-APP-READY > /tmp/php-ready` | Leaves a marker file so you can tell the script finished. |

### Deploy and verify

```bash
terraform apply

# Wait about 45 seconds for user_data to run, then find the container
docker ps | grep ec2-i-

# Confirm the marker file exists (user_data finished)
docker exec <container-id> cat /tmp/php-ready

# Verify the PHP page is served
docker exec <container-id> curl -s http://localhost:8080/
```

<img width="1470" height="399" alt="image" src="https://github.com/user-attachments/assets/fc49ac65-709b-49fc-8e7e-d444f676df50" />

## Github .gitignore and push

```bash
nano ~/sys350-terraform/floci-aws/.gitignore
```

**Add** this line :  `lab-key`

```bash
git add floci-aws
git commit -m "Module 8 enrichment: local AWS with floci"
git push
```

## Cleanup

```bash
cd floci-aws
terraform destroy
docker compose down
docker ps -a | grep ec2-i-     # should print nothing
```

<img width="680" height="590" alt="image" src="https://github.com/user-attachments/assets/378d4b70-8daf-4659-b81b-119b030c8356" />

