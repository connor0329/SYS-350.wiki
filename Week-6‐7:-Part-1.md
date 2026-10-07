# Lab

Enterprise Build

## Create enterprise-build folder and create `main.tf` + `terraform.tfvars`

```bash
mkdir -p ~/enterprise-build
cd ~/enterprise-build
touch main.tf terraform.tfvars
```
### Start of `main.tf` 

```bash
nano ~/enterprise-build/main.tf
```

```bash
# main.tf: Phase 1, providers and student_name

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "docker" {
  # Local Docker daemon on the hypervisor host. No extra config needed.
}

provider "libvirt" {
  uri = "qemu:///system"
}

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```

Tells terraform which three plugins to download and defines the name prefix 

| Plugin | Source | What it does | Why we need it |
|---|---|---|---|
| docker | `kreuzwerker/docker` | Lets Terraform talk to Docker on the server | Creates the three networks and all the containers |
| libvirt | `dmacvicar/libvirt` | Lets Terraform talk to KVM | Creates the VM network, the Ubuntu disks, and all three VMs |
| tls | `hashicorp/tls` | Generates an SSH key pair | The public half goes on the Ubuntu VM at first boot, so you can log in with the private half |

### Initialize and check

```bash
terraform init
terraform validate
```

<img width="612" height="477" alt="image" src="https://github.com/user-attachments/assets/f8454d76-46a4-47cc-ae25-59a6169b3397" />


## Create `.gitignore`

```bash
nano ~/enterprise-build/.gitignore
```

```bash
# .gitignore
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```
