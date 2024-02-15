If you have purchased an external Mellow Fly-ADXL345 USB-C Accelerometer this guide is for you.

**Make sure you connect the `Mellow Fly-ADXL345` to the Front `USB A` port of the printer via a `USB-A to USB-C Cable`**

At the top of your `printer.cfg` you will need to uncomment **(remove # before)** this line `[include adxl.cfg]` .  
Toward the end of the `printer.cfg` comment out **(add # before)** each line within the entire `SPI Accelerometer Configuration` section.  

Next, find your unique MellowFly `<serial:>` device string with the following command;
```
ls /dev/serial/by-id/ | grep 'Klipper'
```

In fluidd paste the new `serial:` value in the `adxl.cfg` file (same folder as your printer.cfg). Click 'Save and Restart'.  

In the fluidd console, run the following command to test the device.
```
ACCELEROMETER_QUERY
``` 

---

**NOTE** If you get an `MCU Protocol error` for `running an older version of the firmware on the MCU`,    
Then the Mellow Fly needs updating to the latest Klipper Version (See link below).  
[**Mellow Fly Instructions**](https://mellow.klipper.cn/?spm=a2g0o.detail.1000023.1.35244c56Ho6O5M#/advanced/usb_adxl?id=_3-%e5%9b%ba%e4%bb%b6%e7%83%a7%e5%bd%95)

---

Now mount the sensor to your `X axis` and run the following in fluidd console.
```
SHAPER_CALIBRATE AXIS=X
```
Move the sensor to the `Y axis` (Bed) then run.
```
SHAPER_CALIBRATE AXIS=Y
```

[**Klipper Docs on Resonance**](https://www.klipper3d.org/Measuring_Resonances.html#input-shaper-auto-calibration)

**NOTE** After performing the input shaping you should comment out **(add # before)** `[include adxl.cfg]` at the top of your `printer.cfg`.   Then un-comment **(remove # before)** the whole `SPI Accelerometer Configuration` section.  

