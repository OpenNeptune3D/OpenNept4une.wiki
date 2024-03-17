
### Table of Contents
- [Level Tuning Macros](#level-tuning-macros)
- [PID Tuning Macros](#pid-tuning-macros)
- [Flow Rate Adjustment](#flow-rate-adjustment)
- [Pressure Advance](#pressure-advance)
- [Input Shaping](#input-shaping)
- [Adaptive Meshing](#adaptive-bed-meshing-print-start)
- [Saving Changes & Rebooting](#saving-changes--rebooting)

---

## Prerequisites:

- **Ensure the Bed Screw springs (or silicone spacers) are not overly compressed**
  
  Over-tightening the bed screws can cause the corners of the bed to warp/bend, causing a centre-high spot in your bed-mesh. It's essential to understand that these screws should not be excessively tightened.  

- **If the springs or spacers are significantly compressed**

  Gently loosen the screws to reduce the compression, however, be cautious not to loosen them too much to avoid making the bed unstable. Using silicone spacers allows for a slightly looser bed-screw than with springs. Once you've adjusted the screws, proceed with the rest of this calibration guide.

## Level Tuning Macros:

Below are pre-configured macros in Fluidd for bed tuning and levelling.  
(It's recommended to perform the Probe Z Offset while the printer is cold)  

- **Bed Level Screws Tune:** `BED_LEVEL_SCREWS_TUNE`  
  Adjust bed levelling screws using the bed probe as detailed in the [Klipper Documentation](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe).  
  Rerun this macro after each round of adjustments.  

- **Calibrate Probe Z Offset:** `CALIBRATE_PROBE_Z_OFFSET`  
  Perform this test cold, using the paper thickness test.  
  Once you determine a value, click "Accept" and run a `SAVE_CONFIG` command.  

- **Auto Full Bed Level:** `AUTO_FULL_BED_LEVEL`  
  Although not required due to the use of dynamic meshes before printing, this macro is useful for assessing the overall bed level.  
  Remember to "Save Config & Restart" afterwards.  

---

## PID Tuning Macros:

PID tuning is essential for maintaining stable temperatures for your extruder and bed, ensuring optimal print quality and consistency.  
Use the following macros to conduct PID tuning for different components of your printer (only need to run each once):  

- `PID_TUNE_EXTRUDER`: This macro fine-tunes the extruder's temperature control, crucial for consistent filament melting and flow.

- `PID_TUNE_BED`: Targets the print bed (inner bed on N4Pro), optimizing temperature stability and uniformity across commonly used print areas.

- `PID_TUNE_OUTER_BED`: Exclusive to N4Pro models, this macro extends PID tuning to the bed's outer regions, enhancing temperature management for larger prints that occupy the full bed.  

Save your changes within the Fluidd interface to ensure they are not lost.  

---

## Flow Rate Adjustment:

Optimizing the flow rate is crucial for achieving accurate filament extrusion volumes, directly impacting print strength and dimensional accuracy.  
Follow the [OrcaSlicer Fine Tuning guidelines](https://github.com/SoftFever/OrcaSlicer/wiki/Calibration#Flow-rate) to adjust the flow rate.

- Explore the other tuning methods within this link although `pressure advance tuning` is best done via the method below.  
- Consider temporarily disabling firmware retraction when performing retraction tuning, as it can influence the outcomes of your tuning efforts.

---

## Pressure Advance:

Pressure advance is a feature that compensates for filament compression and decompression dynamics, improving print corners and overall quality.  

- Refer to the [Klipper documentation on Pressure Advance](https://www.klipper3d.org/Pressure_Advance.html) for a comprehensive tuning guide.    
---

## Input Shaping:

Input shaping is a technique used to mitigate printer vibrations and resonance, resulting in smoother surfaces and faster print speeds.

- The system is pre-configured for `SPI ADXL345` & `Mellow Fly-ADXL345` accelerometers.  
- If you have a `Neptune 4 Plus or Max` you can simply run the following to calibrate the input shaper;
  ```
  SHAPER_CALIBRATE
  ```
- If you have a USB Mellow Fly-ADXL345, please check [**Here**](https://github.com/OpenNeptune3D/OpenNept4une/wiki/Mellow-Fly%E2%80%90ADXL345-USB-Accelerometer).
- For a detailed walkthrough, consult the [Klipper Docs on Input Shaper Auto Calibration](https://www.klipper3d.org/Measuring_Resonances.html#input-shaper-auto-calibration) / [Klipper Docs on Measuring Resonance](https://www.klipper3d.org/Measuring_Resonances.html#measuring-the-resonances_1)  

---

## Adaptive Bed Meshing (Print Start):

By default, Klipper adaptive bed meshing is enabled at the start of each print. To change this behaviour you can edit the following;
- In OrcaSlicer, click the `edit` icon located between the `Printer` select dropdown and the `WiFi` symbol (top left corner of the interface).
- Ensure the `Advanced` toggle is enabled (top right of new dialogue box)
- Click the `Machine G-Code` tab
- You can now edit the entry `BED_MESH=` within the `Machine Start G-code` section
- The options are `adaptive`, `full` & `default` (`full` performs a complete mesh for each print, and `default` simply loads the saved bed mesh from your printer.cfg)

Remark: Do not enable KAMP adaptive mesh.

---

## Saving Changes & Rebooting

After adjusting configurations or completing calibration procedures:

1. Save your changes within the Fluidd interface to ensure they are not lost.
2. To safely reboot your printer, use the Fluidd interface:  
   Navigate to the top-right menu, select `Host`, then `Reboot`.  
   This ensures that changes stored in RAM are correctly written to the eMMC, preventing data loss. 