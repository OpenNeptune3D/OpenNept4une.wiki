<p align="left">
  <img src="https://raw.githubusercontent.com/OpenNeptune3D/OpenNept4une/main/pictures/OpenNept4une.png" width="300" alt="OpenNept4une Logo">
</p>

## Welcome to the OpenNept4une Wiki!

### Table of Contents
- [Getting Started with OpenNept4une](#getting-started-with-opennept4une)
- [Flashing OpenNept4une](#flashing-opennept4une)
- [Initial Configurations & Updates](#initial-configurations--updates)
- [Post-Installation Setup](#post-installation-setup)
- [Importing OrcaSlicer Profiles](#importing-orcaslicer-profiles)
- [Printer Calibration](#printer-calibration)
---

## Getting Started with OpenNept4une

### Prerequisites
- For **N4 or N4Pro** users, refer [Here](#) first.
- Acquire an **eMMC to USB Adapter**: [MKS USB3 Adapter - AliExpress](https://www.aliexpress.com/item/1005005614719377.html) or [microSD eMMC Adapter - AliExpress](https://www.aliexpress.com/item/1005005549477887.html).
- Connect the printer via **Ethernet** and note the IP address.
- Power off the printer and access the **Mainboard** via the underside panel, then safely remove the **eMMC module**.

---

## Flashing OpenNept4une

### Download and Preparation
- Download the latest [**OpenNept4une Image**](https://github.com/OpenNeptune3D/OpenNept4une/releases/) suitable for your printer model.
- Use [**balenaEtcher**](https://etcher.balena.io/) to flash the image onto the eMMC.

### Installation
- Reinsert the eMMC into the mainboard.
- If the printer has an externally accessible microSD slot, reattach the printer's access panel.
- Power on the printer and connect via SSH using: `ssh mks@YOUR-PRINTERS-IP`. Password: `makerbase`.

---

## Initial Configurations & Updates
- Execute the **Kiauh script** with:  
  `~/kiauh/kiauh.sh`
- Select menu `Option 2`, update all programs, then exit kiauh.
- Update and run the **OpenNept4une script**:  
  `cd ~/OpenNept4une/ && git fetch --all && git reset --hard origin/main && git clean -fd`  
  Followed by  
  `~/OpenNept4une/OpenNept4une.sh`  
  Select `Option (1)` to install the latest printer configurations and accept updates to other configurations as prompted  
 
### Update **Klipper MCUs**:  
- After a reboot run  
  `opennept4une`  
- Select `Option (4)` to update `ALL` MCUs. (Skip the Pico update when prompted)  
- Follow the instructions within the script to complete  

---

## Post-Installation Setup

### Configure WiFi & Install the display (Touchscreen) 
- To configure WiFi / to install the touch-screen service, re-run;  
  `opennept4une`  
- Select `Option (2)` in the OpenNept4une menu for WiFi and `Option (5)` for touchscreen install  

### Timezone Configuration
- Set the correct timezone through **Armbian configuration**:  
  `sudo armbian-config`  
  Then navigate to `Personal` > `Timezone`.

---

## Importing OrcaSlicer Profiles
- Detailed steps for importing OrcaSlicer profiles will be provided here.

---

## Printer Calibration
A comprehensive guide for printer calibration using Klipper and OrcaSlicer will be included here.

---
