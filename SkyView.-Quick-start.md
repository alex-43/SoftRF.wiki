1. Take appropriate version of the **SkyView** firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32/SkyView) and unzip the archive ; 

2. Download firmware binaries into your **SkyView** hardware. Use the screenshot below as reference.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-9.JPG)

<br>

**ATTENTION**:&nbsp;&nbsp; Eject micro SD card from **EZ**'s memory card slot if any!<br> 

Use **ERASE** UI "button" to apply full flash memory erase prior to first flashing with SkyView's firmware.<br>
Then press **START** button and wait for completion.

<br>

3. Power your **SkyView** hardware up. This boot-time logo should come up:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-5-t5s.jpg)

<br>

4. Upon completion of the boot sequence, indication of missing incoming data will appear:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-8-no-data-t5s.jpg)

<br>

5. You should take a [**Prime Edition MkII**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) as a data source and set it up as follows:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-4.jpg)

<br>

6. Connect your Tablet/Cellphone to SkyView Wi-Fi Access Point.<br> 
**SSID**: SkyView-XXXXXX<br>
**Key**: 12345678<br>

7. Open up a browser then proceed to this URL: _http://192.168.1.1_ 


8. A page like this should come up:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-10.jpg)

<br>

9. Open up **Settings** menu. Select **WiFi UDP** connection option.<br>
Enter SSID and PSK of your [**Prime Edition MkII**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII).<br>
Press **Save and restart** button.

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-2-t5s.jpg)

<br>

10. Upon restart, your **SkyView**'s UI should indicate positive WiFi link and data conection status,<br>
as shown on this picture:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-3-t5s.jpg)

<br>

11. **SkyView**'s display will indicate that GNSS position fix is missing:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-6-no-fix-t5s.jpg)

<br>

12. Move your **Prime MkII** into an area of good GPS/GLONASS reception.<br>
**SkyView** will open up a **Radar View** screen. There will be likely no any traffic indicated:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-7-no-traffic-t5s.jpg)

<br>

13. Take another instance of **Prime MkII**, power it up, pick GNSS fix and move it few hundred meters away.<br>
This second unit will be indicated on the **Radar View** by a traffic mark.<br>
Aircrafts counter (**ACFTS**) navbox will become incremented from 0 to 1.<br>
If your **SkyView** hardware is powered from battery, **BAT** navbox should indicate proper battery voltage value.<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-1-t5s.jpg)

<br>

**ATTENTION**: 'Radar' screen may depict less traffic objects than reported by '_Aircrafts in sight_' value when the ['**Traffic filter**'](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings#traffic-filter) setting is active.

<br>

14. To switch between **SkyView**'s display modes, press the topmost (close to microSD slot) button once.<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-17.jpg)

<br>


15. To shut the **SkyView** unit down, press and hold the topmost button for at least 2 seconds.<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-11.jpg)

<br>

