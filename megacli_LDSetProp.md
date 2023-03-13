## raid card strategy change

The follow Operation Can Specify A Specific Virtual Disk Group Through the` -l Number`

### Modify writeback
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -SLDSETPROP WB -LLL -AALL
`` `
### Modify writethrough
`` `
#/Opt/Megaraid/MegaCli/MegaCli64 -SLDSETPROP WT -LLL -AALL
`` `
### Modify No Writ Cache if Bad BBU
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -LDSETPROP NOCACHEDBADBBU -LALL -AALL
`` `
### Modify Writ Cache OK If Bad BBU
`` `
#/OPT/Megaraid/MegaCli/MegaCli64 -LDSETPROP CACHEDBADBBU -LLL -AALLL
`` `
