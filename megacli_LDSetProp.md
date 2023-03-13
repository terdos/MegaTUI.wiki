## RAID 卡策略更改

The following operation can specify a specific virtual disk group through the `-l number`

### 修改 WriteBack
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp WB -Lall -aAll
```
### 修改 WriteThrough
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp WT -Lall -aAll
```
### 修改 No Write Cache if Bad BBU
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp NoCachedBadBBU -Lall -aAll
```
### 修改 Write Cache OK if Bad BBU
```
#/opt/MegaRAID/MegaCli/MegaCli64 -LDSetProp CachedBadBBU -Lall -aAll
```
