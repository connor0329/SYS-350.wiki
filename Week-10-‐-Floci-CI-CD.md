# Lab

## Project Layout

<your-repo>/
|-- main.tf
|-- .gitignore
|-- site/
|   |-- index.html
|   `-- error.html
`-- lambda/
    `-- lambda_function.py

## Pre flight

```bash
cd ~/sys350-terraform
git checkout main && git pull
git remote -v
echo "lambda.zip" >> ../.gitignore
```

## Create the lab branch and folder

```bash
git checkout -b cicd-floci
mkdir cicd-floci && cd cicd-floci
```

## Create the project files

Run from inside `cicd-floci/`.

`main.tf`:

```hcl
# main.tf: S3 site + DynamoDB + Lambda against floci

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
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    iam      = "http://localhost:4566"
  }

  # Dummy credentials for local testing
  access_key = "test"
  secret_key = "test"

  # Skip real AWS validation
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  # Required for S3 path-style access
  s3_use_path_style = true
}

variable "student_name" {
  type        = string
  description = "Short lowercase name used to prefix every resource"
  default     = "student"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

resource "aws_s3_bucket" "website" {
  bucket = "${var.student_name}-course-website"
}

resource "aws_s3_bucket_versioning" "website" {
  bucket = aws_s3_bucket.website.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_website_configuration" "website" {
  bucket = aws_s3_bucket.website.id
  index_document {
    suffix = "index.html"
  }
  error_document {
    key = "error.html"
  }
}

resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.website.id
  key          = "index.html"
  source       = "${path.module}/site/index.html"
  source_hash  = filemd5("${path.module}/site/index.html")
  content_type = "text/html"
}

resource "aws_s3_object" "error" {
  bucket       = aws_s3_bucket.website.id
  key          = "error.html"
  source       = "${path.module}/site/error.html"
  source_hash  = filemd5("${path.module}/site/error.html")
  content_type = "text/html"
}

resource "aws_dynamodb_table" "items" {
  name         = "${var.student_name}-course-items"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "lambda" {
  name = "${var.student_name}-lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "api" {
  function_name = "${var.student_name}-items-api"
  role          = aws_iam_role.lambda.arn
  runtime       = "python3.12"
  handler       = "lambda_function.lambda_handler"
  filename      = "${path.module}/lambda.zip"
}

output "site_url" {
  value = aws_s3_bucket_website_configuration.website.website_endpoint
}

output "table_name" {
  value = aws_dynamodb_table.items.name
}

output "function_name" {
  value = aws_lambda_function.api.function_name
}
```

### Site and Lambda files:

#### Site

```bash
mkdir ~/sys350-terraform/cicd-floci/site
```

```html
cat > site/index.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>SYS-350 Course Site</title></head>
<body>
  <h1>Hello from S3</h1>
  <p>Deployed by Terraform from a GitHub Actions run.</p>
</body>
</html>
```

```html
cat > site/error.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>404 - Not Found</title></head>
<body>
  <h1>404 - Page Not Found</h1>
  <p>The requested key does not exist in this bucket.</p>
</body>
</html>
```

#### Lambda 

```python
# The Lambda handler. Keep the h1 text exactly as written.
mkdir ~/sys350-terraform/cicd-floci/lambda
cat > lambda/lambda_function.py <<'PY'
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}
```

Add `lambda.zip` to the top-level `.gitignore` and create the lock file:

```bash
echo "lambda.zip" >> ../.gitignore
terraform init
```

## First push

```bash
cd ~/sys350-terraform
git add .gitignore cicd-floci
git status
git commit -m "Terraform project: S3 site, DynamoDB, Lambda"
git push -u origin cicd-floci
```


