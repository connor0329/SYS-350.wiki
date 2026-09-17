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

**KVM** group - controls access to `/dev/kvm` which is the node that exposes hardware virtualization extensions

**libvirt** group - allows access to the `libvirt` socket which allows tools like `virsh` and `virt-install` to talk to the libvirt daemon. This allows you to send commands like (start/stop/create VMs) without sudo every time.  

### Start and enable the install + verification

```bash
sudo systemctl enable --now libvirtd
virsh list --all
```

## Creating KVM VM (Ubuntu Server 22.04.5 LTS)

### Download the Ubuntu Server ISO

```bash
sudo wget -P /var/lib/libvirt/images/ \
  https://releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso
```

### Create the VM with virt-install

`virt-install` is the cmd tool for creating new KVM virtual machines

```bash
sudo virt-install \
  --name ubuntu-server \
  --ram 4096 \
  --vcpus 4 \
  --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \
  --cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
  --os-variant ubuntu22.04 \
  --network bridge=virbr0 \
  --graphics vnc,listen=127.0.0.1,port=-1 \
  --boot uefi
```

This will hang on "Domain is still running" which is expected. You will need to finish the install via the the web UI at `https://<yourServerIP>:9090. 

### Web UI finishing install

<img width="662" height="620" alt="image" src="https://github.com/user-attachments/assets/f71020c8-b068-4cbd-8d6b-b565374b2c91" />

* Use the cncs-sysadmin credentials to log in 
* Once logged in enable **administrative access** using the same credentials 

#### Virtual Machines

Select System > Virtual Machines

<img width="728" height="460" alt="image" src="https://github.com/user-attachments/assets/6a34fa55-2df3-4985-a8bd-2cee7226192d" />

Select the VM > Console

<img width="680" height="589" alt="image" src="https://github.com/user-attachments/assets/68e69da0-a85f-476c-bb04-89fca130b497" />

Go through the installer prompts

## KVM Lifecycle Management 

### Confirm the VM is running, shut it down and verify it's powered off

```bash
virsh list --all
virsh shutdown ubuntu-server
virsh list --all
```

<img width="270" height="66" alt="image" src="https://github.com/user-attachments/assets/4ab4e706-4caa-40c1-9d29-0c05f7dd5b2f" />

### Start it back up and verify again 

```bash
virsh start ubuntu-server
virsh list --all
```

<img width="302" height="62" alt="image" src="https://github.com/user-attachments/assets/99f8d51b-8dd4-4a3c-a85f-8603eebe8448" />

### Force stop, verify, then start it back up 

```bash
virsh destroy ubuntu-server
virsh list --all
virsh start ubuntu-server
```

<img width="358" height="227" alt="image" src="https://github.com/user-attachments/assets/8fafa46a-00b3-4f06-be7a-76b0f2801857" />

## KVM Snapshots and Recovery

### Shutdown the VM and create a snapshot

VMs should ideally be shut off before taking a snapshot

```bash
virsh shutdown ubuntu-server
virsh snapshot-create-as --domain ubuntu-server \
  --name "pre-change" \
  --description "Baseline before making a change"
virsh snapshot-list ubuntu-server
````

<img width="374" height="70" alt="image" src="https://github.com/user-attachments/assets/3cbfbf5c-e732-447b-99ed-ef3f016d9122" />

### Start the VM and make a change, then shut it back off

Making a change will verify the snapshot is working as intended, as it will revert to the snapshotted state

```bash
virsh start ubuntu-server
touch ~/proof-of-change.txt   # run inside the VM, not on the Server
virsh shutdown ubuntu-server
```

<img width="256" height="29" alt="image" src="https://github.com/user-attachments/assets/8635f603-b6e3-4fd3-b95e-0689ea42babb" />

### Revert to the snapshot, start the VM, and confirm the revert

```bash
virsh snapshot-revert ubuntu-server --snapshotname "pre-change"
virsh start ubuntu-server
ls ~/proof-of-change.txt
```

<img width="329" height="30" alt="image" src="https://github.com/user-attachments/assets/a0e4bf9a-2879-4e4d-82dd-4b0d431ceb75" />


## Create a Run Docker Container

A docker container is a running instance of an image. It's fast to start because it only adds a thin writable layer on top of the image's read-only layers.

* Docker containers are lightweight and an isolated process that contains an app and it's dependencies on the host kernel instead of running a full OS. 

### Install Docker and pull the nginx image to be hosted in the container

```bash
sudo apt install docker.io docker-compose-v2
sudo docker pull nginx:latest
```

### Add you user to the Docker group for sudo-less commands

```bash
sudo usermod -aG docker connor
```

### Run the container 

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  -v /data/nginx/html:/usr/share/nginx/html:ro \
  nginx:latest
```

* Maps the host port 8080 to the container port 80
* Mounts a read only volume

### Confirm it's running 

```bash
docker ps
curl http://localhost:8080
```

<img width="1025" height="161" alt="image" src="https://github.com/user-attachments/assets/cfa87981-ed1e-48a1-b91c-e9fed8059e89" />

### Stop the container and confirm 0 errors

```bash 
docker stop web-server
docker ps -a 
```

<img width="916" height="49" alt="image" src="https://github.com/user-attachments/assets/26c0ab34-fa63-4555-945a-10d600f95592" />

## Docker Snapshot and Recovery

### Start the container, and commit the unchanged state as your baseline image

```bash
docker commit web-server web-server-baseline:v1
docker images | grep web-server-baseline
```

<img width="775" height="67" alt="image" src="https://github.com/user-attachments/assets/8ed941eb-0cbc-443f-b457-285681f1a38d" />

### Make a change in the container and make sure its there 

```bash
docker exec -it web-server sh -c "echo hello > /usr/share/nginx/test.html"
docker exec web-server cat /usr/share/nginx/test.html
```

<img width="677" height="47" alt="image" src="https://github.com/user-attachments/assets/3ebacb0e-629a-44b8-952e-cfe99b02a239" />


### Remove the changed container 

```bash
docker stop web-server
docker rm web-server
```

### Restore by running a new container from the baseline image (pre-change state)

```bash
docker run -d --name web-server-restored -p 8080:80 web-server-baseline:v1
docker exec web-server-restored cat /usr/share/nginx/test.html
```

<img width="682" height="60" alt="image" src="https://github.com/user-attachments/assets/2919fe75-50ca-4921-b5b6-2ed4ec8f76a8" />
