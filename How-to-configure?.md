Please watch and update **./web-services/conf/pi-control.yml** accordingly:

- Set *app/is-production* flag to false when developing, true when running on a server (allowing access from other machines).

- Define *esxi/hostname* and *esxi/user* params for app to access ESXi hypervisor via SSH.

- Also requires MAC address of hypervisor (*esxi/mac-address*) and LAN broadcast address (*lan/broadcast-adress*).
