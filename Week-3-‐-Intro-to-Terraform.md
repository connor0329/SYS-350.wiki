# Lab

## Install Terraform

Terraform is a tool that is ued to build and manage VMs, containers, and networks using configuration files that you write, instead of executing commands. You describe what you want and Terraform will compare that to what already exists. It then creates, changes, or deletes things to match what you want. 

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```