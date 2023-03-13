## Megalib
<!-Vim-Markdown-TOC GFM->
* [1 Use] (#1-Use)
    * [1.1 Use MegaCli class] (#11- Use MegaCli class)
    * [1.2 Get adapter information] (#12- Get-ADapter-Information)
    * [1.3 Get Logic Group Information] (#13- Get the logic group information)
    * [1.4 Get physical disk information] (#14- Get physical disk information)
    * [1.5 Get Disk Rebuild Information] (#15- Get Disk-Rebuild-Information)
* [2 Common output items description] (#2-description of commonly used output items)
    * [2.1 physical disk output item] (#21-physical disk output item)
    * [2.2 Logic disk output item] (#22-logic disk output item)

<!-Vim-Markdown-Toc->

## 1 Use

### 1.1 Use MegaCli class
`` `
>>> From Megalib Import MegaCli, MegaClierror
>>> CLI = MegaCli ()

`` `
### 1.2 Get adapter information
`` `
>>> cli.adapters ()
Equivalent to
/OPT/Megaraid/MegaCli/MegaCli64 -ADPALLINFO -AALL
`` `
### 1.3 Get the logic group information
`` `
>>> cli.logicaldrives ()
Equivalent to
/OPT/Megaraid/MegaCli/MegaCli64 -LDINFO -LALL -AALL
`` `
### 1.4 Get physical disk information
`` `
>>> cli.physicaldrives ()
Equivalent to
/OPT/Megaraid/MegaCli/MegaCli64 -PDList -AALL
`` `
### 1.5 Get Disk Rebuild information
`` `
>>> cli.get_rebuild_process ("252: 6", 1)
U'Device (Encl-252 Slot-6) is not in rebuild process'
Equivalent to
MegaCli -PDRBLD -SHOWPROG -PHYSDRV [252: 6] -a1
`` `
## 2 Common output items description

### 2.1 physical disk output item

> * ENCLOSURE_ID: Backboard ID
> * slot_number: slot ID
> * raw_size: size
> * firmware_state: health state
> * Drive_position: The logical volume of the disk belongs, there is no hot preparation disk

### 2.2 Logic disk output item

> * ID: logic disk ID
> * NUMBER_OF_DRIVES: Number of disks in logical disks
> * size: size
> * State: Status
> * raid_level: raid level
