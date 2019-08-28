1. Take ESP32 flash download tool from this location: https://www.espressif.com/en/support/download/other-tools <br>
You might also need to install a [driver for the CP210X USB to UART bridge from Silicon Labs](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) prior to first use of the ESP32 tool ;
2. Download appropriate version of the iLogger firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32/iLogger) and unzip the archive ; 

3. Select COM port, enter partition files and addresses, select options ;<br>

   Here is an example:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-flashing.jpg)

4. **ATTENTION**:&nbsp;&nbsp; Eject micro SD card from the **Watch** memory card slot if any!<br> 

Use **ERASE** UI "button" to apply full flash memory erase prior to first flashing with iLogger firmware.<br>
Then press **START** button and wait for completion.

5. Power your **Watch** hardware up. This boot-time logo should come up:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-boot.jpg)

<br>

6. Upon completion of the boot sequence, "NO CARD" message will likely appear:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-nocard.jpg)

<br>

and the device will turn itself off.

7. Plug properly formatted memory card into the slot and press power button again.<br>
When "NO FIX" message will appear - this means that device is unable to catch a GNSS fix.

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-nofix.jpg)

<br>

8. Move your **Watch** into an area of good GPS/GLONASS reception and wait.<br>
It will start recording automatically as soon as it gets very first fix.<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-rec.jpg)

<br>

9. To stop recording and turn the device off - press and release power button (when display's backlight is 'On').<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-off.jpg)

<br>

