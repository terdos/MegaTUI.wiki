## pdinfo

<!-Vim-Markdown-TOC GFM->
* [1 View all physical disk information] (#1-View all physical disk information)
    * [1.1 Make a hard disk information of the RAID group] (#11- I did the -RAID-group hard disk information)
    * [1.2 Hard disk information of independent hot disk] (#12-hard disk information of independent hot disk)
    * [1.3 Hard disk information of global thermal disk] (#13-hard disk information of global thermal disk)
* [2 Pay attention to the front-end display] (#2-Pay attention to the point when the front-end display)
    * [2.1 Different disk output items of different effects] (#21-Different disk output items of different functions)

<!-Vim-Markdown-Toc->
## 1 View all physical disk information
The following output is the information of a single hard disk

/OPT/Megaraid/MegaCli/MegaCli64 -PDList -AALL -NOLOG
### 1.1 Make a hard disk information in the RAID group
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -PDList -AALL -NOLOG
Enclosure device id: 252 <<<< Backboard ID
Slot Number: 5 <<<< Slog ID
Drive's post: diskgroup: 0, span: 0, arm: 4 <<< Corresponding logical disk ID
Enclosure Position: N/A
Device ID: 13
Wwn: 50000397cb7029d0
Sequence number: 2
Media Error Count: 0 <<<< greater than 0 indicates that the disk may be error, and it may be a bad channel on the disk
Other Error Count: 0 <<<< When it is greater than 0, it means that the disk may be loose and may need to be replied again
Predictive Failure Count: 0
Last Predictive Fairure Event seq Number: 0
PD Type: SATA

Raw size: 1.819 TB [0xe8e088b0 sectors]
Noncoerced size: 1.818 TB [0xe8d088b0 sectors]
Coerced size: 1.818 TB [0xe8d00000 sectors]
Sector size: 512
Logical sector size: 512
Physical sector size: 512
Firmware state: online, spun up <<<< Online
Commissioned spare: no
Emergecy spare: no
Device firmware level: FJ2D
Shield counter: 0
Successful Diagnostics Completion on: n/A
SAS Address (0): 0x4433221105000000
Connected port number: 5 (PATH0)
Inquiry Data: 57D1K63RFVMCTOSHiba Mg04aca200n FJ2D
FDE CAPABLE: Not Capable
FDE Enable: Disable
Secured: unsecured
Locked: Unlock
Needs ekm attention: NO
Foreign State: None
Device speed: 6.0GB/s
Link Speed: 6.0GB/S
Media Type: Hard Disk Device
Drive: Not Certify
Drive Temperature: 28C (82.40 F)
Pi Eligibility: NO
Drive is formatted for pi information: no
Pi: no pi
Drive's ncq setting: enabled
PORT-0:
Port status: active
Port's linkspeed: 6.0GB/s
Drive has flaged a s.m.a.r.r.t alert: no
`` `
### 1.2 Hard disk information of independent hot disk

* Generally, it is to enter the logical disk management interface. In the specified logical disk group, select `MANGE DED. HS` in the pop -up menu
`` `
Enclosure device id: 252 <<<< Backboard ID
Slot Number: 6 <<<< Glot ID
Enclosure Position: N/A
Device ID: 14
Wwn: 50000397cb7029d1
Sequence number: 2
Media error count: 0
Other Error Count: 0
Predictive Failure Count: 0
Last Predictive Fairure Event seq Number: 0
PD Type: SATA
HotSpare Information:
Type: Dedicated, with Enclosure Affinity, is Revertible
Array #: 0 <<<< Give logic disk 0 as a hot disk

Raw size: 1.819 TB [0xe8e088b0 sectors]
Noncoerced size: 1.818 TB [0xe8d088b0 sectors]
Coerced size: 1.818 TB [0xe8d00000 sectors]
Sector size: 512
Logical sector size: 512
Physical sector size: 512
Firmware state: hotspare, spun double
Device firmware level: FJ2D
Shield counter: 0
Successful Diagnostics Completion on: n/A
SAS Address (0): 0x4433221106000000
Connected port number: 6 (PATH0)
Inquiry data: 57d1k63SFVMCTOSHiba Mg04aca200n FJ2D
FDE CAPABLE: Not Capable
FDE Enable: Disable
Secured: unsecured
Locked: Unlock
Needs ekm attention: NO
Foreign State: None
Device speed: 6.0GB/s
Link Speed: 6.0GB/S
Media Type: Hard Disk Device
Drive: Not Certify
Drive Temperature: 30C (86.00 F)
Pi Eligibility: NO
Drive is formatted for pi information: no
Pi: no pi
Drive's ncq setting: enabled
PORT-0:
Port status: active
Port's linkspeed: 6.0GB/s
Drive has flaged a s.m.a.r.r.t alert: no
`` `
### 1.3 Hard disk information of global hot disk

* Generally, it is a hard disk that enters the physical disk interface to bring the `Ready` state` Make Global HS`
`` `
Enclosure device id: 252 <<<< Backboard ID
Slot Number: 7 <<<< Glip ID
Enclosure Position: N/A
Device ID: 15
Wwn: 50000397CBF01D7D
Sequence number: 2
Media Error Count: 0 <<<< greater than 0 indicates that the disk may be error, and it may be a bad channel on the disk
Other Error Count: 0 <<<< When it is greater than 0, it means that the disk may be loose and may need to be replied again
Predictive Failure Count: 0
Last Predictive Fairure Event seq Number: 0
PD Type: SATA
HotSpare Information:
Type: Global, is Revertible

Raw size: 1.819 TB [0xe8e088b0 sectors]
Noncoerced size: 1.818 TB [0xe8d088b0 sectors]
Coerced size: 1.818 TB [0xe8d00000 sectors]
Sector size: 512
Logical sector size: 512
Physical sector size: 512
Firmware state: hotspare, spun double
Device firmware level: FJ2D
Shield counter: 0
Successful Diagnostics Completion on: n/A
SAS Address (0): 0x4433221107000000
Connected port number: 7 (PATH0)
Inquiry Data: 57CHK4TDFVMCTOSHiba Mg04aca200n FJ2D
FDE CAPABLE: Not Capable
FDE Enable: Disable
Secured: unsecured
Locked: Unlock
Needs ekm attention: NO
Foreign State: None
Device speed: 6.0GB/s
Link Speed: 6.0GB/S
Media Type: Hard Disk Device
Drive: Not Certify
Drive Temperature: 31C (87.80 F)
Pi Eligibility: NO
Drive is formatted for pi information: no
Pi: no pi
Drive's ncq setting: enabled
PORT-0:
Port status: active
Port's linkspeed: 6.0GB/s
Drive has flaged a s.m.a.r.r.t alert: no
`` `
## 2 Pay attention to the front -end display

### 2.1 Different disk output items of different functions

* The disk of making the RAID group will output the output `Drive's Position: Diskground: 0, SPAN: 0, ARM: 4`, but the heat disk does not have this item without this item
* The heat preparation will output the relevant information of hotspare, but the disk of the RAID group will not
