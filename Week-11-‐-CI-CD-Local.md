# Lab

## Install gh

`gh` is GitHub's official command-line tool. It lets you do GitHub tasks from the terminal, like creating repos, opening pull requests, watching Actions runs, and calling GitHub's API, without going to the website.

```bash
sudo apt update && sudo apt-get -y gh
```

<img width="680" height="372" alt="image" src="https://github.com/user-attachments/assets/9472e66a-b565-4c94-b97b-11aa59d6fda7" />

### Copy the ~/enterpise-build directory into a new one for this lab

Only two files come over from Module 5. Everything else stays in `~/enterprise-build`

```bash
mkdir ~/cicd-enterprise-build
cp ~sys350-terraform/enterprise-build/main.tf ~sys350-terraform/enterprise-build/terraform.tfvars ~/cicd-enterprise-build/
cd ~/cicd-enterprise-build
```

| From `~/enterprise-build` | Copied? | What happens to it |
|---|---|---|
| `main.tf` | Yes | Starting point only. Replaced with the lab's dockur version: Windows VMs become Docker containers; libvirt, the Ubuntu VM and cloud-init are dropped. |
| `terraform.tfvars` | Yes | Starting point only. Rewritten to the lab's shape: gitea, apache and two Windows VMs on ports 3000–3005. |
| `.gitignore` | No | A new one is made. It doesn't ignore `terraform.tfvars`, because the pipeline needs that file on GitHub. |
| `cloud-init-server.yaml`, `README.md` | No | Not used by this lab. |
| State files, `.terraform/`, `deploy_key` | No | This lab starts with fresh state. |

### Rework main.tf

```bash
nano ~/cicd-enterprise-build
```

```hcl
# main.tf: Phase 1, providers and student_name

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  # Talks to the local Docker daemon.
}

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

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
  description = "Windows VM containers. Key = container name (prefix with student_name)."
  type = map(object({
    os          = string                 # "win11" or "win2025"
    rdp_port    = optional(number, 3389) # host port published to guest RDP 3389
    viewer_port = optional(number, 8006) # host port published to the dockur web viewer 8006
    memory_mb   = optional(number)
    vcpu        = optional(number)
  }))
  default = {}

  validation {
    condition = alltrue([
      for v in values(var.vms) :
      contains(["win11", "win2025"], v.os)
    ])
    error_message = "OS must be one of: win11, win2025."
  }

  validation {
    condition     = length(distinct([for v in values(var.vms) : v.rdp_port])) == length(var.vms)
    error_message = "Each VM needs its own rdp_port, shared-server collision."
  }

  validation {
    condition     = length(distinct([for v in values(var.vms) : v.viewer_port])) == length(var.vms)
    error_message = "Each VM needs its own viewer_port, shared-server collision."
  }
}

variable "networks" {
  description = "Docker network segments. Each becomes student_name-NAME-net"
  type        = list(string)
  default     = ["devops", "internal", "web"]
}

variable "bind_ip" {
  description = "Host address that published ports bind to. Hardening for shared servers: set 127.0.0.1 and reach RDP through an SSH tunnel (ssh -L 3002:localhost:3002 for the win11 rdp_port) so the network never sees RDP."
  type        = string
  default     = "0.0.0.0"
}

locals {
  os_defaults = {
    win11 = {
      version   = "11"
      memory_mb = 4096
      vcpu      = 2
      disk_gb   = 64
    }
    win2025 = {
      version   = "2025"
      memory_mb = 4096
      vcpu      = 2
      disk_gb   = 64
    }
  }

  # Merged VM map: student overrides win, profile defaults fill the rest
  windows = { for name, cfg in var.vms : name => {
    version     = local.os_defaults[cfg.os].version
    ram         = "${coalesce(cfg.memory_mb, local.os_defaults[cfg.os].memory_mb) / 1024}G"
    cpus        = tostring(coalesce(cfg.vcpu, local.os_defaults[cfg.os].vcpu))
    disk        = "${local.os_defaults[cfg.os].disk_gb}G"
    rdp_port    = cfg.rdp_port
    viewer_port = cfg.viewer_port
  } }
}

# main.tf: Phase 3, Docker networks and service containers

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
      ip       = var.bind_ip
      protocol = "tcp"
    }
  }

  env = [for k, v in each.value.env : "${k}=${v}"]

  restart = "unless-stopped"
}

# main.tf: Phase 4, Windows VM containers (dockur)

# dockur keeps its virtual disk and install state under /storage.
resource "docker_volume" "win_storage" {
  for_each = local.windows

  name   = "${each.key}-storage"
  driver = "local"
}

# Windows VM container. dockur's installer creates the login user "Docker"
# with password "admin" unless USERNAME/PASSWORD env is set (kept out of
# state and plan artifacts on purpose).
resource "docker_container" "windows" {
  for_each = local.windows

  name  = each.key
  image = "dockurr/windows"

  env = [
    "VERSION=${each.value.version}",
    "RAM_SIZE=${each.value.ram}",
    "CPU_CORES=${each.value.cpus}",
    "DISK_SIZE=${each.value.disk}",
  ]

  devices {
    host_path      = "/dev/kvm"
    container_path = "/dev/kvm"
    permissions    = "rwm"
  }

  devices {
    host_path      = "/dev/net/tun"
    container_path = "/dev/net/tun"
    permissions    = "rwm"
  }

  capabilities {
    add = ["CAP_NET_ADMIN"]
  }

  ports {
    internal = 8006
    external = each.value.viewer_port
    ip       = var.bind_ip
    protocol = "tcp"
  }

  ports {
    internal = 3389
    external = each.value.rdp_port
    ip       = var.bind_ip
    protocol = "tcp"
  }

  ports {
    internal = 3389
    external = each.value.rdp_port
    ip       = var.bind_ip
    protocol = "udp"
  }

  volumes {
    volume_name    = docker_volume.win_storage[each.key].name
    container_path = "/storage"
  }

  restart      = "unless-stopped"
  stop_timeout = 120

  depends_on = [docker_volume.win_storage]
}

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

output "windows_containers" {
  description = "Windows VM containers (dockur)"
  value = {
    for name, w in local.windows : name => "windows ${w.version} | ${w.ram} | ${w.cpus} vCPU | rdp localhost:${w.rdp_port} | viewer localhost:${w.viewer_port}"
  }
}
```

| Removed | Changed | Added |
|---|---|---|
| The libvirt and tls providers, and every `libvirt_*`, `tls_private_key`, and `terraform_data` resource | The `vms` variable: `os` is now
