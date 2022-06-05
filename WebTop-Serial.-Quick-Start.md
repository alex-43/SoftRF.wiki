1. Connect your "Serial WiFi" to USB-Serial converter as shown on this picture:

**Rx &nbsp;&nbsp;&nbsp;<---> Tx**<br>
**Tx &nbsp;&nbsp;&nbsp;&nbsp;<---> Rx**<br>
**Vcc &nbsp;&nbsp;<---> +5V**<br>
**GND <---> GND**<br>
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/WebTop-7.jpg)

2. Download most recent **WebTop Serial** firmware binary from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/NodeMCU/WebTop) ;

3. Turn "SWITCH" on your "Serial WiFi" adapter into "PROGRAM" position ;

4. Flash the firmware binary into your **WebTop** adapter. Follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nodemcu) ;

5. Turn "SWITCH" on your "Serial WiFi" adapter into "UART" position ;

6. Connect your "Serial WiFi" adapter to a **Dongle Edition** as shown on this picture:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/WebTop-6.jpg)

7. Use [**Dongle** settings](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings) instructions to switch **NMEA Output** option from **USB** onto **Serial** ;

8. Supply power to the **Dongle** over USB connector ;

9. Move your **Dongle** into an area of good GPS/GLONASS reception, turn on and leave nearby ;

10. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

11. Open up a browser then proceed to this URL: _http://192.168.1.1_ 

12. A page like this should come up:<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/WebTop-1.jpg)

<br>

13. Open up **Settings** menu. Select **NMEA** **UDP** option. Press **Save and restart** button.

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/WebTop-2.jpg)

<br>
<br>

14. Disconnect from SoftRF AP and connect to internet.<br>
Install [XCSoar app](https://play.google.com/store/apps/details?id=org.xcsoar) from Google Play.<br>
Re-connect to SoftRF AP.<br>


15. Open the **XCSoar** app in **Fly** mode. Double tap the screen then select **Config**:

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p3.jpg)

<br>
<br>

16. Select **Devices**:

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p4.jpg)

<br>
<br>

17. Push **Edit** button then configure the device as follows:

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p9.jpg)

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p5.jpg)

<br>
<br>

18. Push **Monitor** button and see if your tablet/phone is receiving NMEA data from your **Prime Edition Mark II**:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p6.jpg)

<br>
<br>


19. Return all the way back to **XCSoar** main screen:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p7.jpg)

<br>
<br>


20. Swipe three times to the left to reach **Radar View**. When any other traffic <sup>(**OGN Tracker** or another **Prime MkII**)</sup> is around - you should see it on this screen:


<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p8.jpg)

<br>
<br>
