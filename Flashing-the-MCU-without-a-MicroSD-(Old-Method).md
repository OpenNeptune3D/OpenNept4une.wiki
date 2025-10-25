## Tools & Prerequisites  
- Printer’s MKS/Elegoo mainboard accessible 
- Sharp metal tweezers (for bridging)  

## Step-by-Step

1. Locate the unpopulated **BOOT** switch pads next to the **RESET** button on the mainboard.  
    You will bridge these pads later.  

2. Power the printer *on* with the mainboard still accessible.

3. SSH into the printer:  
```bash
ssh mks@<printer_ip>
```

4. Update packages and install `stm32flash`:  
```bash
sudo apt update
sudo apt install stm32flash
```

5. Launch OpenNeptune:  
```bash
opennept4une
```

6. In the menu choose:  
   `4) Update MCU & Virtual MCU Firmware` → `1) STM32`

7. Wait for the compilation to finish.  
   When prompted, ignore any extra notes and type **y**.  
   Leave the printer powered on.

8. Exit OpenNeptune (type `q⏎`).

9. Stop Klipper:  
```bash
sudo service klipper stop
```

10. **Enter bootloader mode**  
    a) Bridge the **BOOT** pads with tweezers.  
    b) While bridged, press the **RESET** button.  
    c) Release **RESET**, then remove the bridge.

11. Flash the firmware:  
```bash
stm32flash -w ~/printer_data/config/Firmware/X_4.bin -v /dev/ttyS0
```
or

```bash
stm32flash -w ~/printer_data/config/Firmware/X_4.bin -v -S 0x08008000 -g 0x08000000 /dev/ttyS0
```
12. Firmware should now be updated.

## Troubleshooting  
If flashing fails, repeat Step 10 & 11 until it succeeds.