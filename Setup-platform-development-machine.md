*Note - work in progress: trying to find a solution for using the platform-dev hostname; this is currently giving problems when the Rancher network agent is started*

# Basic Ubuntu installation

1. Download Ubuntu Server 14.04 LTS: <http://www.ubuntu.com/download/server>

2. Create new VirtualBox virtual machine:

  * Type: Linux, Version: Ubuntu (64 bit)

  * Memory: 2GB+

  * Create a virtual hard drive, VDI, dynamically allocated, 16GB

3. Update settings:

  * Storage > CD: select downloaded Ubuntu iso

  * Network > Adapter 1: attached to bridged adapter

4. Start the virtual machine and install Ubuntu:

  * Set timezone to UTC

  * Install OpenSSH server

5. After reboot, login to check the assigned IP address

6. SSH into the freshly installed Ubuntu installation, and update:

        sudo apt-get update
        sudo apt-get dist-upgrade

# Install Docker

1. Download and run Docker installation script:

        wget -qO- https://get.docker.com/ | sh

Also see: <https://docs.docker.com/installation/ubuntulinux/>

# Create snapshot

1. Shutdown the virtual machine.

2. Open the Snapshots view and click on 'Take Snapshot'.

# Install Rancher

## Management Interface

1. Add IP of virtual machine to the hosts files of the development workstation AND the virtual machine, e.g.:

        192.168.0.101	platform-dev

2. Start the Rancher management server:

        sudo docker run -d --restart=always -p 8080:8080 --add-host "platform-dev:<ip of virtual machine>" --name rancher-mgmt rancher/server

3. Browse to the management interface: http://platform-dev:8080

4. Enable Access Control

Also see: <http://rancherio.github.io/rancher/docs/installing-rancher/installing-server/>

## Agent

1. Go to the add custom host page: <http://platform-dev:8080/static/infrastructure/hosts/add/custom>

2. Add all labels:

        mgmt=true
        platform=true
        backend=true
        frontend=true

3. Copy the docker run command from step 4 and paste this into an editor

4. Add the following parameter to the docker run command:

        --add-host "platform-dev:<ip of virtual machine>"

5. Run the command on the virtual machine.

6. Wait 1-2 minutes for the agent to finish the initial run.
