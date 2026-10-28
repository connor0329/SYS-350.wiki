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

## 

