# Lab

## Get the Lamp-stack.zip file on your server

The `lamp-stack.zip` file includes the starter files needed for the lamp stack. This consists of a `/db` folder with the database setup script (`init.sql`) and a `php` folder containing the Docker file and the webpage code (`index.php`)

>!NOTE
> https://champlain.instructure.com/courses/2682758/files/410557267/download?download_frd=1

```bash
scp scp lamp-stack.zip connor@<server-ip>:
ssh connor@<server-ip>
unzip lamp-stack.zip
mv lamp-stack lamp-stack-terraform
cd lamp-stack-terraform
ls -R
```

<img width="372" height="198" alt="image" src="https://github.com/user-attachments/assets/a8d9d44a-d3a2-4ed4-8e5f-92b796d2e06b" />

```bash
lamp-stack-terraform/
├── docker-compose.yml
├── db/
│   └── init.sql
└── php/
    ├── Dockerfile
    └── src/
        └── index.php
```

## Docker Compose File

```bash
nano ~/lamp-stack-terraform/docker-compose.yml
```

```bash
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
    volumes:
      - db_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - lamp-network

  web:
    build:
      context: ./php
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./php/src:/var/www/html
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_USER: appuser
      DB_PASSWORD: apppassword
      DB_NAME: myapp
    networks:
      - lamp-network

volumes:
  db_data:

networks:
  lamp-network:
```

### Start and test it

```bash
docker compose up -d
docker compose ps
curl http://localhost:8080
```

<img width="1196" height="910" alt="image" src="https://github.com/user-attachments/assets/3dbff02c-2745-498d-8795-658519fef542" />

### Tear it down 

```bash
docker compose down -v
```

## Terraform files

Create `main.tf`, `variables.tf`, `outputs.tf`, and `terraform.tfvars`

### main.tf

```bash
nano ~/lamp-stack-terraform/main.tf
```

```bash
# main.tf - LAMP Stack with Terraform (scalable)

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

# --- Singular resources (one per stack) ---

resource "docker_network" "lamp_network" {
  name   = "${var.student_name}-lamp-network"
  driver = "bridge"
}

resource "docker_volume" "db_data" {
  name = "${var.student_name}-db-data"
}

resource "docker_image" "mysql" {
  name = "mysql:8.0"
}

resource "docker_image" "web" {
  name = "${var.student_name}-lamp-web:latest"
  build {
    context    = abspath("${path.module}/php")
    dockerfile = "Dockerfile"
  }
}

resource "docker_container" "db" {
  name  = "${var.student_name}-db"
  image = docker_image.mysql.image_id

  env = [
    "MYSQL_ROOT_PASSWORD=${var.mysql_root_password}",
    "MYSQL_DATABASE=${var.mysql_database}",
    "MYSQL_USER=${var.mysql_user}",
    "MYSQL_PASSWORD=${var.mysql_password}",
  ]

  volumes {
    volume_name    = docker_volume.db_data.name
    container_path = "/var/lib/mysql"
  }

  volumes {
    host_path      = abspath("${path.module}/db/init.sql")
    container_path = "/docker-entrypoint-initdb.d/init.sql"
  }

  networks_advanced {
    name = docker_network.lamp_network.name
  }
}

# --- Scalable resource (multiple instances) ---

resource "docker_container" "web" {
  count = var.web_count

  name  = "${var.student_name}-web-${count.index}"
  image = docker_image.web.image_id

  ports {
    internal = 80
    external = var.web_port + count.index
  }

  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }

  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]

  networks_advanced {
    name = docker_network.lamp_network.name
  }

  depends_on = [docker_container.db]
}
```

### variables.tf

```bash
nano ~/lamp-stack-terraform/variables.tf
```

```bash
# variables.tf - All variable definitions for the LAMP stack

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "web_port" {
  description = "Host port for the web server"
  type        = number
  default     = 8080
}

variable "mysql_root_password" {
  description = "MySQL root password"
  type        = string
  default     = "rootpassword"
  sensitive   = true
}

variable "mysql_database" {
  description = "MySQL database name"
  type        = string
  default     = "myapp"
}

variable "mysql_user" {
  description = "MySQL application user"
  type        = string
  default     = "appuser"
}

variable "mysql_password" {
  description = "MySQL application password"
  type        = string
  default     = "apppassword"
  sensitive   = true
}

variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```

### outputs.tf

```bash
nano ~/lamp-stack-terraform/outputs.tf
```

```bash
output "web_urls" {
  description = "URLs for all web containers"
  value = [
    for i in range(var.web_count) :
    "http://localhost:${var.web_port + i}"
  ]
}

output "container_names" {
  description = "Names of all web containers"
  value       = docker_container.web[*].name
}
```

### terraform.tfvars

```bash
nano ~/lamp-stack-terraform/terraform.tfvars
```

```bash
student_name = "connor"
web_port     = 8080
web_count    = 1
```

### .gitignore

```bash
nano ~/lamp-stack-terraform/.gitignore
```

```bash
terraform.tfvars
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
```

### Tree

```bash
~/lamp-stack-terraform/
├── docker-compose.yml
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── .gitignore
├── db/
│   └── init.sql
└── php/
    ├── Dockerfile
    └── src/
        └── index.php
```

## Deploy, Scale, Destory

### Deploy one web container

```bash
terraform init
terraform plan
terraform apply
docker ps --filter "name=connor"
curl http://localhost:8080
```

<img width="997" height="456" alt="image" src="https://github.com/user-attachments/assets/e0da4789-a975-47b0-8b49-6d24260b2403" />

### Scale to 10

We are scaling the amount of web servers from 6-10. This would be so a site can handle more visitors at once and stay up if the server ever crashes.

```bash
nano ~/lamp-stack-terraform/terraform.tfvars
```
**Change the `web_count` to `10`**

<img width="197" height="64" alt="image" src="https://github.com/user-attachments/assets/adad001e-77b4-45be-82dd-a79cd017d234" />

**Apply the changes**

```bash
terraform apply
docker ps --filter "name=connor"
# Attempt to connect to each of the 10 web servers using each of their different ports
for port in $(seq 8080 8089); do curl -s http://localhost:$port; echo; done
terraform output
```

<img width="886" height="691" alt="image" src="https://github.com/user-attachments/assets/f3ca5534-66b3-4ed6-8f1e-683349feaaed" />

### Scale back to 1

```bash
nano ~/lamp-stack-terraform/terraform.tfvars
```

**Change the `web_count` back to `1`**

<img width="241" height="61" alt="image" src="https://github.com/user-attachments/assets/7eda527f-12e9-44aa-ba97-866ee865f540" />


```bash
terraform apply
```

### Destroy everything

```bash
terraform destroy
docker ps -a --filter "name=connor"
```

<img width="930" height="456" alt="image" src="https://github.com/user-attachments/assets/a724dda2-da06-467b-83aa-2792b804d441" />

## Push to Github

### Copy lamp stack folder into github journal repo

```bash
cp -r ~/lamp-stack-terraform ~/<journal-repo>/
cd ~/<journal-repo>
rm -rf lamp-stack-terraform/.terraform lamp-stack-terraform/terraform.tfstate*
```

### Push it 

```bash
git add lamp-stack-terraform
git commit -m "Add lamp-stack-terraform: LAMP stack in Docker Compose and Terraform with count-based scaling"
git push
```




