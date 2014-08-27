# pi-control wiki

## Start with 3 simple steps:

1. [Install](https://github.com/djey47/pi-control/wiki/How-to-install%3F) 

1. [Configure](https://github.com/djey47/pi-control/wiki/How-to-configure%3F)

1. [Run!](https://github.com/djey47/pi-control/wiki/How-to-use%3F)

## API reference

Please head to this [page](https://github.com/djey47/pi-control/wiki/API-reference).

## Logging

### Standard output

By default, logs are written to standard output so you can redirect them where you like.

### Big Brother file

To know what's going on, service requests are written to a particular file, which is **./web-services/logs/big_brother.log**.

To view this file: 
* either display it from command line,
* or shoot this service URL with a web client : **/big_brother.json**

## Fiddling with SMART item statuse

### (1) Health Status

Should be interpreted 'as is' (no worst, no threshold).

### (4) Read Error Count

WARN : worst <= threshold 
OK : value >= threshold
KO : value < threshold






