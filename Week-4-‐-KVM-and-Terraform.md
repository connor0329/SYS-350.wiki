# Lab

## Download Images 

```bash
sudo mkdir -p /opt/images
sudo wget http://192.168.3.205:3000/win2k25.qcow2 -O /opt/images/win2k25.qcow2
sudo wget http://192.168.3.205:3000/win11.qcow2 -O /opt/images/win11.qcow2
```

<img width="393" height="63" alt="image" src="https://github.com/user-attachments/assets/dc116a61-0678-4df0-9cce-1d16abb2d1c6" />

## Create folder structure as well as adding new directory to Github repo

```bash
cd ~/sys350-terraform
mkdir -p sys350-infra/windows-server sys350-infra/windows-client
cd sys350-infra/windows-server
```

## Windows Server

### Create main.tf for the Windows Server 

```bash
nano ~/sys350-terraform/sys350-infra/windows-server/main.tf
```

This is the file the builds the Windows Sever VM

```bash
# main.tf - Windows Server 2025 via libvirt provider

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

# Copy the base image into the storage pool on apply, remove on destroy
resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }

  provisioner "local-exec" {
    command = "sudo cp ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}

# Create the VM
resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  type        = "kvm"
  autostart   = true

  cpu = {
    mode = "host-passthrough"
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  features = {
    acpi = true
    apic = {}
  }

  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }
        driver = {
          type = "qcow2"
        }
        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]

    interfaces = [
      {
        source = {
          network = {
            network = "default"
          }
        }
        model = {
          type = "e1000e"
        }
      }
    ]

    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]

    serials = [
      {
        type = "pty"
      }
    ]

    consoles = [
      {
        type = "pty"
        target = {
          type = "serial"
          port = 0
        }
      }
    ]
  }

  depends_on = [
    terraform_data.disk
  ]
}
```

### Create variables.tf

```bash
nano ~/sys350-terraform/sys350-infra/windows-server/variables.tf
```

This file declares the settings that the Windows Server CM uses, such as **Student name, CPU cores, RAM, image path, and VM name. `main.tf` uses these variables (`var.<name>`) instead of fixed values.

```bash
# variables.tf - extracted from main.tf

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "cpu_cores" {
  description = "Number of CPU cores"
  type        = number
  default     = 4
}

variable "ram_size" {
  description = "RAM in KiB (2097152 = 2 GB)"
  type        = number
  default     = 2097152
}

variable "image_path" {
  description = "URL or path to the qcow2 base image"
  type        = string
  default     = "/opt/images/win2k25.qcow2"
}

variable "vm_name" {
  description = "Name of the virtual machine"
  type        = string
  default     = "dc1"
}
```  

### Create outputs.tf

```bash
nano ~/sys350-terraform/sys350-infra/windows-server/outputs.tf
```

This file tells Terraform what to print when `terraform apply` finishes

```bash
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}

output "vnc_display" {
  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
}
```

### Create terraform.tfvars

```bash
nano ~/sys350-terraform/sys350-infra/windows-server/terrafrom.tfvars
```

This holds fills in the personal settings for the VM like the **name, image, CPU count, RAM and VM name**

```bash
student_name = "connor"
image_path   = "/opt/images/win2k25.qcow2"
cpu_cores    = 4
ram_size     = 2097152
vm_name      = "dc1"
```

### Deployment and Verification 

```bash
cd ~/sys350-terraform/sys350-infra/windows-server
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

<img width="588" height="366" alt="image" src="https://github.com/user-attachments/assets/63cab81e-3abd-402d-9196-4ddbf1c56018" />

<img width="503" height="106" alt="image" src="https://github.com/user-attachments/assets/bce4ea23-9de5-4e9d-a3ab-b39e024d84d5" />

### Start the VM

```bash
virsh start connor-dc1
virsh list --allcoc
```

<img width="475" height="71" alt="image" src="https://github.com/user-attachments/assets/7190805d-0615-4dea-958a-8bcb0d71aa65" />


# Verify the VM

```bash
# Rubric asks for this (see note below)
virsh vncdisplay connor-dc1

# Shows the Spice address and port
virsh domdisplay connor-dc1

# VM's IP (Windows takes a minute or two to boot and get one)
virsh domifaddr connor-dc1
```

<img width="670" height="143" alt="image" src="https://github.com/user-attachments/assets/a608e25f-0f10-4aa1-a6e9-721b3d1e36c7" />


### Connect to the Windows Server using Spice

Spice is a remote display protocol that lets you see and control a virtual machine's screen, keyboard, and mouse over a network. It's built into QEMU and fills the same role as RDP or VNC, but it's designed for VMs.

> [!NOTE]
> Link to virt view download https://virt-manager.org/download

**virt-viewer is a program package that can speak Spice**

<img width="219" height="477" alt="image" src="https://github.com/user-attachments/assets/17c80a66-d9b7-4fd2-b4ff-fab7ea93eaf4" />

<img width="1022" height="811" alt="image" src="https://github.com/user-attachments/assets/94f41200-7757-4759-a35c-4a0d992dee3a" />


### Destroy the VM

```bash
terraform destroy

# VM gone
virsh list --all

# Copied image gone (should print nothing)
ls /var/lib/libvirt/images/ | grep connor-dc1

# Original image untouched
ls -lh /opt/images/
```

<img width="1090" height="412" alt="image" src="https://github.com/user-attachments/assets/49fcafd6-b35b-42db-ad7a-4536b378a85d" />


## Windows Client

The Windows 11 client is a workstation that gets joined to the domain run by your Windows Server VM (dc1). The server provides Active Directory, DNS, and DHCP, and the client is the computer that uses those services the way a regular user's PC would

> [!NOTE]
> This does not happen this week as this week is more of a guide on how to deploy the VMs

```bash
cd ~/sys350-terraform/sys350-infra
cp windows-server/main.tf windows-server/variables.tf windows-server/outputs.tf windows-client/
```

### Create windows-client/terraform.tfvars

```bash
nano ~/sys350-terraform/sys350-infra/windows-client/terraform.tfvars
```

**Variables that go in the `.tfvars` are below**

```bash
student_name = "connor"
image_path   = "/opt/images/win11.qcow2"
cpu_cores    = 2
ram_size     = 4194304
vm_name      = "client1"
```

## Github push

Gitignore first then push

```bash

nano ~/sys350-terraform/sys350-infra/.gitignore

.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.backup
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
!terraform.tfvars
```


```bash
cd ~/<journal-repo>
git add sys350-infra/
git commit -m "Add sys350-infra: Terraform configs for Windows Server 2025 and Windows 11 VMs with terraform_data disk copy"
git push
```








