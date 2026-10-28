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