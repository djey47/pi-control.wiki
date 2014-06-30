# How to install pi-control ?

## What do those terms mean ?
- Hypervisor (or target server) : machine you want to control or monitor drives
- Client : your device, which will run pi-control app to provide services. Raspberry Pi or equivalent strongly recommended !

## Requirements
- Hypervisor should be VMWare ESXi 5.5.  _may work under 5.1 but so far untested_
- Client must have *ssh* and *wakeonlan* utilities available. _Think apt-get install ..._
- Target server must be accessible from SSH client on default port (22), without password (public key copied to **~/.ssh/authorized_keys** file).
- Target server IP must be in **~/.ssh/known_hosts** files on source ! Otherwise esxi/off command will fail. _To do this, use *ssh* to once connect target server manually._

## Installing
- Clone this repo on a safe location of your client device
- Set configuration accordingly and make backup of it : **/pi-control/web-services/conf/pi-control.yaml**
- Done !

