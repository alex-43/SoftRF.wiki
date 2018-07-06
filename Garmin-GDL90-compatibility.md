While **FLARM datalink** NMEA is the most common GA traffic awareness protocol in Europe with support from major navigation software products, such as:
- **SeeYou Mobile**, **XCSoar**, **LK8000**, **Cumulus**, ... ;
- **SkyDemon**, **EasyVFR**, **RunwayHD**, **AirNavigationPro**, ...

... there is also wide North America market where **Garmin GDL90** protocol is dominating for ADS-B solutions.<br>
A variety of EFB software is able to "speak" this language:
- **ForeFlight**, **Seattle Avionics FlyQ**, **AvNav EFB**, **Naviator**, **WingX Pro**,
- **Avare**, **FltPlan Go**, **AerovieReports**, **AvPlan**, **iFly GPS**, **DroidEFB**,...

SoftRF firmware has support to deliver traffic information toward connected software application using the **GDL90** datalink protocol.<br>

Only the minimal required amount of message types is currently implemented:
- Heartbeat ;
- Ownership Report ;
- Ownership Geometric Altitude ;
- Traffic Report.

# SkyDemon

Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>
 
Configure your **SkyDemon** as follows:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/SkyDemon_GDL90.jpg)

# Avare

Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br> 
   
At first, you will need to install and set up an **Avare plug-in** as follows:



![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Avare-plugin.jpg)


Then proceed to **Avare** app. It will show FLARM, PilotAware, OGN or FANET traffic on a moving map:



![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Avare.jpg)

      