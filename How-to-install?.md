# What do those terms mean ?
- Hypervisor (or target server) : machine you want to control or monitor drives
- Client : your device, which will run pi-control app to provide services. Raspberry Pi or equivalent strongly recommended !

# Requirements
- Hypervisor should be VMWare ESXi 5.5.  

_May work under 5.1 and > 5.5 but so far untested_

- Target server must be accessible from SSH client on default port (22), without password.

_Generate a key pair then append public key to **~/etc/ssh/authorized_keys** file on hypervisor._

Don't forget to connect to hypervisor at least once via SSH.

# Installing

## From docker image (new!)

### a. For raspberry PI
On DockerHub: https://hub.docker.com/r/djey/pi-control-raspbian/

To create and start a container from the image, you should try with:
    
    docker run -d -p 4600:4600 -e ESXI_HOST='192.168.1.10' -e ESXI_USER='root' -e ESXI_MAC_ADDR='AB:CD:EF:FE:DC:BA' -e LAN_BROADCAST_ADDR='192.168.1.254' -v /home/rpi/.ssh:/root/.ssh -v /etc/localtime:/etc/localtime --restart=always --net=host --name pi-control djey/pi-control-raspbian:0.2
    
### b. For x64 Linux

On DockerHub: https://hub.docker.com/r/djey/pi-control-linux-x64/

To create and start a container from the image, you should try with:
    
    docker run -d -p 4600:4600 -e ESXI_HOST='192.168.1.10' -e ESXI_USER='root' -e ESXI_MAC_ADDR='AB:CD:EF:FE:DC:BA' -e LAN_BROADCAST_ADDR='192.168.1.254' -v /home/jdoe/.ssh:/root/.ssh -v /etc/localtime:/etc/localtime --restart=always --net=host --name pi-control djey/pi-control-linux-x64:0.2

### Things you should customize

- Host port to access the services: _-p [host port]:80_
- ESXi's address: _ESXI_HOST='[ip]'_
- ESXi's user name: _ESXI_USER='[name]'_
- ESXi's MAC address: _ESXI_MAC_ADDR='[mac]'_
- Network Broadcast address: _LAN_BROADCAST_ADDR='[ip]'_
- Host location to SSH keys (via Docker volume): _-v [path]:/root/.ssh_

This way does not require any additional configuration (yay!)

### XPenology users with SynoDocker

- Limitations in DSM 5.2 prevent from starting container correctly from GUI; use root shell instead
- Host location to ssh keys is **/root/.ssh**

### Remarks about using host networking
Run command now uses host networking to perform wakeonlan calls correctly; default docker0 interface (bridge) does not allow that.

## The 'old' way

### From release package

- Client must have *ssh* and *wakeonlan* utilities available.

_Think apt-get install ..._

- Set up Ruby v2.0.0+ onto your client device:

_see http://rvm.io/_

- Make sure **bundler** gem is installed, else: 

  _$ gem install bundler_

- Download archive (Raw button click) from **release** directory

- Extract contents from archive to directory of your choice.

- Issue following command from **./web-services** source directory to fetch all required gems:

  _$ bundle install_ 

### From sources (for developers)

- Set up Git onto your client device:

_see https://help.github.com/articles/set-up-git#platform-linux_

- Clone this repository on a safe location of device:

  _$ git clone https://github.com/djey47/pi-control.git_

or _$ git clone git@github.com:djey47/pi-control.git_

- Issue following command from **./web-services** source directory to fetch all required gems:

  _$ bundle install_ 

Done? So now head to [configuration section](https://github.com/djey47/pi-control/wiki/How-to-configure%3F).