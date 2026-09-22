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
