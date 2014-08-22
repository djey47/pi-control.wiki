# What do those terms mean ?
- Hypervisor (or target server) : machine you want to control or monitor drives
- Client : your device, which will run pi-control app to provide services. Raspberry Pi or equivalent strongly recommended !

# Requirements
- Hypervisor should be VMWare ESXi 5.5.  

_may work under 5.1 but so far untested_

- Client must have *ssh* and *wakeonlan* utilities available.

 _Think apt-get install ..._

- Target server must be accessible from SSH client on default port (22), without password.

_Generate a key pair then copy public key to **~/.ssh/authorized_keys** file on hypervisor._

- Target server IP must be in **~/.ssh/known_hosts** files on client! Otherwise esxi/off command will fail. 

_To do this, use *ssh* to once connect target server manually._

# Installing

- Set up Ruby v2.0.0+ onto your client device:

_see http://rvm.io/_

- Make sure **bundler** gem is installed: 

_$ gem install bundler_

- Set up Git onto your client device:

_see https://help.github.com/articles/set-up-git#platform-linux_

- Clone this repository on a safe location of device:

_$ git clone https://github.com/djey47/pi-control.git_

or

_$ git clone git@github.com:djey47/pi-control.git_

- Issue following command from **./web-services** source directory to fetch all required gems:

_$ bundle install_ 

- Done ! Now head to [configuration section](https://github.com/djey47/pi-control/wiki/How-to-configure%3F).