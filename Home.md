<p align="left">
  <img src="https://raw.githubusercontent.com/OpenNeptune3D/OpenNept4une/main/pictures/OpenNept4une.png" width="300" alt="OpenNept4une Logo">
</p>

## Welcome to the OpenNept4une Wiki!

### Table of Contents
- [Getting Started with OpenNept4une](#getting-started-with-opennept4une)
- [Flashing OpenNept4une](#flashing-opennept4une)
- [Post-Installation Setup](#post-installation-setup)
- [Advanced Configuration](#advanced-configuration)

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

### Script Execution
- Execute the **Kiauh script** with:  
  `~/kiauh/kiauh.sh`  
- Update and run the **OpenNept4une script**:  
  `cd ~/OpenNept4une/ && git fetch --all && git reset --hard origin/main && git clean -fd`  
  Followed by:  
  `~/OpenNept4une/OpenNept4une.sh`  

---

## Post-Installation Setup

### Firmware Update
- Update the firmware via the OpenNept4une menu, selecting the appropriate options for the **MCU and RPi firmware**.

### Optional Configurations
- Install the touch-screen service and configure WiFi settings as needed within the OpenNept4une menu.

### Timezone Configuration
- Set the correct timezone through **Armbian configuration**:  
  `sudo armbian-config`  
  Then navigate to `Personal` > `Timezone`.

---

## Advanced Configuration

### Importing OrcaSlicer Profiles
- Detailed steps for importing OrcaSlicer profiles will be provided here.

### Printer Calibration
- Comprehensive guide for printer calibration using Klipper and OrcaSlicer will be included here.

---
