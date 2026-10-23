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

```bash
nano ~/enterprise-build/main.tf
```

```bash
# main.tf: Phase 2, variables and locals

variable "services" {
  description = "Docker services on the host. Key = short name (gitea, wordpress)."
  type = map(object({
    image   = string
    network = string
    ports = optional(list(object({
      internal = number
      external = number
    })), [])
    env = optional(map(string), {})
  }))
  default = {}
}

variable "vms" {
  description = "KVM virtual machines. Key = domain name (prefix with student_name)."
  type = map(object({
    os        = string
    memory_mb = optional(number)
    vcpu      = optional(number)
  }))
  default = {}

  validation {
    condition = alltrue([
      for v in values(var.vms) :
      contains(["win-server", "win11", "ubuntu-server"], v.os)
    ])
    error_message = "OS must be one of: win-server, win11, ubuntu-server"
  }
}

variable "networks" {
  description = "Docker network segments. Each becomes student_name-NAME-net"
  type        = list(string)
  default     = ["devops", "internal", "web"]
}

variable "corp_octet" {
  description = "Third octet of the KVM NAT subnet (192.168.CORP_OCTET.0/24). Student A: 50. Student B: 51."
  type        = number
  default     = 50

  validation {
    condition     = var.corp_octet >= 1 && var.corp_octet <= 254
    error_message = "corp_octet must be between 1 and 254."
  }
}

variable "cloud_image_path" {
  description = "Path to the Ubuntu cloud image on the hypervisor host"
  type        = string
  default     = "/opt/images/ubuntu-26.04-server-cloudimg-amd64.img"
}

variable "win_server_image_path" {
  description = "Path to the golden Windows Server qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/windows-server-2022.qcow2"
}

variable "win11_image_path" {
  description = "Path to the golden Windows 11 qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/aliyah-win11.qcow2"
}

locals {
  os_defaults = {
    win-server = {
      image      = var.win_server_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = false
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    win11 = {
      image      = var.win11_image_path
      vcpu       = 4
      memory_mb  = 4096
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    ubuntu-server = {
      image      = var.cloud_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "virtio"
      disk_dev   = "vda"
      nic        = "virtio"
      uefi       = false
      loader     = null
      nvram_tmpl = null
      cloud_init = true
    }
  }

  # Merged VM map: student overrides win, profile defaults fill the rest
  vms = { for name, cfg in var.vms : name => {
    os         = cfg.os
    image      = local.os_defaults[cfg.os].image
    memory     = (coalesce(cfg.memory_mb, local.os_defaults[cfg.os].memory_mb)) * 1024
    vcpu       = coalesce(cfg.vcpu, local.os_defaults[cfg.os].vcpu)
    disk_bus   = local.os_defaults[cfg.os].disk_bus
    disk_dev   = local.os_defaults[cfg.os].disk_dev
    nic        = local.os_defaults[cfg.os].nic
    uefi       = local.os_defaults[cfg.os].uefi
    loader     = local.os_defaults[cfg.os].loader
    nvram_tmpl = local.os_defaults[cfg.os].nvram_tmpl
    cloud_init = local.os_defaults[cfg.os].cloud_init
  } }
}
```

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

## Write to `terraform.tfvars`

> !NOTE
> Make sure to download the cloud image and put it in /opt/images directory; File: https://cloud-images.ubuntu.com/releases/26.04/release/ubuntu-26.04-server-cloudimg-amd64.img

```bash
nano ~/enterprise-build/terraform.tfvars
```

```bash
# terraform.tfvars: student A example (connor)

student_name = "connor"

# Docker segments. Each becomes connor-NAME-net
networks = ["devops", "internal", "web"]

# KVM NAT subnet third octet. Student A uses 50, Student B uses 51.
corp_octet = 50

win_server_image_path = "/opt/images/win2k25.qcow2"
win11_image_path      = "/opt/images/win11.qcow2"
cloud_image_path = "/opt/images/ubuntu-26.04-server-cloudimg-amd64.img"

# services and vms are added in Lessons 4-6
# services = { ... }
# vms      = { ... }
```

You create the 3 image paths 

1. Windows Server
2. Windows 11
3. Ubuntu

### Check

```bash
terraform validate
terraform plan
```

<img width="899" height="120" alt="image" src="https://github.com/user-attachments/assets/9e64d6b4-dc15-44bb-84a2-2740b3c2658f" />

## Docker networks and Gitea

A **Docker Network** is a private connection between containers. Containers that are on the same network can talk to each other  

**Gitea** is a self hosted git service, that is basically a small github run on your server

### Append to main.tf 

```bash
# main.tf: Phase 3, Docker networks and containers

resource "docker_network" "segment" {
  for_each = toset(var.networks)

  name   = "${var.student_name}-${each.value}-net"
  driver = "bridge"
}

resource "docker_container" "service" {
  for_each = var.services

  name  = "${var.student_name}-${each.key}"
  image = each.value.image

  networks_advanced {
    name = "${var.student_name}-${each.value.network}-net"
  }

  dynamic "ports" {
    for_each = each.value.ports
    content {
      internal = ports.value.internal
      external = ports.value.external
    }
  }

  env = [for k, v in each.value.env : "${k}=${v}"]

  restart = "unless-stopped"
}
```    

| Block | What it is | Why we need it |
|---|---|---|
| `resource "docker_network" "segment"` | Creates one Docker network for each name in the `networks` list | Gives you three separate networks (`connor-devops-net`, `connor-internal-net`, `connor-web-net`), so containers on different ones can't talk to each other |
| `resource "docker_container" "service"` | Creates one container for each entry in the `services` list in `terraform.tfvars` | One block handles every container, so adding a service never means writing a new block, only adding an entry to `terraform.tfvars` |
| `name` | Builds each container's name as `connor-` plus the entry's short name | Gives every container your prefix, such as `connor-gitea` |
| `image` | The Docker image the container runs | Comes from the `image` value in each `terraform.tfvars` entry |
| `networks_advanced` | Attaches the container to one of the three networks | Puts each container on the network named in its `terraform.tfvars` entry |
| `dynamic "ports"` | Opens the container's ports on the server, only if the entry lists any | Lets you reach the service in a browser at `server-ip:port` |
| `env` | Passes settings into the container, such as database passwords | MySQL and WordPress need these to connect to each other. Gitea doesn't use any |
| `restart = "unless-stopped"` | Restarts the container automatically if it crashes or the server reboots | Keeps your services running unless you stop them yourself |


### Add Gitea to `terraform.tfvars`

```bash
# terraform.tfvars: add services

services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports = [
      { internal = 3000, external = 3000 }
    ]
  }
}
```

### Plan, apply, verify

```bash
terraform plan
terraform apply

# Containers running
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

# Networks created
docker network ls --filter name=connor

terraform state list
```

<img width="998" height="446" alt="image" src="https://github.com/user-attachments/assets/1b30a207-fcb9-408f-a202-a09c2f335c0e" />

### Access the Gitea Web interface

On a browser access `http://<server_ip>:3000`

<img width="703" height="900" alt="image" src="https://github.com/user-attachments/assets/22d85528-f8dc-4908-b57e-e60dbbdd5f66" />

## WordPress, MySQL, and the rest

### Append services in `terraform.tfavrs`

```bash
# terraform.tfvars: extend services

services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports   = [{ internal = 3000, external = 3000 }]
  }

  mysql = {
    image   = "mysql:8.0"
    network = "web"
    ports   = [{ internal = 3306, external = 3006 }]
    env = {
      MYSQL_ROOT_PASSWORD = "rootpass"
      MYSQL_DATABASE      = "wordpress"
      MYSQL_USER          = "wpuser"
      MYSQL_PASSWORD      = "wppass"
    }
  }

  wordpress = {
    image   = "wordpress:latest"
    network = "web"
    ports   = [{ internal = 80, external = 3007 }]
    env = {
      WORDPRESS_DB_HOST     = "connor-mysql"
      WORDPRESS_DB_USER     = "wpuser"
      WORDPRESS_DB_PASSWORD = "wppass"
      WORDPRESS_DB_NAME     = "wordpress"
    }
  }
}
```

**MySQL** - a database server that stores WordPress posts, users, and settings  

**WordPress** - a website builder that connects to MySQL container by name (`connor-mysql`) over the shared `connor-web-net` network 

#### Apply and verify

```bash
terraform apply
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

<img width="698" height="72" alt="image" src="https://github.com/user-attachments/assets/c571b6c5-55ec-4eb2-ac73-24246fb69dcc" />


### Isolation Check

This is needed to prove the three networks actually keep the the containers apart, so a container on one network can't reach a container on another. 

```bash
# From the host: get the MySQL container IP on the web segment
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' connor-mysql

# Try to reach MySQL from a container on a different network
docker run --rm --network connor-devops-net curlimages/curl \
  curl -m 3 http://<mysql-ip>:3306 || echo "Blocked (expected)"
```

<img width="893" height="90" alt="image" src="https://github.com/user-attachments/assets/29e08b6d-93f0-4b1b-8142-e9cbf5bc4f65" />


A response is not expected from attempting to reach the MySQL container using one of our other containers


## Add new services to `terraform.tfvars`

The services to be added are `drawio`, `vaultwarden`, `stirlingpdf`, `privatebin`

| Service | Container name | What it does | Port |
|---|---|---|---|
| Draw.io | `connor-drawio` | A diagram editor for flowcharts and network diagrams, running in the browser | 3001 |
| Vaultwarden | `connor-vaultwarden` | A self-hosted password manager that works with the Bitwarden apps | 3002 |
| StirlingPDF | `connor-stirlingpdf` | A set of PDF tools (merge, split, convert, compress) that runs on your own server instead of an outside website | 3003 |
| PrivateBin | `connor-privatebin` | A place to share text snippets that are encrypted in your browser before they're sent, so the server can't read them | 3004 |

```bash
  drawio = {
    image   = "jgraph/drawio:latest"
    network = "devops"
    ports   = [{ internal = 8080, external = 3001 }]
  }

  vaultwarden = {
    image   = "vaultwarden/server:latest"
    network = "internal"
    ports   = [{ internal = 80, external = 3002 }]
    env = {
      ADMIN_TOKEN                    = "sys350-lab-token"
      I_REALLY_WANT_VOLATILE_STORAGE = "true"
    }
  }

  stirlingpdf = {
    image   = "frooodle/s-pdf:latest"
    network = "internal"
    ports   = [{ internal = 8080, external = 3003 }]
  }

  privatebin = {
    image   = "privatebin/nginx-fpm-alpine:latest"
    network = "internal"
    ports   = [{ internal = 8080, external = 3004 }]
  }
```

### Validate, plan and apply

```bash
terraform validate
terraform plan     # should say 4 to add
terraform apply
```

<img width="1025" height="497" alt="image" src="https://github.com/user-attachments/assets/b59058cf-f03f-40bc-8c5a-0033f667ada6" />

## The VMs

### Append the network and SSH key to `main.tf`

```bash
nano ~/enterprise-build/main.tf
```

```bash
# main.tf: Phase 4, libvirt network, cloud-init, volumes, domains

resource "libvirt_network" "corp" {
  name      = "${var.student_name}-corp-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [{
    address = "192.168.${var.corp_octet}.1"
    prefix  = 24
    family  = "ipv4"
    dhcp = {
      ranges = [{
        start = "192.168.${var.corp_octet}.100"
        end   = "192.168.${var.corp_octet}.254"
      }]
    }
  }]
}

resource "tls_private_key" "deploy" {
  algorithm = "ED25519"
}

# Optional output so you can save the private key locally:
output "deploy_private_key_pem" {
  value     = tls_private_key.deploy.private_key_pem
  sensitive = true
}
```

| Block | What it is | Why we need it |
|---|---|---|
| `libvirt_network.corp` | A private network named `connor-corp-lan` (192.168.50.0/24) that hands out addresses automatically | Lets `connor-win-srv`, `connor-win11`, and `connor-ubuntu-srv` ping each other and reach the internet through the server |
| `tls_private_key.deploy` | Generates an SSH key pair | The public half is installed on `connor-ubuntu-srv` at first boot, so you can log in with the private half instead of a password |
| `output "deploy_private_key_pem"` | Makes the private key available to save to a file | `ssh` needs the key as a file to log in. It's marked sensitive so Terraform doesn't print it on screen |

### Generate the password hash

This sets the login password for your connor user and the root user on the Ubuntu VM. Cloud-init applies it on first boot. `cloud-init-server.yaml` eventually gets committed to GitHub, and the hash keeps the real password out of that file

```bash
openssl passwd -6
```

**Take note of the hash**

### Create `cloud-init-server.yaml`

```bash
nano ~/enterprise-build/cloud-init-server.yaml
```

```bash
#cloud-config
# cloud-init-server.yaml: Part I, no Docker packages yet
# Paste the openssl passwd -6 hash you generated into hashed_passwd
# and the root line below. Keep the $6$ prefix and full hash string.
# First line MUST be #cloud-config or cloud-init ignores this file.
hostname: ${hostname}
fqdn: ${hostname}.local

users:
  - default
  - name: ${student_name}
    gecos: "Student User"
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    groups: users, admin
    shell: /bin/bash
    lock_passwd: false
    hashed_passwd: $6$rounds=65536$REPLACE_SALT$REPLACE_HASH
    ssh_authorized_keys:
      - ${ssh_public_key}

ssh_pwauth: true

package_update: true
packages:
  - openssh-server
  - curl
  - wget
  - vim
  - git
  - net-tools

runcmd:
  - echo 'root:$6$rounds=65536$REPLACE_SALT$REPLACE_HASH' | chpasswd -e
  - systemctl restart sshd
  - echo "${hostname} - SYS-350 Enterprise VM" > /etc/motd
```

cloud-init-server.yaml is the setup instructions the Ubuntu VM follows on its very first boot

### Append the cloud-init disk and Ubuntu volumes

```bash
nano ~/enterprise-build/main.tf
```

```bash
resource "libvirt_cloudinit_disk" "init" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name = "${each.key}-cloudinit.iso"

  # templatefile() replaces ${hostname}, ${student_name}, ${ssh_public_key}
  # before the YAML is written onto the ISO.
  user_data = templatefile("${path.module}/cloud-init-server.yaml", {
    hostname       = each.key
    student_name   = var.student_name
    ssh_public_key = tls_private_key.deploy.public_key_openssh
  })

  # instance-id changes per VM key so cloud-init runs on each new disk.
  meta_data = yamlencode({
    instance-id    = "${each.key}-cloudinit"
    local-hostname = each.key
  })
}

resource "libvirt_volume" "ubuntu_base" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name = "${each.key}-base.qcow2"
  pool = "default"

  target = {
    format = { type = "qcow2" }
  }

  create = {
    content = {
      url = each.value.image
    }
  }
}

resource "libvirt_volume" "vm_disk" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name     = "${each.key}.qcow2"
  pool     = "default"
  capacity = 21474836480 # 20 GB thin provisioned

  target = {
    format = { type = "qcow2" }
  }

  backing_store = {
    path   = libvirt_volume.ubuntu_base[each.key].path
    format = { type = "qcow2" }
  }
}
```

| Block | What it is | Why we need it |
|---|---|---|
| `resource "libvirt_cloudinit_disk" "init"` | Builds a small disk holding your filled-in `cloud-init-server.yaml` | The Ubuntu VM reads it on first boot to set its name, create your user, add the SSH key, and install packages |
| `user_data` | Fills `${hostname}`, `${student_name}`, and `${ssh_public_key}` into the YAML | Puts your real values in before the file goes onto the disk |
| `meta_data` | Gives each VM a unique ID | Makes first-boot setup run once per new VM and not again on reboots |
| `resource "libvirt_volume" "ubuntu_base"` | Copies the Ubuntu image into the `default` pool | Gives the VM disk a clean starting copy without touching the original in `/opt/images/` |
| `resource "libvirt_volume" "vm_disk"` | The Ubuntu VM's own 20 GB disk, built on top of the base copy | Stores only what changes, so it starts out nearly empty and saves space |
| `for_each = { ... if v.cloud_init }` | Appears in all three blocks | Builds these only for Ubuntu VMs. Windows can't use cloud-init and gets a full disk copy in step 18 instead |

### Append the Windows disk copy

```bash
nano ~/enterprise-build/main.tf
```

```bash
resource "terraform_data" "windows_disk" {
  for_each = { for k, v in local.vms : k => v if !v.cloud_init }

  input = {
    name  = each.key
    image = each.value.image
  }

  provisioner "local-exec" {
    command = "sudo cp ${each.value.image} /var/lib/libvirt/images/${each.key}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}
```

| Block | What it is | Why we need it |
|---|---|---|
| `resource "terraform_data" "windows_disk"` | A block that runs commands on the server instead of creating something through a plugin | Windows can't use cloud-init or the Ubuntu-style disk, so each Windows VM gets a full copy of its image made by a command |
| `for_each = { ... if !v.cloud_init }` | Runs only for VMs that don't use cloud-init | Makes one copy per Windows VM and skips Ubuntu |
| `input` | Saves each VM's name and image path | The delete command at destroy time needs the name, and by then this is the only place it can read it from |
| First `provisioner "local-exec"` | Runs `sudo cp` to copy the image to `/var/lib/libvirt/images/<vm-name>.qcow2` | Each VM gets its own disk, and the original in `/opt/images/` is never changed |
| Second `provisioner "local-exec"` (`when = destroy`) | Runs `sudo rm -f` on that copy | Deletes the copy when the VM is removed, so the 40–50 GB files don't pile up |

### Append both VM blocks 

```bash
nano ~/enterprise-build/main.tf
```

```bash
# main.tf: Phase 4b, domains (libvirt 0.9 assignment syntax)
# Nested objects use = { ... }, not blocks. Memory is KiB via memory_unit.
# type = "kvm" is required. Cloud-init attaches as a cdrom disk, not cloudinit=.
# tls_private_key.deploy is declared in the SSH Keys section above.

resource "libvirt_domain" "windows" {
  for_each = { for k, v in local.vms : k => v if !v.uefi }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  cpu = {
    mode = "host-passthrough"
  }

  clock = {
    offset = "localtime"
    timer  = [{ name = "hypervclock", present = "yes" }]
  }

 features = {
    acpi = true
    apic = {}
    smm  = each.value.uefi ? { state = "on" } : null
    hyper_v = {
      mode        = "custom"
      relaxed     = { state = "on" }
      vapic       = { state = "on" }
      spinlocks   = { state = "on", retries = 4095 }
      vp_index    = { state = "on" }
      runtime     = { state = "on" }
      synic       = { state = "on" }
      stimer      = { state = "on", direct = { state = "on" } }
      frequencies = { state = "on" }
      tlb_flush   = { state = "on", direct = { state = "on" } }
      ipi         = { state = "on" }
      evmcs       = { state = "on" }
    }
  }  

  os = {
    type            = "hvm"
    type_arch       = "x86_64"
    type_machine    = "q35"
    # Firmware attaches only when the OS profile is UEFI (win11)
    firmware        = each.value.uefi ? "efi" : null
    loader          = each.value.uefi ? each.value.loader : null
    loader_readonly = each.value.uefi ? "yes" : null
    loader_type     = each.value.uefi ? "pflash" : null
    loader_format   = each.value.uefi ? "raw" : null
    nv_ram = each.value.uefi ? {
      nv_ram          = "/var/lib/libvirt/qemu/nvram/${each.key}_VARS.fd"
      template        = each.value.nvram_tmpl
      template_format = "raw"
      format          = "raw"
    } : null
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [{
      source = {
        file = {
          file = "/var/lib/libvirt/images/${each.key}.qcow2"
        }
      }
      driver = { type = "qcow2" }
      target = {
        dev = each.value.disk_dev
        bus = each.value.disk_bus
      }
    }]
    interfaces = [{
      model = { type = each.value.nic }
      source = {
        network = { network = libvirt_network.corp.name }
      }
    }]
    graphics = [{
      vnc = { auto_port = true }
    }]

     tpms = [{
      model = "tpm-crb"
      backend = {
        emulator = {
          version = "2.0"
        }
      }
    }]

    serials = [{ type = "pty" }]
    consoles = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [terraform_data.windows_disk]
}

resource "libvirt_domain" "ubuntu" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  features = {
    acpi = true
    apic = {}
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = "default"
            volume = libvirt_volume.vm_disk[each.key].name
          }
        }
        driver = { type = "qcow2" }
        target = {
          dev = each.value.disk_dev
          bus = each.value.disk_bus
        }
      },
      {
        source = {
          file = {
            file = libvirt_cloudinit_disk.init[each.key].path
          }
        }
        target = {
          dev = "sdb"
          bus = "sata"
        }
        device = "cdrom"
      }
    ]
    interfaces = [{
      model = { type = each.value.nic }
      source = {
        network = { network = libvirt_network.corp.name }
      }
    }]
    graphics = [{
      vnc = { auto_port = true }
    }]
    serials = [{ type = "pty" }]
    consoles = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [
    libvirt_volume.vm_disk,
    libvirt_cloudinit_disk.init
  ]
}
```

| Block | What it is | Why we need it |
|---|---|---|
| `resource "libvirt_domain" "windows"` | Creates the two Windows VMs (`connor-win-srv` and `connor-win11`) | Turns each Windows entry in `vms` into a running VM |
| `resource "libvirt_domain" "ubuntu"` | Creates the Ubuntu VM (`connor-ubuntu-srv`) | Turns the Ubuntu entry in `vms` into a running VM |
| `memory`, `memory_unit`, `vcpu` | How much memory and how many CPU cores each VM gets | Comes from the OS profile in Lesson 3, or from your overrides in `terraform.tfvars` |
| `autostart` and `running` | Starts the VM now, and again after the server reboots | Without `running = true`, the VM would be created switched off |
| `features` | Basic hardware features the guest needs (power management, interrupts) | Windows also gets `smm`, which its secure boot firmware requires |
| `os` (Windows) | Boots with UEFI firmware, using the OVMF files from the profile | Modern Windows needs UEFI to boot |
| `os` (Ubuntu) | Boots the older BIOS way | The Ubuntu cloud image boots fine without UEFI |
| `nv_ram` (Windows only) | A small file per VM where the firmware saves its settings | Keeps each Windows VM's boot settings separate |
| `disks` (Windows) | Attaches the full disk copy that step 18 made | Windows has no separate volume block, so it points straight at the copied file |
| `disks` (Ubuntu) | Attaches two disks: the VM disk from step 17, and the cloud-init disk as a CD-ROM | The VM boots from the first and reads its setup from the second |
| `interfaces` | Connects the VM to `connor-corp-lan` | Puts all three VMs on the same network so they can ping each other |
| `graphics` | Adds a VNC screen to the VM | Lets you see the VM's display if you need to |
| `serials` and `consoles` | Adds a text console to the VM | A backup way into the VM if the network isn't working |
| `depends_on` | Makes each VM wait for its disks to exist | Stops Terraform from trying to start a VM before its disk is ready |
| `for_each = { ... if v.uefi }` / `{ ... if v.cloud_init }` | Which entries each block builds | Sends Windows entries to the first block and Ubuntu entries to the second |

### Add the VMs to `terraform.tfvars`

```bash
nano ~/enterprise-build/terraform.tfvars
```

```bash
# terraform.tfvars: add vms (Student A example)

vms = {
  "connor-win-srv" = {
    os = "win-server"
  }
  "connor-win11" = {
    os = "win11"
  }
  "connor-ubuntu-srv" = {
    os        = "ubuntu-server"
    memory_mb = 2048
    vcpu      = 1
  }
}
```

### Check

```bash
terraform validate
terraform plan
```

## Deploy and verify

### Append outputs to `main.tf`

```bash
# main.tf: Phase 5, outputs

output "docker_services" {
  description = "Docker services deployed on the host"
  value = {
    for name, svc in var.services : name => {
      container = "${var.student_name}-${name}"
      image     = svc.image
      network   = "${var.student_name}-${svc.network}-net"
      ports     = [for p in svc.ports : "${p.external}->${p.internal}"]
    }
  }
}

output "kvm_vms" {
  description = "KVM virtual machines"
  value = {
    for name, vm in libvirt_domain.ubuntu : name => "ubuntu | ${vm.memory / 1024}MB | ${vm.vcpu} vCPU"
  }
  depends_on = [libvirt_domain.windows]
}

output "corp_network" {
  description = "KVM NAT network"
  value       = libvirt_network.corp.name
}
```

## Fully apply

```bash
terraform apply
```

## Verfication

```bash
docker ps
docker network ls --filter name=connor
virsh list --all
virsh net-list --all
virsh domifaddr connor-ubuntu-srv
terraform state list
```

<img width="1182" height="744" alt="image" src="https://github.com/user-attachments/assets/bed7c3da-b551-4835-98d6-b9b2e6d75f4f" />

### Browser checks

#### Gitea

<img width="698" height="918" alt="image" src="https://github.com/user-attachments/assets/46df501d-4842-409f-8d8f-bd8a1c97826f" />

#### Draw.io

<img width="702" height="909" alt="image" src="https://github.com/user-attachments/assets/286ee28d-8e2e-4842-9e0b-65d45d2f0ea4" />

#### Vaultwarden 

<img width="684" height="785" alt="image" src="https://github.com/user-attachments/assets/ae3aa589-9222-44c4-88f9-c6e55451b0a5" />

#### StirlingPDF

<img width="519" height="698" alt="image" src="https://github.com/user-attachments/assets/7f2262fa-f3ad-4d06-8962-ebf6667c8152" />

#### PrivateBin

<img width="685" height="899" alt="image" src="https://github.com/user-attachments/assets/01c0e81e-45b9-43b5-a601-f69f47bd720f" />

#### WordPress

<img width="535" height="795" alt="image" src="https://github.com/user-attachments/assets/14150b0a-c169-40fd-b88f-02057bfff585" />

### Isolation test

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' connor-mysql
docker run --rm --network connor-devops-net curlimages/curl \
  curl -m 3 http://<mysql-ip>:3306 || echo "Blocked (expected)"
```

<img width="1136" height="69" alt="image" src="https://github.com/user-attachments/assets/2ccfb830-eebc-4de2-8df3-f97549c233d2" />

### Ubuntu login

```bash
terraform output -raw deploy_private_key_pem > deploy_key
chmod 600 deploy_key
ssh -i deploy_key connor@<ubuntu-ip>
cloud-init status
```

<img width="688" height="703" alt="image" src="https://github.com/user-attachments/assets/661acb31-0d16-4c38-a1d3-1b42dd506000" />

### Windows access via RDP

Use the following command to obtain the IP addresses of the windows VMs

```bash
virsh -c qemu:///system net-dhcp-leases connor-corp-lan
```

<img width="1089" height="98" alt="image" src="https://github.com/user-attachments/assets/84197cd3-ce8f-4fa4-9907-9953c587007a" />

#### Next step

```bash
virsh -c qemu:///system vncdisplay connor-win-srv
virsh -c qemu:///system vncdisplay connor-win11
```

**Take note of the last digit after 127.0.0.<here>**

<img width="615" height="74" alt="image" src="https://github.com/user-attachments/assets/8ee0d961-f5b3-4e72-8a45-00eff855ab8f" />


#### Open tunnel

```bash
ssh -L 5910:localhost:5900 -L 5911:localhost:5901 connor@<server-ip>
```

#### Using RealVNC Connect, connect to both boxes 

Use these addresses:

`vnc://localhost:5910`
`vnc://localhost:5911`

#### Proof

<img width="913" height="624" alt="image" src="https://github.com/user-attachments/assets/e9363886-c2a2-4f8a-b57a-28a01af1f363" />

<img width="1024" height="764" alt="image" src="https://github.com/user-attachments/assets/d1c1f76c-59e0-45f7-a680-b27672e8e23f" />

### Add/Remove Demo

```bash
nano ~/enterprise-build/terraform.tfvars
```

<img width="540" height="510" alt="image" src="https://github.com/user-attachments/assets/2e86a8d5-1b52-4beb-a69a-25669b4c68e7" />

```bash
terraform apply
```

<img width="671" height="853" alt="image" src="https://github.com/user-attachments/assets/9f5eb95d-394b-44ce-898a-a849d57b07d6" />

## Github push

```bash
cp -r ~/enterprise-build ~/sys350-terraform/
cd ~/sys350-terraform
rm -rf enterprise-build/.terraform    # the downloaded plugins: large, and ignored anyway
git add enterprise-build
git commit -m "Add enterprise-build: Terraform Docker services and KVM VMs (Module 5 Part I)"
git push
```



