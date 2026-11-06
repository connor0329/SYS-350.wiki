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

The `cicd-floci` branch keeps this lab’s work separate from `main`, so your other lab files on `main` stay untouched. It also acts as the pipeline’s trigger, because the workflow only runs when you push to `cicd-floci` or open a pull request into it.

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

| Block or setting | What it does | Why it matters |
|---|---|---|
| `required_providers` | Uses the `hashicorp/aws` provider, version `~> 5.0` | Allows any 5.x update but blocks a jump to a new major version that could break the config |
| `endpoints` | Sends S3, DynamoDB, Lambda, and IAM requests to `http://localhost:4566` | Makes Terraform talk to floci instead of real AWS |
| `access_key` / `secret_key` | Sets both to the dummy value `test` | The provider requires credentials, and floci accepts any value |
| `skip_credentials_validation` | Skips the check that the keys are valid | The fake keys would fail a real AWS check |
| `skip_metadata_api_check` | Skips looking for credentials from an EC2 instance | The credentials are already in the file, and this isn't relying on an AWS server |
| `skip_requesting_account_id` | Skips looking up the AWS account ID | Without it, the provider asks real AWS and Plan fails (Beat 3) |
| `s3_use_path_style` | Puts the bucket name in the URL path instead of the hostname | The hostname version wouldn't resolve locally |
| `variable "student_name"` | Sets the name prefix, which defaults to `student` and must be 2-10 lowercase letters | Keeps resource names consistent and rejects invalid names early |
| `aws_s3_bucket` | Creates the `student-course-website` bucket | Stores the website files |
| `aws_s3_bucket_versioning` | Turns on versioning for the bucket | Keeps older versions of files when they change |
| `aws_s3_bucket_website_configuration` | Sets `index.html` as the home page and `error.html` as the error page | Makes the bucket work as a website |
| `aws_s3_object` (`index`, `error`) | Uploads the two pages from `site/` | `source_hash` lets Terraform notice when a page changes, and `content_type` marks the files as HTML |
| `aws_dynamodb_table` | Creates the `student-course-items` table with `id` as its key | This is the database the pipeline checks for in its verify step |
| `aws_iam_role` | Creates a role that the Lambda service is allowed to use | A Lambda function can't be created without a role |
| `aws_lambda_function` | Creates `student-items-api` from `lambda.zip` | The zip is only read during Apply, so a late build step fails there and not at Plan (Beat 4) |
| `output` blocks | Print the site URL, table name, and function name | Show what was deployed after Apply |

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
HTML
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
HTML
```

#### Lambda 



```python
# The Lambda handler. Keep the h1 text exactly as written.
mkdir ~/sys350-terraform/cicd-floci/lambda
cat > lambda/lambda_function.py <<'PY'
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}
PY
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

## Workflow

GitHub only looks for workflows in `.github/workflows/` at the top of the repo, so it wouldn’t find the file anywhere else. The workflow tells GitHub what to do when you push to `cicd-floci` or open a pull request into it: start a new machine, copy your repo onto it, install Terraform, and check your config for formatting and errors.

```bash
cd ~/sys350-terraform
mkdir -p .github/workflows
```

```yaml
name: Terraform CI/CD

on:
  push:
    branches: [cicd-floci]
  pull_request:
    branches: [cicd-floci]

jobs:
  terraform:
    runs-on: ubuntu-latest
    defaults:
      run: 
        working-directory: cicd-floci 
    steps:
      - name: Check out repository
        uses: actions/checkout@v7

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v4

      - name: Check formatting
        run: terraform fmt -check -recursive 

      - name: Initialize
        run: terraform init -input=false

      - name: Validate configuration
        run: terraform validate -no-color
```

| Line | What it does | Why it's needed |
|---|---|---|
| `name: Terraform CI/CD` | Names the workflow. | Makes it easy to identify in the Actions tab. |
| `on:` | Lists the events that start a run. | Controls when the pipeline runs. |
| `push: branches: [cicd-floci]` | Starts a run when you push to `cicd-floci`. | Limits runs to the lab branch, so pushes to `main` start nothing. |
| `pull_request: branches: [cicd-floci]` | Starts a run when a pull request targets `cicd-floci`. | Checks changes before they're merged. |
| `jobs:` | Lists the jobs in the workflow. | Every workflow needs at least one job. |
| `terraform:` | Names the job. | This is the name shown in the run summary. |
| `runs-on: ubuntu-latest` | Runs the job on a new Ubuntu machine hosted by GitHub. | Gives each run a clean start, with nothing needed on the lab server. |
| `defaults: run: working-directory: cicd-floci` | Starts every `run:` step inside `cicd-floci/`. | The project is in that folder rather than at the top of the repo. I added this; it isn't in the lab. |
| `steps:` | Lists the work in order. | If a step fails, the job stops and the run goes red. |
| `uses: actions/checkout@v7` | Copies the repo onto the machine. | The machine starts without your files. |
| `uses: hashicorp/setup-terraform@v4` | Installs Terraform. | The later steps need the `terraform` command. |
| `run: terraform fmt -check -recursive` | Reports files with messy formatting, without changing them, and fails if it finds any. | Catches formatting problems before anything is deployed. |
| `run: terraform init -input=false` | Downloads the AWS provider and never stops to ask for input. | Terraform needs the provider, and a prompt would hang the run. |
| `run: terraform validate -no-color` | Checks the config for errors and removes color codes from the output. | Catches mistakes like undeclared variables and keeps the log easy to read. |

## The run that never starts

Push an empty commit to `main`, then another to `cicd-floci`, and check the Actions tab after each. Only the `cicd-floci` push started a run, which shows that the workflow’s branch filter ignores pushes to any other branch, so a missing run means the push went to the wrong branch rather than that the pipeline failed.

```bash
# A commit on main, where the branch filter cannot see it
git checkout main
git commit --allow-empty -m "Does this trigger anything?"
git push origin main

# Actions tab: no new run appears for this commit at all.
# Not red. Not green. No run to open.
```

<img width="747" height="353" alt="image" src="https://github.com/user-attachments/assets/f292a9bf-b638-4f9b-a580-f4cdbfc4bb8b" />


```bash
# The same experiment on the branch the workflow watches
git checkout cicd-floci
git commit --allow-empty -m "Now on the lab branch"
git push origin cicd-floci
```


<img width="743" height="705" alt="image" src="https://github.com/user-attachments/assets/6b0b6c27-bb9e-4252-8238-95084b0b41f5" />

## Break it on purpose # 1, Formatting

Break formatting on one line: change `bucket = "${var.student_name}-course-website"` to `bucket="${var.student_name}-course-website"`. Basically just strip the spaces before and after the `=` sign.

```bash
terraform fmt -check -recursive 
```


### Push it 

```bash
git add cicd-floci/main.tf
git commit -m "Break formatting on purpose"
git push
```

<img width="760" height="758" alt="image" src="https://github.com/user-attachments/assets/bd339fa9-2754-4012-a401-05bb219604a0" />

### Fix it 

`terraform fmt` puts the spacing back for you

```bash
cd cicd-floci
terraform fmt
cd ..
git add cicd-floci/main.tf
git commit -m "Fix formatting"
git push
```

<img width="753" height="548" alt="image" src="https://github.com/user-attachments/assets/e0151d27-c6c9-4f55-a05d-f384d0fc629e" />

## Break it on purpose # 2, validation

Change one occurrence of `var.student_name` to `var.student_nam`

```bash
terraform validate -no-color
```

<img width="713" height="114" alt="image" src="https://github.com/user-attachments/assets/a3524fd9-d7cf-4638-8097-b32b11298163" />


### Push it 

```bash
git add cicd-floci/main.tf
git commit -m "Break variable name on purpose"
git push
```

<img width="756" height="849" alt="image" src="https://github.com/user-attachments/assets/030ccde2-fc61-40e4-a405-0d052d1f53fd" />

### Fix it 

Change `var.student_nam` back to `var.student_name`, then push

```bash
git add cicd-floci/main.tf
git commit -m "Fix variable name"
git push
```

<img width="752" height="538" alt="image" src="https://github.com/user-attachments/assets/948818ab-47a9-49e0-8068-a3a03bf3ee36" />

## Appending floci to the Pipeline

Add the below steps to `cicd.yml`

```bash
nano ~/sys350-terraform/.github/workflows/cicd.yml
```

```bash
      - name: Start floci
        run: |
          docker run -d --name floci -p 4566:4566 \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -e FLOCI_SERVICES_UI_ENABLED=false \
            floci/floci:latest
          echo "Waiting for floci..."
          for i in $(seq 1 30); do
            if curl -sf http://localhost:4566/_floci/health > /dev/null; then
              echo "floci is healthy"
              exit 0
            fi
            sleep 2
          done
          echo "floci did not become healthy in time" >&2
          exit 1

      - name: Plan
        run: terraform plan -no-color -input=false -out=tfplan
```

| Config | What it does |
|---|---|
| `name: Start floci` | Adds the step that starts the AWS emulator inside the runner. |
| `docker run -d` | Starts the container in the background so the step can continue. |
| `--name floci` | Names the container `floci`. |
| `-p 4566:4566` | Makes floci reachable at `localhost:4566`, the address used in `main.tf`. |
| `-v /var/run/docker.sock:/var/run/docker.sock` | Gives floci access to Docker so it can start the container that runs the Lambda function. |
| `-e FLOCI_SERVICES_UI_ENABLED=false` | Turns off floci's web console so it doesn't download a second image at startup. |
| `floci/floci:latest` | Sets the image to run. |
| `for i in $(seq 1 30); do` | Repeats the health check up to 30 times. |
| `curl -sf http://localhost:4566/_floci/health > /dev/null` | Checks whether floci is ready and discards the response. `-s` hides progress output, and `-f` makes curl fail on an HTTP error. |
| `sleep 2` | Waits 2 seconds between checks, giving floci up to about 60 seconds to start. |
| `exit 0` | Passes the step as soon as floci is healthy. |
| `exit 1` | Fails the step if floci never becomes healthy, so Plan doesn't run. |
| `>&2` | Sends the failure message to the error output. |
| `name: Plan` | Adds the step that works out what Terraform would create. |
| `terraform plan` | Compares the config with the current state and lists the changes. |
| `-no-color` | Removes color codes so the Actions log is easier to read and search. |
| `-input=false` | Stops Terraform from asking for input, which would hang the job. |
| `-out=tfplan` | Saves the plan to a file named `tfplan` so the Apply step in Lesson 5 can use that exact plan. |

### Push it 

```bash
cd ~/sys350-terraform
git add .github/workflows/cicd.yml
git commit -m "Add Start floci and Plan steps"
git push
```

<img width="747" height="911" alt="image" src="https://github.com/user-attachments/assets/42b0e26a-d7f1-432c-88d2-fd4687478917" />

### Break it on purpose # 3, Missing skip flag

**File:** `main.tf`

Delete the `skip_requesting_account_id = true` line from the provider block

### Push it 

```bash
git add cicd-floci/main.tf
git commit -m "Remove skip_requesting_account_id on purpose"
git push
```

<img width="757" height="907" alt="image" src="https://github.com/user-attachments/assets/8772ad26-ba80-46c5-95ee-010bb1a017cd" />

Check **formatting**, **Initialize**, and **Validate configuration** should pass because the config is still well formed, but Plan goes red. Without that line, Terraform asks real AWS who owns the fake test credentials, and AWS rejects them

### Fix it 

Put the line back in the same spot

<img width="701" height="653" alt="image" src="https://github.com/user-attachments/assets/42d0e1bc-f0a8-4460-b592-ca058b471984" />

```bash
git add cicd-floci/main.tf
git commit -m "Restore skip_requesting_account_id"
git push
```

<img width="759" height="605" alt="image" src="https://github.com/user-attachments/assets/a64ebbd9-4c82-44d8-96b3-f8854e1adfa1" />


## Apply + Verify 











