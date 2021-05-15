* [Windows PC or laptop](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings#windows-pc-or-laptop)
* [Android tablet](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings#android-tablet)
* [Reset into default values](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings#reset)

## Windows PC or laptop

1. Plug your **LilyGO&#174; & SoftRF T-Motion** dongle into USB slot of a Windows PC/tablet.<br>
    The board should appear in the list of hardware as a **COM** port:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-13.jpg) 

<br>

2. Connect to the **COM** port while using **PuTTY** utility as follows:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-16.jpg) 

<br>

3. Skip boot-time diagnostic messages and wait for a flow of NMEA sentences to come up:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-18.jpg) 

<br>

4. Open up a browser and follow [this URL](http://soaringweather.no-ip.info/SoftRF/settings.html) to access _**SoftRF on-line settings tool**_.<br>
    **Tip**: If you'll save the HTML file to your local filesystem - you will be able to open and use it in your browser while offline.

5. Select your desired SoftRF unit settings.<br>
    The settings are explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Settings) in details.<br>
    _In the example below, default **OGNTP** radio protocol setting is changed onto **Legacy**_.<br> 

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-19.jpg) 

<br>

6. While using your pointing device (mouse, touchpad, etc), select an automatically generated "**NMEA control sentence**" line and do "**Copy**".<br>
    Make sure that you've copied the sentence in full, because invisible trailing "Carriage Return" and "Line Feed" symbols does matter.<br>

7. Switch onto your **PuTTY** window and do "**Paste**".<br>
    You should see that your settings has become applied and restart is initiated:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-20.jpg) 

<br>

8. Your device is ready to go. Plug it out and use for intended purpose.<br>

<br>
<br>

## Android tablet

1. Install [**Serial USB Terminal** app](https://play.google.com/store/apps/details?id=de.kai_morich.serial_usb_terminal) onto your Android tablet from Google Play

2. Open up a browser and follow [this URL](http://soaringweather.no-ip.info/SoftRF/settings.html) to access _**SoftRF on-line settings tool**_.<br>
    **Tip**: If you'll save the HTML file to your local filesystem - you will be able to open and use it in your browser while offline.

3. Select your desired SoftRF unit settings.<br>
    The settings are explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Settings) in details.<br>
    _In the example below, default **OGNTP** radio protocol setting is changed onto **Legacy**_.<br> 

4. Select an automatically generated "**NMEA control sentence**" line and do "**Copy**".<br>

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-37.jpg)

<br>

5. Launch **Serial USB Terminal** application

6. Plug the **Dongle** into the tablet's USB slot. Confirm connection of the app to the USB device in pop-up window, if necessary.

7. Touch _Connect_ icon. You should see a flow of NMEA messages, similar to shown on this picture:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-38.jpg)

<br>

8. Touch input window in the bottom of the screen, then do "**Paste**".<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-39.jpg) 

<br>

9. Touch _Send_ icon. You should see that your settings has become applied and restart is initiated:<br>

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-40.jpg)

<br>

10. Your device is ready to go. Plug it out and use for intended purpose.<br>

<br>

## Reset

Unlike to other SoftRF Editions, the **Dongle** stores settings into a dedicated 6 Kbytes EEPROM memory region. Because of this fact, [full firmware install/update procedure](https://github.com/lyusupov/SoftRF/wiki/AcSiP-S7xG-flashing-instructions) will not clear these settings.

In order to reset them into default values:
* download genuine AcSiP S76G factory firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/STM32/S76G/factory/DFU), then extract the ZIP archive
* use [these instructions](https://github.com/lyusupov/SoftRF/wiki/AcSiP-S7xG-flashing-instructions) as a reference, but
    * substitute that DFU file with **s76g_data.dfu** from the ZIP and
    * select 2nd 'Target Id' (DATA Memory)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-42.jpg)

<br>

To make sure that the **Dongle** settings has become cleared - connect it to a terminal emulation software like **PuTTY** utility or similar:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-43.JPG) 
