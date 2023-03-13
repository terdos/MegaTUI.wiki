## View BBU status

View RAID card battery situation
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -ADPBBUCMD -Getbustatus -AALL
`` `
If the following error is returned, it may be a problem with the RAID card BUU battery or there is no battery protection function:
`` `
Adapter 0: get bbu status failed.

Fw error description:

  The required hardware component is not present.

Exit code: 0x22
`` `
