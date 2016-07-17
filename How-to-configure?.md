_When running pi-control in a Docker container, configuration should be changed before launching run command only._

Please watch and update **./web-services/conf/pi-control.yml** accordingly:

- Set *app/is-production* flag to false when developing, true when running on a server, as:
  - dev mode (false) replaces system calls with mocks
  - production mode (true) allows access from other machines

- (optional) Give a value to *app/server-port* param to use a specific service port. Default is 4600.

- (optional) Give a value to *app/cache-directory* param to use a specific location to store cache files. Default is /tmp/pi-control-cache.

- Define *esxi/hostname* and *esxi/user* params for app to access ESXi hypervisor via SSH.

- Also requires MAC address of hypervisor (*esxi/mac-address*) and LAN broadcast address (*lan/broadcast-address*).

Done ? Now let's [run](https://github.com/djey47/pi-control/wiki/How-to-use%3F) it!
