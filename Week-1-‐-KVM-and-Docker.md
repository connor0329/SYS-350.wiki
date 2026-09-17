# Lab

## KVM Install

KVM is a kernel-based VM that is a linux feature used to turn the kernel into a hypervisor. This allows it to run multiple isolated virtual machines directly on the hardware. KVM is the tech that Proxmox runs on. 

### Update packages and install KVM packages 

```bash
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \
bridge-utils virtinst virt-manager cockpit cockpit-machines
```

### Add your user to the libvirt group

```bash
sudo usermod -aG libvirt connor
sudo usermod -aG kvm connor
```

### Start and enable the install + verification

```bash
sudo systemctl enable -now libvirtd
virsh list -all
```