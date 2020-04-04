1. Download firmware binaries into your **Dongle Edition**. Follow [these instructions](https://github.com/lyusupov/SoftRF/wiki/AcSiP-S7xG-flashing-instructions). <sup>1</sup>

    <sup>1</sup> - this operation is typically not required when the **T-Motion** board comes with factory pre-installed SoftRF firmware.<br>

<!-- **NOTICE**: [There were reports](https://gitter.im/lyusupov/SoftRF?at=5e38a8f3594a0517c265cfa8) that **T-Motion** boards been shipped out in January or February of year 2020 may have wrong factory pre-installed SoftRF firmware revision. If you are affected - please, consider to update [the firmware](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/STM32/S76G/SoftRF-firmware-v1.0-rc7-S76G.dfu) by yourself. -->

2. Install [**LK8000 Beta** app](https://play.google.com/store/apps/details?id=org.lk8000.test) <!--(_ver. 7.1g or greater_)--> onto your Android tablet from **Google Play**

3. Execute the application, then select "_FLY_" mode

4. Plug the **Dongle** into the tablet's USB slot. Confirm connection of the app to the USB device in pop-up window, if necessary.

5. Touch "**M**enu" screen area:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-36.jpg)

6. Select _Config_ -> _Config 2/3_ -> _LK8000 Setup_ -> _Device Setup_ ,<br>
   then choose connection settings as follows:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-32.jpg)

<br>

7. Touch _Terminal_ button. You should see a flow of NMEA messages, similar to shown on this picture:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-33.jpg)

8. Return back to LK8000 main screen.<br>

9. Move your tablet (with the **Dongle**) into an area of good GPS/GLONASS reception and wait until it will pick satellites up. The app will show your current location on the map:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-34.jpg)

<br>

10. Tap few times right to reach **Radar View**. When any other traffic <sup>(**OGN Tracker** or another **SoftRF** unit)</sup> is around - you should see it on this screen:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-35.jpg)

<br>
<br>