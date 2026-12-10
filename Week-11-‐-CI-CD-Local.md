
<img width="207" height="73" alt="Screenshot 2026-11-30 at 3 48 55 PM" src="https://github.com/user-attachments/assets/c325d3c0-9419-49a0-91c2-5fabb8ea90d8" />
# Lab

## Install gh

`gh` is GitHub's official command-line tool. It lets you do GitHub tasks from the terminal, like creating repos, opening pull requests, watching Actions runs, and calling GitHub's API, without going to the website.

```bash
sudo apt update && sudo apt-get -y gh
```

<img width="680" height="372" alt="image" src="https://github.com/user-attachments/assets/9472e66a-b565-4c94-b97b-11aa59d6fda7" />

## Copy the ~/enterpise-build directory into a new one for this lab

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
| The libvirt and tls providers, and every `libvirt_*`, `tls_private_key`, and `terraform_data` resource | The `vms` variable: `os` is now `win11` or `win2025`, plus `rdp_port` and `viewer_port` with distinctness validations | The `bind_ip` variable |
| The `corp_octet` variable | `local.os_defaults`: version, ram, cpu, and disk per profile | `docker_volume.win_storage`, the `/storage` volume per VM |
| The three image-path variables | `docker_container.service`: ports gain `protocol = "tcp"` and `ip = var.bind_ip` | `docker_container.windows`, the dockur VM containers |
| The `kvm_vms` and `corp_network` outputs | Outputs: `docker_services` kept; `kvm_vms` replaced by `windows_containers` | |

### Rewrite terrafor.tfavrs

```bash
nano ~/cicd-enterprise-build/terraform.tfvars
```

```hcl
student_name = "connor"
networks     = ["devops", "internal", "web"]

# "Enterprise Build assignment" splits host ports by range: Student A uses 3000-3012,
# Student B uses 4000-4012. Keep every external port in your range.
services = {
  "gitea" = {
    image   = "gitea/gitea"
    network = "devops"
    ports   = [{ internal = 3000, external = 3000 }]
  }
  "apache" = {
    image   = "httpd"
    network = "web"
    ports   = [{ internal = 80, external = 3001 }]
  }
}

vms = {
  "connor-win11" = {
    os          = "win11"
    rdp_port    = 3002
    viewer_port = 3003
  }
  "connor-win2025" = {
    os          = "win2025"
    rdp_port    = 3004
    viewer_port = 3005
  }
}
```

| Status | Item | Why |
|---|---|---|
| Removed | `corp_octet` | The libvirt corp network is gone, and the new `main.tf` no longer declares this variable |
| Removed | `cloud_image_path`, `win_server_image_path`, `win11_image_path` | dockur downloads and installs Windows itself on first boot, so there are no qcow2 images to point at |
| Removed | Ubuntu server VM entry | The Ubuntu VM and its cloud-init config are dropped from this lab |
| Removed | Services other than gitea and apache | The lab's stack is two services and two Windows VMs |
| Changed | `vms` keys | Now `connor-win11` and `connor-win2025`; each key becomes the container name, and the

### Create .gitignore

```bash
nano .gitignore
```

```bash
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# generated by the pipeline
tfplan
plan.json
boot-evidence/
svc-evidence/
```

### Create the repo 

The below commands turn `~/cicd-enterprise-build` into a git repository and commits the lab config (`main.tf`, `terraform.tfvars`, .`gitignore`) as its first snapshot on `main`. `gh repo create` then makes a matching private repo on GitHub, links it as origin, and pushes that commit, which gives the pipeline a place to run from

```bash
git init -b main
git add main.tf terraform.tfvars .gitignore
git commit -m "Lab config: dockur stack"
gh repo create cicd-enterprise-build --private --source=. --push
git remote -v          # expect git@github.com:connor0329/...
git checkout -b cicd-enterprise
```

| Command | What it does | Why the lab needs it |
|---|---|---|
| `git init -b main` | Turns `~/cicd-enterprise-build` into a Git repo and names the first branch `main` | Git can't track or push anything until the folder is a repo. The lab needs the `main` name because Beat 3 pushes to `main` |
| `git add main.tf terraform.tfvars .gitignore` | Stages only these three files for the next commit | Keeps `.terraform/` and anything else in the folder out of the first commit |
| `git commit -m "Lab config: dockur stack"` | Saves the staged files as the first snapshot on `main` | Gives the repo a base commit to push and to branch from later |
| `gh repo create cicd-enterprise-build --private --source=. --push` | Creates a new private repo on your GitHub account, adds it as the `origin` remote, and pushes `main` to it | One command replaces creating the repo on the website, then `git remote add`, then `git push`. `--private` is required because a self-hosted runner on a public repo would let strangers run code on cncs225 |
| `git remote -v` | Lists the remote's address for fetch and push | Confirms the remote exists and uses SSH (`git@github.com:...`), not HTTPS. An HTTPS remote is the cause of the 403 push error in the lab |
| `git checkout -b cicd-enterprise` | Creates the `cicd-enterprise` branch from `main` and switches to it | The workflow only runs on pushes to and pull requests into `cicd-enterprise`, so all of the lab's work goes on this branch |

### Create the workflow file

The workflow will do the follwing. Whenever you push to `cicd-enterprise`, or open a pull request into it, this workflow starts a fresh GitHub-hosted Ubuntu machine, copies your repo onto it, and installs Terraform 1.17.0. It then checks that `main.tf` is formatted correctly, downloads the Docker provider with `terraform init`, and runs `terraform validate` to check the config's structure. If any of those steps fails, the run turns red.

```bash
mkdir -p .github/workflows
nano .github/workflows/cicd.yml
```

```hcl
# .github/workflows/cicd.yml

name: Enterprise Build CI (Dockur)

on:
  push:
    branches: [cicd-enterprise]
  pull_request:
    branches: [cicd-enterprise]

env:
  # Must match student_name in terraform.tfvars
  TF_VAR_student_name: "connor"

jobs:
  check:
    # GitHub-hosted runner: Docker is available, /dev/kvm is not, so only the
    # plan and policy stages run here. This is where the CI state is recorded
    # on GitHub.
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v7

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: "1.17.0"
          terraform_wrapper: false

      - name: Check formatting
        run: terraform fmt -check -recursive

      - name: Initialize
        run: terraform init -input=false

      - name: Validate configuration
        run: terraform validate -no-color
```

### First push

```bash
git add .github/workflows/cicd.yml terraform.tfvars
git commit -m "CI: fmt, init, validate on cicd-enterprise"
git push -u origin cicd-enterprise
gh run watch
```

<img width="718" height="303" alt="image" src="https://github.com/user-attachments/assets/6a3df371-6185-4f7a-a2fd-76040f75ce25" />

## Beat 1: Break the formatting 

### In main.tf

Find the docker_network.segment resource and change the below line:

```bash
  name   = "${var.student_name}-${each.value}-net"
```

**TO**

```bash
name="${var.student_name}-${each.value}-net"
```

### Push it 

```bash
git add main.tf
git commit -m "Break formatting on purpose"
git push
gh run watch
```

<img width="900" height="529" alt="image" src="https://github.com/user-attachments/assets/50610f02-b476-477d-a1dc-6dc90c544fb2" />

### Fix it 

```bash
terraform fmt
git add main.tf
git commit -m "Fix formatting"
git push
gh run watch
```

<img width="785" height="272" alt="image" src="https://github.com/user-attachments/assets/7d29d8a6-0d15-4379-9921-e95d153d06c3" />

### Beat 2: Break validation

On that same line, change `var.student_name` to `var.student_nam`

```bash
git add main.tf
git commit -m "Break variable name on purpose"
git push
gh run watch
gh run view --log-failed
```
<img width="1068" height="457" alt="image" src="https://github.com/user-attachments/assets/6a69606c-5b3b-48d5-9678-9d870003597f" />


### Fix it 

change the name back to `var.student_name`

```bash
git add main.tf
git commit -m "Fix variable name"
git push
gh run watch
```

<img width="836" height="271" alt="image" src="https://github.com/user-attachments/assets/f86e505f-28e1-4bc6-86b1-39950333ceb3" />


### Beat 3: A push that starts no run

Give `main` the workflow

```bash
git checkout main
git merge cicd-enterprise
git push origin main
```

Run the lab's test

```bash
git commit --allow-empty -m "Does this trigger anything?"
git push origin main
gh run list --limit 3
```

<img width="874" height="84" alt="image" src="https://github.com/user-attachments/assets/653e81d9-35f4-40bd-88c8-9a199e8ea6e4" />

This image is expected as neither prior commits show up or resulted in a run

### Now do the same push on the lab's branch "cicd-enterprise"

```bash
git checkout cicd-enterprise
git commit --allow-empty -m "Now on the lab branch"
git push
gh run list --limit 3
```

<img width="877" height="82" alt="image" src="https://github.com/user-attachments/assets/e9e3cc53-5433-47b3-a014-9d02543cbd12" />

## Self hosted runner

A self-hosted runner is the GitHub Actions program running on your own machine instead of on GitHub's servers. It checks GitHub for jobs that match its labels (self-hosted, local) and runs them on your server, so the deploy job can use your Docker and /dev/kvm, which GitHub's own machines don't have.

### Get a registration token

```bash
cd ~/cicd-enterprise-build
REPO_URL=$(gh repo view --json url --jq .url)
RUNNER_TOKEN=$(gh api --method POST repos/{owner}/{repo}/actions/runners/registration-token --jq .token)
echo "$REPO_URL"
```

### Download, extract, and register the runner

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner
curl -o actions-runner-linux-x64.tar.gz -L https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz
tar xzf actions-runner-linux-x64.tar.gz
./config.sh --url "$REPO_URL" --token "$RUNNER_TOKEN" --labels local
```

<img width="723" height="458" alt="image" src="https://github.com/user-attachments/assets/08c79898-eec6-41c4-b379-92603b4dd5d0" />

### Install it as a service

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

## Add the steps to the workflow 

```yaml
      - name: Plan
        # The saved plan is a record of what this commit proposes, not an input
        # to the deploy job. The deploy job plans again on its own machine
        # against its own state.
        run: |
          terraform plan -no-color -input=false -out=tfplan
          terraform show -json tfplan > plan.json

      - name: Upload plan artifact
        uses: actions/upload-artifact@v4
        with:
          name: plan
          path: plan.json

      - name: Policy tests
        run: bash policies/check.sh plan.json service-images.yaml
```

## Create service-images.yaml

```bash
nano ~/cicd-enterprise-build/service-images.yaml
```

```bash
# service-images.yaml: the contract each image must satisfy
# images keys  = vms map key suffix (the profile: win11, win2025)
# services keys = the docker_container.service for_each key
images:
  win11:   { version: "11",   ram_min: "4G", cpu_min: 2, kvm: true, ports: [3389, 8006] }
  win2025: { version: "2025", ram_min: "2G", cpu_min: 2, kvm: true, ports: [3389, 8006] }
services:
  gitea:  { kvm: false, ports: [3000] }
  apache: { kvm: false, ports: [80] }
```

## Create policies/check.sh

```bash
mkdir policies
nano policies/check.sh
```

```bash
#!/usr/bin/env bash
# policies/check.sh - assert the plan's containers against service-images.yaml
# usage: bash policies/check.sh plan.json service-images.yaml
set -u

PLAN="${1:-plan.json}"
MANIFEST="${2:-service-images.yaml}"
violations=0

# manifest_field KEY FIELD -> one field's value from that profile's manifest line
manifest_field() {
  local line
  line=$(grep -E "^  $1:" "$MANIFEST" || true)
  if [ -n "$line" ] && echo "$line" | grep -q "$2:"; then
    echo "$line" | sed -E "s/.*$2:[[:space:]]*\"?([A-Za-z0-9.]+)\"?.*/\1/"
  fi
}

# manifest_ports KEY -> the port list from that profile's manifest line ("3000")
manifest_ports() {
  grep -E "^  $1:" "$MANIFEST" \
    | sed -E "s/.*ports:[[:space:]]*\[([^]]*)\].*/\1/"
}

# env_value KEY VAR -> the VALUE half of the planned "VAR=VALUE" env entry.
# jq: .resource_changes[] walks planned changes; select(...) matches the
# container by its for_each key (.index); .change.after is the planned new
# state; the ( .change.after.env // [] ) guard covers services with no env block.
env_value() {
  jq -r --arg n "$1" --arg v "$2=" '.resource_changes[]
    | select(.type == "docker_container" and .index == $n)
    | ((.change.after.env // [])[]? | select(startswith($v)) | ltrimstr($v))' "$PLAN"
}

# Build the work list from the plan first.
# In a resource_changes entry .index is the for_each key and .name is only the
# resource label ("windows" or "service"). A VERSION= env entry marks a Windows
# (dockur) container. Its profile is the part of the key after the LAST dash,
# because student names cannot contain dashes. Keys "gitea" and "apache" are
# the service lane. Service containers carry no env block at all, hence the
# ( .change.after.env // [] ) guard.
declare -A PROFILE   # for_each key -> manifest profile (win11, win2025, ...)
declare -A CNAME     # for_each key -> container name (.change.after.name)
WIN=""
SVC=""
while IFS=$'\t' read -r n name is_win; do
  CNAME["$n"]="$name"
  if [ "$is_win" = "true" ]; then
    profile="${n##*-}"
    if ! grep -qE "^  $profile:" "$MANIFEST"; then
      echo "VIOLATION: $name: unknown profile \"$profile\" (not in $MANIFEST)"
      violations=$((violations + 1))
      continue
    fi
    PROFILE["$n"]="$profile"
    WIN="$WIN $n"
  elif [ "$n" = "gitea" ] || [ "$n" = "apache" ]; then
    PROFILE["$n"]="$n"
    SVC="$SVC $n"
  fi
done < <(jq -r '.resource_changes[]
  | select(.type == "docker_container")
  | [.index, (.change.after.name // .index),
     (any((.change.after.env // [])[]?; startswith("VERSION=")) | tostring)]
  | @tsv' "$PLAN")

echo "== check 1: Windows containers map the virtualization devices and capability =="
for n in $WIN; do
  cname="${CNAME[$n]}"
  # host_path values of the planned device mappings
  devs=$(jq -r --arg n "$n" '.resource_changes[]
    | select(.type == "docker_container" and .index == $n)
    | ((.change.after.devices // []) | map(.host_path // "") | join(" "))' "$PLAN")
  miss=""
  echo " $devs " | grep -q " /dev/kvm " || miss="$miss /dev/kvm"
  echo " $devs " | grep -q " /dev/net/tun " || miss="$miss /dev/net/tun"
  # capabilities is a Block Set and should arrive as an array, but defend
  # against it serializing as an object: read the first block's add list in
  # either shape so a bad shape reports a named violation instead of a jq error
  net_admin=$(jq -r --arg n "$n" '.resource_changes[]
    | select(.type == "docker_container" and .index == $n)
    | (.change.after.capabilities // []) as $c
    | (if ($c | type) == "array" then ($c[0] // {}) else $c end)
    | ((.add // []) | any(.[]?; (ltrimstr("CAP_")) == "NET_ADMIN"))' "$PLAN")
  [ "$net_admin" = "true" ] || miss="$miss NET_ADMIN"
  if [ -n "$miss" ]; then
    echo "VIOLATION: $cname: missing:$miss"
    violations=$((violations + 1))
  else
    echo "OK: $cname: /dev/kvm and /dev/net/tun mapped, NET_ADMIN granted"
  fi
done

echo "== check 2: VERSION matches the manifest profile =="
for n in $WIN; do
  cname="${CNAME[$n]}"
  profile="${PROFILE[$n]}"
  want=$(manifest_field "$profile" version)   # 11 | 2025
  got=$(env_value "$n" VERSION)
  if [ "$got" != "$want" ]; then
    echo "VIOLATION: $cname: planned VERSION=$got but manifest $profile is version: $want"
    violations=$((violations + 1))
  else
    echo "OK: $cname: VERSION=$got matches manifest $profile"
  fi
done

echo "== check 3: RAM_SIZE and CPU_CORES meet the manifest floors =="
for n in $WIN; do
  cname="${CNAME[$n]}"
  profile="${PROFILE[$n]}"
  ram_min=$(manifest_field "$profile" ram_min)   # e.g. 4G
  cpu_min=$(manifest_field "$profile" cpu_min)   # e.g. 2
  ram=$(env_value "$n" RAM_SIZE)                 # e.g. 4G
  cpu=$(env_value "$n" CPU_CORES)                # e.g. 2
  # strip a trailing G and compare integers; missing or non-numeric values
  # fail the >= test and get reported like anything below the floor
  bad=""
  if [ -z "$ram" ] || ! [ "${ram%G}" -ge "${ram_min%G}" ] 2>/dev/null; then
    bad="$bad RAM_SIZE=${ram:-unset} (floor $ram_min)"
  fi
  if [ -z "$cpu" ] || ! [ "$cpu" -ge "$cpu_min" ] 2>/dev/null; then
    bad="$bad CPU_CORES=${cpu:-unset} (floor $cpu_min)"
  fi
  if [ -n "$bad" ]; then
    echo "VIOLATION: $cname:$bad"
    violations=$((violations + 1))
  else
    echo "OK: $cname: RAM_SIZE=$ram CPU_CORES=$cpu meet the floors ($ram_min, $cpu_min)"
  fi
done

echo "== check 4: Windows containers publish the guest channels =="
for n in $WIN; do
  cname="${CNAME[$n]}"
  # internal/protocol pairs the guest needs published; external ports are
  # student specific, so the plan is not checked for them
  missing=$(jq -r --arg n "$n" '.resource_changes[]
    | select(.type == "docker_container" and .index == $n)
    | (.change.after.ports // []) as $p
    | [ (if any($p[]?; ((.internal // 0) == 3389 and (.protocol // "") == "tcp"))
           then empty else "3389/tcp" end),
        (if any($p[]?; ((.internal // 0) == 3389 and (.protocol // "") == "udp"))
           then empty else "3389/udp" end),
        (if any($p[]?; ((.internal // 0) == 8006 and (.protocol // "") == "tcp"))
           then empty else "8006/tcp" end) ]
    | join(" ")' "$PLAN")
  if [ -n "$missing" ]; then
    echo "VIOLATION: $cname: missing published channels: $missing"
    violations=$((violations + 1))
  else
    echo "OK: $cname: 3389/tcp 3389/udp 8006/tcp published"
  fi
done

echo "== check 5: services publish their ports and stay off /dev/kvm =="
for n in $SVC; do
  cname="${CNAME[$n]}"
  profile="${PROFILE[$n]}"
  ports=$(manifest_ports "$profile")   # e.g. 3000
  bad=""
  # shellcheck disable=SC2086  # intentional: split "3389, 8006" into words
  for p in ${ports//,/ }; do
    hit=$(jq -r --arg n "$n" --argjson p "$p" '.resource_changes[]
      | select(.type == "docker_container" and .index == $n)
      | ((.change.after.ports // []) | any(.[]?; (.internal // 0) == $p))' "$PLAN")
    [ "$hit" = "true" ] || bad="$bad missing internal $p"
  done
  # the manifest says kvm: false for these images: no /dev/kvm may be mapped,
  # which is the property that lets them run on a GitHub-hosted runner
  kvm=$(jq -r --arg n "$n" '.resource_changes[]
    | select(.type == "docker_container" and .index == $n)
    | ((.change.after.devices // []) | any(.[]?; (.host_path // "") == "/dev/kvm"))' "$PLAN")
  if [ "$kvm" = "true" ]; then
    bad="$bad maps /dev/kvm (manifest kvm: false)"
  fi
  if [ -n "$bad" ]; then
    echo "VIOLATION: $cname:$bad"
    violations=$((violations + 1))
  else
    echo "OK: $cname: internal $ports published, no /dev/kvm mapped"
  fi
done

if [ "$violations" -gt 0 ]; then
  echo "$violations policy violation(s). Failing."
  exit 1
fi
echo "All policy checks passed."
```

## Push it 

```bash
git add .github/workflows/cicd.yml service-images.yaml policies/check.sh
git commit -m "CI: plan and policy tests"
git push
gh run watch
```

<img width="1468" height="389" alt="image" src="https://github.com/user-attachments/assets/471552eb-1f2b-4886-8b34-382a97652577" />

## Beat 5: The broken config

**Make all three faults in one commit:**

* Fault 1: in `main.tf`, inside `resource` "docker_container" "windows", delete the `/dev/kvm devices { }` block. Leave the `/dev/net/tun` block where it is.
* Fault 2: in `main.tf`, inside `locals` → `os_defaults` → `win2025`, change `version = "2025"` to `version = "10".`
* Fault 3: in `terraform.tfvars`, add `memory_mb = 2048` to the `connor-win11` entry. Leave `connor-win2025` in the file. The lab's example only shows win11, but you're adding one line, not replacing the block.

### Push 

```bash
terraform fmt
git add main.tf terraform.tfvars
git commit -m "broken config"
git push
gh run watch
gh run view --log-failed
```

<img width="977" height="353" alt="image" src="https://github.com/user-attachments/assets/05b7c456-e1af-49b5-9300-d17dbee0102f" />

## Gated Apply and Smoke Tests

### Create the smoke test script

```bash
cd ~/cicd-enterprise-build
mkdir tests
nano tests/smoke.sh
```

```bash
#!/usr/bin/env bash
# tests/smoke.sh - prove the guests and services answer, not just that containers exist
# usage: bash tests/smoke.sh <student_name> [all|vms|services]
#
# Services and Windows VMs have different lifecycles, so they get different
# gates. A service is up in seconds and must answer its port. A Windows VM
# boots from a dockur install ISO and writes its disk over 20-40 minutes, so
# "RDP is not up yet" is normal on a healthy first boot and must not fail the
# run. The Windows gate is health-based: a guest that is installing or booted
# is healthy; only a crash loop or a detected boot failure fails.
set -u

STUDENT="${1:-${TF_VAR_student_name:-}}"
[ -n "$STUDENT" ] || { echo "usage: smoke.sh <student_name> [all|vms|services]" >&2; exit 2; }
MODE="${2:-all}"
FAIL=0
ip=127.0.0.1   # published ports answer on loopback; docker port gives the port number

# One entry per container this lab applies: container name -> probe spec
declare -A PROBES=(
  ["${STUDENT}-win11"]="rdp:3389"
  ["${STUDENT}-win2025"]="rdp:3389"
  ["${STUDENT}-gitea"]="http:3000"
  ["${STUDENT}-apache"]="http:80"
)

# The mode narrows the run list: vms = the two Windows entries,
# services = gitea and apache, all = everything
containers=("${STUDENT}-win11" "${STUDENT}-win2025" "${STUDENT}-gitea" "${STUDENT}-apache")
case "$MODE" in
  all)      ;; # everything
  vms)      containers=("${STUDENT}-win11" "${STUDENT}-win2025") ;;
  services) containers=("${STUDENT}-gitea" "${STUDENT}-apache") ;;
  *) echo "usage: smoke.sh <student_name> [all|vms|services]" >&2; exit 2 ;;
esac

# rdp_probe HOST PORT -> 0 when a booted Windows guest answers the RDP negotiation.
# QEMU's user-mode NAT completes the TCP handshake whether or not the guest's
# RDP service is listening, so nc -z cannot tell "container running" from
# "guest booted". The probe sends a 19-byte TPKT + X.224 Connection Request
# carrying an RDP negotiation request and reads 2 bytes back: a booted Windows
# answers with a Connection Confirm starting 0x03 0x00, an unbooted guest
# answers nothing (the connection just closes). NUL bytes cannot survive in a
# bash variable, so compare the hex text od prints.
rdp_probe() {
  local hex
  hex=$(timeout 8 bash -c '
    exec 3<>"/dev/tcp/$1/$2" || exit 1
    printf "\x03\x00\x00\x13\x0e\xe0\x00\x00\x00\x00\x00\x01\x00\x08\x00\x00\x00\x00\x00" >&3
    head -c 2 <&3
  ' _ "$1" "$2" 2>/dev/null | od -An -tx1 | tr -d ' \n')
  [ "$hex" = "0300" ]
}

# boot_failed NAME -> 0 when dockur/QEMU logged a boot failure: the guest never
# wrote a bootable disk and the UEFI firmware fell back to the install DVD until
# it timed out. A healthy install also logs "BdsDxe: skipped ... HARDDISK" while
# it boots the DVD first, so that is NOT a failure signal. The definitive line is
# "No bootable option or device was found" (present once on a broken guest such
# as a Server 2025 install that never finished, absent on a healthy win11).
boot_failed() {
  docker logs "$1" 2>&1 | grep -aq 'No bootable'
}

# probe KIND PORT -> 0 when a service answers on loopback
probe() {
  case "$1" in
    http) curl -sf -o /dev/null --max-time 5 "http://127.0.0.1:$2/" ;;
    rdp)  rdp_probe 127.0.0.1 "$2" ;;
    *)    return 1 ;;
  esac
}

for name in "${containers[@]}"; do
  pmap="${PROBES[$name]}"    # e.g. rdp:3389
  kind="${pmap%%:*}"         # rdp | http
  internal="${pmap##*:}"     # guest-side port
  echo "== smoke: $name =="

  # 1) container-level reboot detector: status, start time and restart count
  #    stable for 60s. This is the crash/restart loop check for every kind. It
  #    cannot see a QEMU boot loop (the container stays up while the guest
  #    reboots); that is what boot_failed covers for Windows.
  read -r s1 t1 rc1 <<<"$(docker inspect -f '{{.State.Status}} {{.State.StartedAt}} {{.RestartCount}}' "$name" 2>/dev/null || echo missing)"
  sleep 60
  read -r s2 t2 rc2 <<<"$(docker inspect -f '{{.State.Status}} {{.State.StartedAt}} {{.RestartCount}}' "$name" 2>/dev/null || echo missing)"
  if [ "$s1" != "running" ] || [ "$s2" != "running" ] \
     || [ "$t1" != "$t2" ] || [ "$rc1" != "$rc2" ]; then
    echo "FAIL: $name: status $s1 -> $s2, started $t1 -> $t2 (reboot loop or crash)"
    FAIL=1
    continue
  fi
  echo "OK: $name: status running, started $t1 stable for 60s"

  # 2) guest/service signal: docker port maps the guest-side port to a
  #    student-chosen host port, so the script never hardcodes external ports
  hp=$(docker port "$name" "$internal/tcp" 2>/dev/null | head -n 1)
  port="${hp##*:}"           # host port = number after the last colon

  if [ "$kind" = "http" ]; then
    # Services must answer their port, twice (the second probe catches a
    # service that came up then died).
    if [ -z "$port" ] || ! probe "$kind" "$port"; then
      echo "FAIL: $name: $ip:$port never answered (container running != service up)"
      FAIL=1
      continue
    fi
    sleep 30
    if ! probe "$kind" "$port"; then
      echo "FAIL: $name: $ip:$port answered, then went away (flapping)"
      FAIL=1
      continue
    fi
    echo "OK: $name: $ip:$port answered and still answering"
    continue
  fi

  # Windows: health-based gate. A boot failure is a hard fail; installing and
  # booted are both healthy. This is the difference from a service: a guest mid
  # install has no RDP yet and that is fine.
  if boot_failed "$name"; then
    echo "FAIL: $name: boot failure -- 'No bootable option or device was found'. The install never wrote a bootable disk and UEFI fell back to the DVD. Not a timeout; the guest is broken."
    FAIL=1
    continue
  fi
  if [ -n "$port" ] && rdp_probe "$ip" "$port"; then
    # Booted and answering RDP. Re-probe once to catch a flapping boot loop.
    sleep 30
    if ! rdp_probe "$ip" "$port"; then
      echo "FAIL: $name: $ip:$port answered RDP, then went away (flapping boot loop)"
      FAIL=1
      continue
    fi
    echo "OK: $name: guest booted, RDP answering on $ip:$port"
    continue
  fi
  echo "OK: $name: first-boot install in progress (no boot error, RDP not up yet) -- healthy path, guest boots later"
done

if [ "$FAIL" -ne 0 ]; then
  echo "Smoke tests failed."
  exit 1
fi
echo "All smoke tests passed."
```

### Create the service test file

```bash
mkdir ci
nano ci/github-services.tfvars
```

```bash
# ci/github-services.tfvars: the gitea + apache test lane that runs on
# GitHub-hosted runners. vms = {} so no dockur containers are planned:
# GitHub runners have Docker but no /dev/kvm, so Windows VMs cannot run there.
student_name = "ci"
networks     = ["devops", "web"]
vms          = {}
services = {
  "gitea" = {
    image   = "gitea/gitea"
    network = "devops"
    ports   = [{ internal = 3000, external = 3000 }]
  }
  "apache" = {
    image   = "httpd"
    network = "web"
    ports   = [{ internal = 80, external = 80 }]
  }
}
```

### Add two jobs to cicd.yml

```bash
  services-test:
    # The gitea + apache lane: these images run fine on GitHub runners, which
    # is why the lab tests them here.
    runs-on: ubuntu-latest
    env:
      # Must match student_name in ci/github-services.tfvars
      TF_VAR_student_name: "ci"
    steps:
      - name: Check out repository
        uses: actions/checkout@v7

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: "1.17.0"
          terraform_wrapper: false

      - name: Initialize
        run: terraform init -input=false

      - name: Apply test services
        # vms = {} in that file keeps the dockur containers out of this lane
        run: terraform apply -input=false -auto-approve -var-file=ci/github-services.tfvars

      - name: Service smoke tests
        run: bash tests/smoke.sh "$TF_VAR_student_name" services

      - name: Cleanup
        # Throwaway lane: if destroy fails the runner VM is discarded anyway
        if: always()
        run: terraform destroy -input=false -auto-approve -var-file=ci/github-services.tfvars

      - name: Collect service evidence
        if: failure()
        run: |
          mkdir -p svc-evidence
          for c in ci-gitea ci-apache; do
            docker inspect "$c" > "svc-evidence/$c.inspect" 2>&1 || true
            docker logs --tail 200 "$c" > "svc-evidence/$c.log" 2>&1 || true
          done

      - name: Upload service evidence
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: service-evidence
          path: svc-evidence

  deploy:
    needs: [check, services-test]
    # Pull requests check only: only a push can reach the approval gate and the
    # machine that runs the Windows VM containers
    if: github.event_name == 'push'
    # runs-on is a label match: the self-hosted runner on the student's own
    # machine carries the custom label "local". That machine owns the Docker
    # daemon with /dev/kvm and sends the run state back to GitHub.
    runs-on: [self-hosted, local]
    # Required-reviewer approval gate. Create it once with
    # gh api --method PUT repos/{owner}/{repo}/environments/enterprise-build --input -
    # listing yourself as reviewer, with prevent_self_review false.
    environment: enterprise-build
    steps:
      - name: Check out repository
        # git clean -ffdx would delete terraform.tfstate from the persistent
        # runner workspace and the next apply would recreate existing containers
        uses: actions/checkout@v7
        with:
          clean: false

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: "1.17.0"
          terraform_wrapper: false

      - name: Initialize
        run: terraform init -input=false

      - name: Plan
        # Local state, persistent infrastructure: "No changes" on a docs-only
        # commit is the calm path
        run: terraform plan -no-color -input=false -out=tfplan

      - name: Apply
        run: terraform apply -input=false -auto-approve tfplan

      - name: Smoke tests
        run: bash tests/smoke.sh "$TF_VAR_student_name"

      - name: Collect boot evidence
        if: failure()
        run: |
          mkdir -p boot-evidence
          for c in "$TF_VAR_student_name-win11" "$TF_VAR_student_name-win2025" "$TF_VAR_student_name-gitea" "$TF_VAR_student_name-apache"; do
            docker inspect "$c" > "boot-evidence/$c.inspect" 2>&1 || true
            docker logs --tail 200 "$c" > "boot-evidence/$c.log" 2>&1 || true
          done

      - name: Upload boot evidence
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: boot-evidence
          path: boot-evidence
```

### Push the job

```bash
git add .github/workflows/cicd.yml tests/smoke.sh ci/github-services.tfvars
git commit -m "CI: services-test lane, deploy job, smoke tests"
git push
gh run watch
```

<img width="1463" height="594" alt="image" src="https://github.com/user-attachments/assets/87528582-d365-4cce-985a-8abebe0939ed" />

### Fix the 3 faults in terraform.tfvars and main.tf

```bash
terraform fmt
```

### Stop the runner and push the fix 

```bash
cd ~/actions-runner && sudo ./svc.sh stop && sudo ./svc.sh status
cd ~/cicd-enterprise-build
git add main.tf terraform.tfvars
git commit -m "Fix: restore /dev/kvm, VERSION 2025, win11 RAM default"
git push
```

<img width="730" height="408" alt="image" src="https://github.com/user-attachments/assets/87848beb-a619-43f8-abc2-d8efe91b9afe" />

### Start the runner 

```bash
cd ~/actions-runner && sudo ./svc.sh start
cd ~/cicd-enterprise-build && gh run watch
```

<img width="925" height="320" alt="image" src="https://github.com/user-attachments/assets/5ae94d94-4c81-4439-abab-86f10c2f10ea" />

## PR Gating and Sabotage

### Make a branch off the lab branch

```bash
cd ~/cicd-enterprise-build
git checkout cicd-enterprise
git pull
git checkout -b tidy-readme
```

### Create a README.md and push it 

```bash
git add README.md
git commit -m "Add README"
git push -u origin tidy-readme
gh pr create --base cicd-enterprise --head tidy-readme \
  --title "Add README" \
  --body "Lesson 6: PR gating test"
```

### Read the run

```bash
gh run list --branch tidy-readme --limit 1
gh run view
```

<img width="1467" height="330" alt="image" src="https://github.com/user-attachments/assets/aed67dd0-1fc4-440a-9586-cf1a0da8c2d2" />

### Merge it 

```bash
gh pr merge tidy-readme --merge
gh run watch
```

<img width="1468" height="348" alt="image" src="https://github.com/user-attachments/assets/9539e4fe-e972-41bf-9705-b3b04d360d70" />

### Update local copy

```bash
git checkout cicd-enterprise
git pull
```

### Push with the chosen fault

```bash
git add main.tf terraform.tfvars
git commit -m "Sabotage: <your fault>"
git push
gh run watch
gh run view --log-failed
```

<img width="1470" height="557" alt="image" src="https://github.com/user-attachments/assets/ad927f26-069d-4544-be14-ff343b61be73" />

### Fix it and push again

```bash
git add main.tf terraform.tfvars
git commit -m "Fix sabotage"
git push
gh run watch
```
<img width="1470" height="806" alt="image" src="https://github.com/user-attachments/assets/0b2475b9-045d-4614-87a5-66fd0fcbffce" />

## Run URLs

<img width="1013" height="237" alt="image" src="https://github.com/user-attachments/assets/1f511bea-50e2-44f9-9eda-a4a37a678615" />


