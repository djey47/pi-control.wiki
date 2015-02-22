# What do those terms mean ?
- Hypervisor (or target server) : machine you want to control or monitor drives
- Client : your device, which will run pi-control app to provide services. Raspberry Pi or equivalent strongly recommended !

# Requirements
- Hypervisor should be VMWare ESXi 5.5.  

_May work under 5.1 but so far untested_

- Client must have *ssh* and *wakeonlan* utilities available.

_Think apt-get install ..._

- Target server must be accessible from SSH client on default port (22), without password.

_Generate a key pair then append public key to **~/etc/ssh/authorized_keys** file on hypervisor._

Don't forget to connect to hypervisor via SSH at least once.

# Installing

- Set up Ruby v2.0.0+ onto your client device:

_see http://rvm.io/_

- Make sure **bundler** gem is installed, else: 

  _$ gem install bundler_

## From release

- Download archive (Raw button click) from **release** directory

- Extract contents from archive to directory of your choice.

## From sources (for developers)

- Set up Git onto your client device:

_see https://help.github.com/articles/set-up-git#platform-linux_

- Clone this repository on a safe location of device:

  _$ git clone https://github.com/djey47/pi-control.git_

or _$ git clone git@github.com:djey47/pi-control.git_

## Then, in any case:

- Issue following command from **./web-services** source directory to fetch all required gems:

  _$ bundle install_ 

- Done ! Now head to [configuration section](https://github.com/djey47/pi-control/wiki/How-to-configure%3F).