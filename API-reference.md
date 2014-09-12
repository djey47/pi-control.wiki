# HTTP status codes 

*(will depend on services)*

- **200** : OK, JSON in response body
- **204** : OK, no response body
- **400** : KO, invalid argument specified
- **404** : KO, asked item not found
- **500** : KO, generic system error
- **503** : KO, could not reach ESXI host properly.

# Service URLs:
Server port is configurable, defaulted to **4600**.

## Warning about esxcli related commands !
All services involving calls to esxcli app via SSH currently cause issues when launching too many requests to esxcli. 
There's no system to handle simultaneous esxcli commands at hypervisor's side, so please use these services wisely.
More info about the issue: https://github.com/djey47/pi-control/issues/14

## Basic

### /
Just as a proof that server is alive :)

### /big_brother.json
Returns contents of *big_brother.log* file

> **big_brother.json** : {"events":["EVT1", ... , "EVTn"]}

## Control

### /control/esxi/status.json
Returns status of hypervisor (uses ping and ssh)

> **status.json** : {"status":"STATE"}
- **STATE** :  UP|UP, RUNNING|DOWN

### /control/esxi/on
Turns on hypervisor (uses wakeonlan)

### /control/esxi/off
Turns off hypervisor (uses ssh to connect, then poweroff)

### /control/esxi/schedule/enable/[on_time]/[off_time]
Turns hypervisor on at on_time (00:00 -> 23:59), off at off_time (uses crontab)

### /control/esxi/schedule/disable
Erases scheduled on/off events - *bugged : does not work for now*
See issue #1.

### /control/esxi/schedule/status
Returns current schedule if set, or disabled

> **status.json** : {"status":{"on_at":"HH:MM","off_at":"HH:MM"}} OR {"status":"disabled"}

### /control/esxi/vms.json
Returns list of hypervisor's virtual machines (uses esxcli via ssh)

> **vms.json** : {"virtualMachines":[VM1, ... , VMn]}
- **VM** : {"id":"ID","name":"NAME","guest_os":"GUEST_OS"}

### /control/esxi/vm/[vm_id]/status.json 
Returns status (ON/OFF) of specified virtual machine (uses esxcli via ssh)

> **status.json** : {"status":"STATE"}
- **STATE** : ON|OFF

### /control/esxi/vm/[vm_id]/on
Turns on specified virtual machine.

### /control/esxi/vm/[vm_id]/off
Turns off specified virtual machine (gracefully shuts OS down, needs VmTools).

### /control/esxi/vm/[vm_id]/off!
Turns off specified virtual machine.

### /control/esxi/disks.json
Returns list of hard disks plugged to hypervisor with a few details (esxcli via ssh). 

_This operation result is cached for one hour (3600 seconds)._

> **disks.json** : {"disks":[DISK1, ... , DISKn]}
- **DISK** : {"id":ID,"tech_id":"TECH_ID","model":"MODEL","revision":"REVISION","size_gigabytes":SIZE,"device":"DEVICE","serial_no":"SERIAL"","port":"PORT"}

## Monitoring

### /control/esxi/disk/[disk_id]/smart.json
Returns SMART details of specified hard disk (uses esxcli via ssh).

_This operation result is cached for 30 seconds._

> **smart.json** : {"smart":{"i_status":"STATE","items":[ITEM1 , ... , ITEMn]}}
- **STATE** : OK|WARN|KO|UNAVAIL
- **ITEM** : {"id":ID,"worst":"WORST","value":"VALUE","threshold":"THR","label":"LBL","status":"STATE"}
  - **STATE** : OK|WARN|KO|UNAVAIL

### /control/esxi/disks/[disk_ids]/smart.json
Returns SMART details of specified hard disks (uses esxcli via ssh).

_This operation result is cached for 30 seconds._

**disk_ids** : list of disk ids, separated by commas (e.g 1,2,3)

> **smart.json** : {"disks_smart":[DISK1, ... , DISKn]}
- **DISK** : {"disk_id":DISK_ID,"smart":SMART}
 - **SMART** : {"i_status":"STATE","items":[ITEM1 , ... , ITEMn]}
   - See below (single disk case)