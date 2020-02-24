### Display adapter

&nbsp;&nbsp;&nbsp;&nbsp; **e-Paper TTGO T5S** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - "[SkyView EZ](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ)" ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **e-Paper Waveshare ESP32** &nbsp; - [this board](https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board) ;<br>
<!-- &nbsp;&nbsp;&nbsp;&nbsp; **OLED**  <sup>1</sup>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - ESP32 DevKit with SPI 2.42" OLED display .<br>

<sup>1</sup> - support for this adapter is not fully implemented yet. -->

### Connection type

&nbsp;&nbsp;&nbsp;&nbsp; **Serial** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - wired connection (3.3V logic levels) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **WiFi UDP** <sup>2</sup> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - WiFi wireless connection ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bluetooth SPP** <sup>3</sup> &nbsp; - 'Classic' Bluetooth wireless connection ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bluetooth LE** <sup>3</sup> &nbsp;&nbsp;&nbsp;&nbsp; - Bluetooth LE connection (HM-10 compatible).  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)<br>

<sup>2</sup> - port 10110 for NMEA, port 4000 for GDL90 ;<br>
<sup>3</sup> - In order to use **Bluetooth SPP** or **LE** method(s) you need to build firmware from most recent source code, then update your SkyView EZ unit.

### Protocol

&nbsp;&nbsp;&nbsp;&nbsp; **NMEA** &nbsp;&nbsp; - NMEA-0183 with (some) FLARM extensions ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **GDL90** &nbsp; - [Garmin GDL90](https://www.faa.gov/nextgen/programs/adsb/Archival/media/GDL90_Public_ICD_RevA.PDF) .<br>

### Baud rate

Baud rate of **Serial** connection.

&nbsp;&nbsp;&nbsp;&nbsp; **4800** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **9600** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **19200** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **38400** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **57600** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **115200** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **2000000**<br>

### Source Id

For a Wi-Fi connection &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - SSID of Wi-Fi UDP NMEA or GDL90 data server (Access Point) ;<br>
For a Bluetooth connection - advertised 'Name' of a Bluetooth device you want to connect to.<br> 

Typically, the "server" is one of **SoftRF** Editions. But other sources, such as **SkyEcho**, **PilotAware**, **Stratux** or similar equipment, should also suffice.


### Key

For a Wi-Fi connection &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Wi-Fi AP PSK key ;<br>
For a Bluetooth connection - 'Pin' of the Bluetooth device mentioned above. <sup>4</sup><br> 

<sup>4</sup> - 'SimpleSecure' (key-less) Bluetooth pairing method is the only one that is supported at this time. 

### Units

&nbsp;&nbsp;&nbsp;&nbsp; **metric** &nbsp;&nbsp; - display and say information in metric system of measurement ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **imperial** - display and say information in imperial system of measurement ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **mixed** &nbsp;&nbsp;&nbsp; - almost the same as **metric**, but all the altitudes are in feet .<br>

### View mode

An option to choose from two different display views.<br>
Depending on your **SkyView** hardware, you can change the view in runtime by pressing **MODE** button.<br>
If your hardware does not have the control button - this view is fixed throughout entire session.

&nbsp;&nbsp;&nbsp;&nbsp; **radar** &nbsp; - radar-alike view. "Scale" navbox gives a value of full span ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **text** &nbsp;&nbsp;&nbsp; - plain text representation of traffic information .<br>

### Radar orientation

&nbsp;&nbsp;&nbsp;&nbsp; **CoG Up** &nbsp;&nbsp; - your aircraft's course over the ground is up ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **North Up** - GNSS North is up .<br>

### Zoom level

Initial value of **radar view**'s zoom level (scale factor).<br>
Depending on your **SkyView** hardware, you can change the zoom level in runtime by using **UP** and **DOWN** buttons.<br>
If your hardware does not have control buttons - this zoom level is fixed throughout entire session.<br> 

&nbsp;&nbsp;&nbsp;&nbsp; **low** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **medium** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **high** <br>

### Aircrafts data

Your preferable database for decoding unique aircraft's ID code.<br>
This option makes sense only when you've inserted **proper** memory card in **SkyView**'s micro SD slot.<br> 

&nbsp;&nbsp;&nbsp;&nbsp; **auto** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - selection is to be made based upon aircraft's NMEA "ID type" value (when available) .<br>
&nbsp;&nbsp;&nbsp;&nbsp; **FlarmNet** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **GliderNet** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **ICAO** <sup>5</sup><br>

<sup>5</sup> - [OpenSky](https://opensky-network.org/aircraft-database) aircraft database

### ID preference

When an aircraft's record will be found, "**Text view**" will show text identification of this aircraft.<br>
You can choose what particular field of the record will be displayed there.<br>
If no any records found - hexadecimal ID value will be shown. 

&nbsp;&nbsp;&nbsp;&nbsp; **registration** &nbsp;&nbsp;&nbsp;&nbsp; - registration number of this aircraft ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **tail/CN** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - tail / competition number (when available) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **make & model** - make and model of the aircraft (when available) .<br>

### Voice

Voice of audio traffic alerts.<br>
This option makes sense only when you've inserted **proper** memory card in **SkyView**'s micro SD slot.<br> 

&nbsp;&nbsp;&nbsp;&nbsp; **off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - no voice traffic alerts ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **voice 1** - Male voice ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **voice 2** - Female voice ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **voice 3** - Female voice (_allegro_) .<br>

### e-Paper 'ghosts' removal

Periodic full e-Paper screen refresh. Typically takes 1-2 seconds.<br>
It helps to remove residual traces of previous information, so-called 'ghosts'.<br>
'Ghosts' are known to be temperature and UV dependent.<br>

&nbsp;&nbsp;&nbsp;&nbsp; **off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not apply this full screen refresh ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **2 minutes** &nbsp;&nbsp; - enforce full screen refresh every 2 minutes (counter against heavy 'ghosting' effect);<br>
&nbsp;&nbsp;&nbsp;&nbsp; **5 minutes** &nbsp;&nbsp; - enforce full screen refresh every 5 minutes ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **10 minutes** &nbsp; - enforce full screen refresh every 10 minutes (little or no 'ghosting') .<br>

### Traffic filter ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

In order to use this feature you need to build firmware from most recent source code, then update your SkyView EZ unit.

&nbsp;&nbsp;&nbsp;&nbsp; **off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not apply any filters ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **by Altitude (&#177; 500 meters)** &nbsp;&nbsp; - process air traffic that is not higher and not lower than 500 meters relative to your aircraft's altitude .<br>

### Power save ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

In order to use this feature you need to build firmware from most recent source code, then update your SkyView EZ unit.

&nbsp;&nbsp;&nbsp;&nbsp; **Disabled** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not use any of power saving methods ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **WiFi OFF (10 min.)** - turn SkyView Wi-Fi AP off in 10 minutes after last client has closed it's connection .<br>

### Team Member Id ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

In order to use this feature you need to build firmware from most recent source code, then update your SkyView EZ unit.

**Team Id** is a 6-digit hexadecimal unique identifier of your team member's device _( SoftRF, ICAO, FLARM, Skytraxx, OGN, PAW, etc ...)_<br>
**SkyView** will depict this team member on the _Radar screen_ in a different manner.<br>

&nbsp;&nbsp;&nbsp;&nbsp; **Example** _(traffic is above your aircraft)_:<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-32-team.jpg" height="199" width="600">
 
<br>

# Defaults

Below is an illustration of default settings for SkyView firmware rev. 0.9<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-13.jpg)

<br>

# Backup and restore

To **backup** your settings - take a screenshot of the WebUI settings page.<br>
To **restore** your settings - manually set all necessary selectors, buttons and knobs of the WebUI settings page while using earlier saved screenshot as a reference.

 