## ldinfo

Check the Virtual Disk information of all raid cards
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -LDINFO -LALL -AALL -NOLOG
`` `
* -Lall means viewing all Virtual Disk, -L0 represents Virtual Disk with 0 bidding 0
* -AALL represents all raids, -a0 represents the first raid card, -a1 represents the second,
`` `
[root@ xxxx]#/OPT/Megaraid/MegaCli/MegaCli64 -LDINFO -LALL -AALL -NOLOG

Adapter 0 - Virtual Drive Information:
Virtual Drive: 0 (target ID: 0)
Name:
Raid level: Primary-6, Secondary-0, Raid Level Qualifier-3
Size: 10.908 TB
Sector size: 512
Parity size: 3.635 TB
State: Optimal <<<< This is a normal state
Strip size: 64 kb
Number of drives: 8 <<<< RAID group contains 8 disks
Span depth: 1 <<<< If the depth is 1, RAID 6
Default Cache Policy: Writethrough, Readaheadnone, Direct, No Write Cache If Bad BBU
Current Cache Policy: Writethrough, ReadaHeadnone, Direct, No Writ Cache If Bad BBU
Default access policy: Read/write
Current Access Policy: Read/Write
Disk cache policy: disabled
Encryption Type: None
IS VD Cached: NO
`` `
### raid model corresponding table information as follows:
`` `
Raid level: Primary-1, Secondary-0, Raid Level Qualifier-0 " #Represents raid 1
Raid level: Primary-0, Secondary-0, Raid Level Qualifier-0 " #Represents raid 0
Raid level: Primary-5, Secondary-0, raid level qualifier-3 " #represents Raid 5
Raid level: Primary-6, Secondary-0, Raid Level Qualifier-3 " #Represents RAID 6
Raid level: Primary-1, Secondary-3, Raid Level Qualifier-0 " #represents Raid10
`` `

### Raid card cache strategy

`` `
Default Cache Policy: Writethrough, Readaheadnone, Direct, No Write Cache If Bad BBU
Current Cache Policy: Writethrough, ReadaHeadnone, Direct, No Writ Cache If Bad BBU
`` `
first part:

* WriteBack: Write the cache strategy
* Writethrough: Write directly to the disk without using the RAID card cache.

the second part:

* ReadaHeadnone: Do not turn on pre -reading
* Readahead: Open the pre -reading. When reading operations, the data of the later sequence is carried into the RAID card cache in advance, which can provide good performance in the sequential reading environment, but in the random reading environment, it will reduce the performance of reading (Suitable for the file system, not suitable for the database system)
* Readadaptive: Adaptive pre -reading, pre -reading in cache and I/O free, default strategy.

the third part:

* Direct: The read operation does not cache to the RAID card cache.【default allocation】
* Cached: Reading operation cache to the RAID card cache.

Part 4: If there is a problem with the BBU (battery), whether the Write Cache is enabled

* No write cache if bad BBU: If there is a problem with the BBU, it does not use Writ Cache, and automatically switch from WriteBack to WritThrough, and configure it by default.
* Write Cache OK If Bad BBU: If there is a problem with the BBU, Write Cache is still enabled. This configuration is very unsafe, unless there is a UPS or dual power supply.
