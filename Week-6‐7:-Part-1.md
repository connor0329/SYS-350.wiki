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

## Append `main.tf` 

Append the main config file with settings that `terrafrom.tfvars` will fill in. Also adds a hardware profile for each OS


| Block | What it is | Why we need it |
|---|---|---|
| `variable "services"` | The list of Docker containers, each with an image, a network, ports, and optional environment values | Lets you add or remove a container by editing `terraform.tfvars` instead of `main.tf` |
| `variable "vms"` | The list of VMs, each with an OS type and optional memory and CPU count | Same idea for VMs. It also rejects any OS type other than `win-server`, `win11`, or `ubuntu-server` |
| `variable "networks"` | The list of Docker network names (`devops`, `internal`, `web`) | Each name becomes one network, such as `connor-devops-net` |
| `variable "corp_octet"` | One number that sets the VM network's address range (50 gives 192.168.50.0/24) | Keeps two students on one server from using the same address range |
| `variable "cloud_image_path"` | Where the Ubuntu image is | The Ubuntu VM's disk is built from it |
| `variable "win_server_image_path"` | Where the Windows Server image is | Gets copied to make the Windows Server VM's disk |
| `variable "win11_image_path"` | Where the Windows 11 image is | Gets copied to make the Windows 11 VM's disk |
| `locals` / `os_defaults` | A hardware profile for each OS type: CPU count, memory, disk type, network card, and boot method | Windows and Ubuntu need different virtual hardware, so it's written once here instead of repeated per VM |
| `locals` / `vms` | Combines your `vms` entries with the matching profile | Fills in anything you left out with the profile's default, and converts memory from MB to the unit KVM expects |