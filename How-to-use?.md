# Starting

_Steps below do not apply to pi-control running in a Docker container._

**Important : set current directory to app root else it won't be able to read config file**

- To execute tests : use provided script: **./scripts/test.sh**

- To start web-services : use provided script : **./scripts/start.sh**.
  *  An install self-check can be processed by adding _--check_ switch to command line.
  *  And in all cases, a configuration self-check will be processed before server starts.
So, please have a look closefully at standard output for errors.

- To stop it : terminate it (CTRL+C, or send SIGTERM) !

# Shooting services

All URLs listed in [API section](https://github.com/djey47/pi-control/wiki/API-reference) of this wiki. Simply go to service URL with a web browser / web client as wget.

## Examples

### Getting global log:

_$ wget http://localhost:4600/big_brother.json_

### Shutting ESXi down:

_$ wget http://localhost:4600/control/esxi/off_

