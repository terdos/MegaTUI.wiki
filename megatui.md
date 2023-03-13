## Megatai Tool: +1:
<!-Vim-Markdown-TOC GFM->
* [1 Explanation] (#1-Explanation)
    * [1.1 support system (tested)] (#11-support system tested)
    * [1.2 Support RAID card (tested)] (#12-Support-RAID-Card Test)
* [2 Use] (#2-Use)
    * [2.1 download] (#21- download)
    * [2.2 Use] (#22- Use)
        * [2.2.1 Query physical hard disk information] (#221-query physical hard disk information)
* [3 python library] (#3-python-library)

<!-Vim-Markdown-Toc->

## 1 Explanation

You need to install MegaCli on the machine

### 1.1 Support system (tested)

> * Center6/7
> * SUSE

### 1.2 Support RAID card (tested)
> * Nytro Megaraid 8100-4i
> * Avago Megaraid SAS 9361-8i
> * Perc H330 mini

## 2 Use
### 2.1 Download
`` `
#curl-o megatui.zip https://codeload.github.com/billwang139967/megaCli_tui/zip/master
#Unzip Megatui.zip
#cd megacli_tui-master
#bash start.sh
`` `
### 2.2 Use
`` `
#megatui
`` `

#### 2.2.1 Query physical hard disk information

`` `
 ─ ──────────────────────┤ Status_raid ├ ────────────────────────────────────────────────────────────oiBleak
 │ │ │
 │ Raidid VD ED Slotid Raw_size Firmware_State │
 │ 1 1 252 0 1.819tb online, spun up │
 │ 1 0 252 1 1.819tb online, spun up │
 │ 1 0 252 2 1.819tb online, spun up │
 │ 1 0 252 3 1.819tb online, spun up │
 │ 1 0 252 4 1.819tb online, spun up │
 │ 1 0 252 5 1.819tb online, spun up │
 │ 1- 252 6 1.819tb hotspare, spun double │
 │ 1- 252 7 1.819tb hotspare, spun doublen │
 │ ───────┌ │
 │ │ Determine │ │
 │ ───────└ │
 │ │ │
 │ │ │
 ─ ───────────────────────────────────────────────────────────┘
`` `
> * Raidid: RAID card ID, multiple RAID cards used to identify the server
> * VD: RAID logic disk group ID (displayed as "-")
> * ED: Hard Disk Backboard ID
> * Slotid: hard disk slot ID
> * Raw_size: disk size
> * Firmware_state: disk status
## 3 python library

