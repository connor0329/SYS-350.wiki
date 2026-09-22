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




