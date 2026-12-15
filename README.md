# MultiDrive
MultiDrive is a **free Windows tool** from Atola Technology to **check a drive's health**, then **clone, erase, or back it up**. Free for personal and commercial use. No ads, no upgrade popups.

It is built with the same high engineering quality as Atola's forensic imagers, so it can safely process multiple drives in parallel. 

## Download

Get the latest version from [Releases](https://github.com/atola-technology/multidrive/releases) or visit [multidrive.io](https://multidrive.io/download)

Requirements: Windows 11/10 (64-bit) or Windows Server 2025/2022/2019.

## Installation Options

- Direct download: `.exe` installer
- Winget: `winget install Atola.MultiDrive`

MultiDrive supports silent deployment across multiple machines using command-line parameters
`MultiDriveSetup.exe /s /d=c:\MyFolder`

## Windows PE bootable image

Use MultiDrive within a bootable WinPE image to clone your active Windows boot drive. 

Download the boot image and follow the guide: [Win PE image](https://multidrive.io/winpe)

## What's new in 2.0

- **Drive Info:** health status, SMART table, and NVMe health log for SATA, NVMe, and USB drives, including drives in USB enclosures whose bridge passes SMART through. For SATA drives, it also shows HPA/DCO/AMA, PUIS, and Security Frozen status.
- **History snapshots:** MultiDrive saves the drive's state before and after each task. Compare two snapshots to see what changed.
- **Screenshot mode:** share a drive's SMART health summary as one PNG.
- **FARM log check on Seagate drives:** cross-checks the FARM log against SMART and ID data to flag potentially tampered drives.
- **New Erase methods:** the drive's own erase commands (ATA Secure Erase, Sanitize, Format NVM), multi-pass overwrite with a DoD 5220.22-M preset or custom passes, and an optional verification pass.
- **`mdcli info`:** drive details and health from the command line, as text or JSON.

Full changelog: [MultiDrive 2.0](https://multidrive.io/multidrive-2-0/)

## Features

- **Drive health:** SMART, NVMe health log, and health verdict, also over USB adapters
- **Cloning:** full-disk or partial
- **Backup and restore:** RAW, ZIP (optimized Deflate), and ZSTD (Zstandard), with split files and network shares
- **Erase:**
  - HDDs: overwrite with one or more patterns, DoD 5220.22-M preset, optional verification
  - SSDs: the drive's own commands, such as Secure Erase, Sanitize, and Format NVM
- Multiple drives processed in parallel
- Pause/resume a task at any time
- Handles bad sectors (read errors) and loose cable connections
- Hash calculation: MD5, SHA1, SHA256, SHA512
- CLI app for workflow automation and scripting


## CLI support

Examples:
```
mdcli list                                       # Shows connected drives
mdcli info d1                                    # Shows info about your boot drive health and capabilities
mdcli info d1 --json                             # The same, as JSON
mdcli backup d2 d:\image.zip                     # Backs up the 2nd shown drive
mdcli restore d:\image.zip d2                    # Restores the compressed drive image to the 2nd drive
mdcli erase d3 -p1 00 -p2 FF -p3 9A7B --verify   # HDD: three overwrite passes, then verify
mdcli erase d3 -e sanitize_crypto                # SSD: Sanitize, cryptographic erase
mdcli clone d1 d3                                # Clones the 1st (boot) drive to the 3rd drive
```
Instead of Short IDs (d1, d2, d3),  one can use classic Windows System IDs `(SCSI\DISK&VEN_NVME&PROD_SAMSUNG_SSD_970\4&5BC748F&0&020000)`

Which erase mode runs where (Windows, WinPE, or a USB adapter): see the [CLI reference](https://multidrive.io/cli#erase).

## CLI automation examples

➡️ See [`examples/`](./examples) - PowerShell and batch scripts for automating your backup, clone, restore, and erase disk processes.

Full CLI reference: https://multidrive.io/cli

## Support the Project

If MultiDrive helps you, please star the repo and share it with your teammates or friends.

<p align="center"> ⭐⭐⭐ <b>Your star helps more people discover a free alternative to heavy commercial tools.</b> ⭐⭐⭐ </p>
