## RAID0

<!-Vim-Markdown-TOC GFM->
* [1 Preparation before creation] (#1-Preparation before creation)
* [2 Create raid0] (#2- Create -raid0)
    * [2.1 Treatment of external configuration] (#21- Treatment of external configuration)
    * [2.1 Create RAID0] (#21- Create -raid0)
* [3 Delete RAID0] (#3-Delete -raid0)
    * [3.1 Delete array:] (#31-delete array)

<!-Vim-Markdown-Toc->

## 1 Preparation before creation

The most important thing is these three coefficients with MegaCli:
`` `
Adapter #0
Enclosure device id: 32
Slot number: 0
`` `
Represents -Physdrv [E0: S0, E1: S1, ...] -an #The enclosure number of the physical disk: Slot Number -A is the array card number

These parameters can be obtained through the following command.

View array card information
`` `
$/Opt/Megaraid/MegaCli/MegaCli64 -ADPALLINFO -AALL
`` `
View all physical hard disks status
`` `
$/Opt/Megaraid/MegaCli/MegaCli64 -PDList -A0
`` `
View logic disk details
`` `
$/OPT/Megaraid/MegaCli/MegaCli64 -dpdinfo -AALL
`` `
Check the detailed information of a single disk
`` `
#/Opt/Megaraid/MegaCli/MegaCli64 -PDInfo -PHYSDRV [32: 3] -Aalll
Adapter 0: device at enClosure -32, slot -3 is not found.
`` `

Like my newly added hard disk is [32: 2]

## 2 Create raid0


### 2.1 Treatment of external configuration

If the newly inserted disk has done RAID before, it needs to be processed to the external configuration

Here, my hard disk is marked as "Foreign" external configuration. To clear it, otherwise you will report the following error:
`` `
The Specified Physical Disk Dest Have the ApproPributes to Complete
The requested commit.
Exit code: 0x26
`` `

Scan the number of foreign configuration:
`` `
#/Opt/Megaraid/MegaCli/MegaCli64 -cFGFOREIGN -SCAN -A0
There are 1 foreign configuration (s) on controller 0.
Exit code: 0x00
`` `

Clear foreign configuration:
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -cFgForeign -CLEAR -A0
Foreign configuration 0 is clear on controller 0.
Exit code: 0x00
`` `
Scan the number of foreign configuration again:
`` `
#/Opt/Megaraid/MegaCli/MegaCli64 -cFGFOREIGN -SCAN -A0
There is no fireign configuration on controller 0.
Exit code: 0x00
`` `

### 2.1 Create raid0
#### There are BBU (when spare battery)
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -CFGLDDD -R0 [8:15] WB Ra Direct Nocachedbadbbu -Strpsz256 -A0 -NOLOG
`` `
#### Without BBU (when spare battery)
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -CFGLDDD -R0 [8:15] WT RA Direct NoCachedbadbbu -Strpsz256 -A0 -NOLOG
`` `
Parameter [WT | WB] [NORA | Ra | ADRA] [Direct | Cached] [Cachedbadbbu | NoCachedbadbbu]

Part 1 [WT | WB]:

* WriteBack: Write the cache strategy
* Writethrough: Write directly to the disk without using the RAID card cache.

Part 2 [Nora | Ra | ADRA]:

* ReadaHeadnone: Do not turn on pre -reading
* Readahead: Open the pre -reading. When reading operations, the data of the later sequence is carried into the RAID card cache in advance, which can provide good performance in the sequential reading environment, but in the random reading environment, it will reduce the performance of reading (Suitable for the file system, not suitable for the database system)
* Readadaptive: Adaptive pre -reading, pre -reading in cache and I/O free, default strategy.

Part 3 [Direct | Cacated]:

* Direct: The read operation does not cache to the RAID card cache.【default allocation】
* Cached: Reading operation cache to the RAID card cache.

Part 4: If there is a problem with the BBU (battery), whether the Writ Cache [Cachedbadbbu | NoCacheDBADBBU]

* No write cache if bad BBU: If there is a problem with the BBU, it does not use Writ Cache, and automatically switch from WriteBack to WritThrough, and configure it by default.
* Write Cache OK If Bad BBU: If there is a problem with the BBU, Write Cache is still enabled. This configuration is very unsafe, unless there is a UPS or dual power supply.

## 3 Delete RAID0

### 3.1 Delete array:
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -CFGLDEL -L0 -A0
`` `
Delete the RAID group of the specified RAID group (Target ID: 0), which can be obtained through the "View Logic Disciplinary Information" above.

View the reconstruction of the hard disk:
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -PDRBLD -PROGDSPLY -PHYSDRV [12: 7] -Aallll
Device (Encl-12 Slot-7) is not in Rebuild Process
`` `
