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


### AppArmor fix 

```bash
# Set security_driver = "none" (uncomment or add the line)
sudo nano /etc/libvirt/qemu.conf

sudo systemctl restart libvirtd
```

### Create the .tfvars

Stores the personal values for variables in `mainlibvirt.tf`, specifically `student_name` 

```bash
nano ~/sys350-terraform/libvirt/terraform.tfvars
```

### Create mainlibvirt.tf

File that tells terraform how to build your KVM setup automatically. Creates the virtual network, storage folder, Ubuntu disk, and the VM.

```bash
nano ~/sys350-terraform/libvirt/main-libvirt.tf
```

**Should contain**

```bash
# All resource names use ${var.student_name}- prefix for shared server isolation

terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

# Shared server: your student identifier prefixes all resource names
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "vm_memory" {
  description = "VM memory in KiB"
  type        = number
  default     = 1048576 # 1 GB
}

variable "vm_vcpu" {
  description = "Number of virtual CPUs"
  type        = number
  default     = 4
}

# Network (replaces virsh net-define lan.xml + virsh net-start lan)
resource "libvirt_network" "lan" {
  name      = "${var.student_name}-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [
    {
      address = "192.168.100.1"
      prefix  = 24
      family  = "ipv4"

      dhcp = {
        ranges = [
          {
            start = "192.168.100.100"
            end   = "192.168.100.254"
          }
        ]
      }
    }
  ]
}

# Storage pool (replaces virsh pool-define-as default dir /var/lib/libvirt/images)
# The permissions block ensures QEMU can read the images directory
resource "libvirt_pool" "default" {
  name = "${var.student_name}-default"
  type = "dir"

  target = {
    path = "/var/lib/libvirt/images"
    permissions = {
      owner = 64055
      group = 64055
      mode  = "0750"
    }
  }
}

# Base image (replaces wget + manual qcow2 download)
resource "libvirt_volume" "ubuntu_base" {
  name = "${var.student_name}-ubuntu-base.qcow2"
  pool = "${var.student_name}-default"
  target = {
    format = {
      type = "qcow2"
    }
  }

  create = {
    content = {
      url = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
    }
  }

  depends_on = [libvirt_pool.default]
}

# VM disk (replaces virt-install --disk)
resource "libvirt_volume" "ubuntu_disk" {
  name     = "${var.student_name}-ubuntu-server.qcow2"
  pool     = libvirt_pool.default.name
  capacity = 42949672960 # 40 GB

  target = {
    format = {
      type = "qcow2"
    }
  }

  backing_store = {
    path = libvirt_volume.ubuntu_base.path
    format = {
      type = "qcow2"
    }
  }
}

# VM domain (replaces virt-install + virsh define)
resource "libvirt_domain" "ubuntu_server" {
  name   = "${var.student_name}-ubuntu-server"
  memory = var.vm_memory
  vcpu   = var.vm_vcpu
  type   = "kvm"

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = "${var.student_name}-default"
            volume = libvirt_volume.ubuntu_disk.name
          }
        }
        target = {
          bus = "virtio"
          dev = "vda"
        }
        driver = {
          type = "qcow2"
        }
      }
    ]

    interfaces = [
      {
        type  = "network"
        model = { type = "virtio" }
        source = {
          network = {
            network = libvirt_network.lan.name
          }
        }
      }
    ]

    graphics = [
      {
        vnc = {
          auto_port = true
          listen    = "127.0.0.1"
        }
      }
    ]
  }

  running = true
}

output "network_address" {
  value = "Network '${libvirt_network.lan.name}' CIDR: 192.168.100.0/24, Gateway: 192.168.100.1"
}

output "vm_name" {
  value = libvirt_domain.ubuntu_server.name
}
```

### Deploy it 

```bash
cd ~/sys350-terraform/libvirt
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

### Collect the evidence 

```bash
# VM running with your prefix
virsh list --all

# All 5 resources tracked in state
terraform state list

# Network, pool, and volumes exist
virsh net-list --all
virsh pool-list --all
virsh vol-list yourname-default

# Shows the DHCP config in the network definition
virsh net-dumpxml connor-lan
```

<img width="827" height="656" alt="image" src="https://github.com/user-attachments/assets/5bd80a1a-ef24-412b-abc0-434ceecc48a3" />

### Commit everything

```bash
cd ~/sys350-terraform
git add libvirt/main-libvirt.tf
git commit -m "Add Terraform libvirt stack: NAT network with DHCP, storage pool, base and backing volumes, Ubuntu VM"
git push
```

