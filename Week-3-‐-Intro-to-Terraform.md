# Lab

## Prep

### Install Terraform

Terraform is a tool that is used to build and manage VMs, containers, and networks using configuration files that you write, instead of executing commands. You describe what you want and Terraform will compare that to what already exists. It then creates, changes, or deletes things to match what you want. 

```bash
sudo snap install terraform --classic
```

### Clear Week 1 Leftovers

```bash
docker rm -f web-server-restored
```

<img width="589" height="34" alt="image" src="https://github.com/user-attachments/assets/0092d1d5-6419-4883-8201-e9fa1030c11e" />


## Setup Project Folders and Git Repo

```bash
mkdir -p ~/sys350-terraform/docker ~/sys350-terraform/libvirt
cd ~/sys350-terraform
git init
git branch -M main
```

* `mkdir` command gives docker and libvirt configs their own folders
* `git init` turns the `sys350-terraform` into a git repo so changes to files are tracked 

### Create a .gitignore

A `.gitignore` is a text file in a Git repo that lists files and folders Git will not track. This can contain passwords, log files and build output.

```bash
nano ~/sys350-terraform/.gitignore
```

It should contain

```bash
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
!example.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

Commit the `.gitignore`

```bash
git add .gitignore
git commit -m "Add .gitignore to exclude Terraform state, provider cache, and tfvars"
git push -u origin main
```

## Terraform Docker Code

### Create the .tfvars

The `.tfvars` file holds values for variables like `student_name` and `host_port` as the server is being shared amongst 2 students

```bash
nano ~/sys350-terraform/docker/terraform.tfvars
``` 

<img width="239" height="96" alt="image" src="https://github.com/user-attachments/assets/4de493ac-08cd-4973-b3a8-564a7d0d6847" />


### Create main.tf

This is the file where you describe how you want the infrastructure to be built in terraform. You write down what should exist and terraform creates it.

```bash
nano ~/sys350-terraform/docker/main.tf
```

**Should look like this**

```bash
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

# Shared server: your student identifier prefixes all resource names
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "host_port" {
  description = "Port on the host (coordinate with your partner)"
  type        = number
  default     = 8080
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}

resource "docker_volume" "web_data" {
  name = "${var.student_name}-nginx-html"
}

resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.host_port
  }

  networks_advanced {
    name = docker_network.lan.name
  }

  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}

output "container_ip" {
  value = docker_container.web_server.network_data[0].ip_address
}
```

### Deploying it 


```bash
cd ~/sys350-terraform/docker

# Download the provider, tidy formatting, check for errors
terraform init
terraform fmt
terraform validate

# Preview, then create (type "yes")
terraform plan
terraform apply
```

### Confirm everything is working 

<img width="1421" height="689" alt="image" src="https://github.com/user-attachments/assets/d7bf5340-1355-4dd7-9afc-4c555fc3b829" />

**This shows from top to bottom**

* The container is running with my prefix (connor)
* All 4 resources tracked in state 
* Volume is mounted to the container
* Port mapping works 

### Commit it 

```bash
cd ~/sys350-terraform
git add docker/main.tf
git commit -m "Add Terraform Docker stack: nginx image, network, volume, and container with student_name prefix"
```

## Terraform libvirt Code









