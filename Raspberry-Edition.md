
* [Architecture](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#architecture)
* [Hardware](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#hardware)
* [Software](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#software)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#use-cases)

## Architecture

Raspberry Edition takes most advantages of the SoftRF technology from ESP hardware platform(s) and brings them onto Raspberry Pi. 
Despite that few new hardware components are now in use, majority of proven successful software features were transferred either unmodified or slightly adjusted onto this new platform, such as :
* RF IC hardware drivers ;
    * SX1276 ("SoftRF LoRa")
    * Nordic nRF905 <sup>1</sup>
* RF protocol encoders and decoders ;
    * "Legacy"
    * OGNTP
    * P3I
    * FANET+
* Data link protocols support ;
    * NMEA
    * Garmin GDL90
    * Dump1090
* GNSS input parser ;
* Traffic processing core.


<sup>1</sup> - nRF905 IC driver is not well tested yet on Raspberry Pi.<br>

In addition to that, some new features, unique to Raspberry Edition has come up :
* import of ADS-B traffic (both 1090 ES and 978 UAT) from connected USB RTL-SDR hardware and software (aircraft.json) ;
* support for 2 RF ICs (transceivers) connected to one Raspberry Pi over both of SPI buses ;
* Linux GPSD service can be used as GNSS data source ;
* export and import of traffic information in uAvionix PingStation (JSON) format ;
* transmit packets in arbitrary (raw) data format being HEX-packed inside JSON container. Can be useful for issuing OGNTP or FANET weather and other alerts. 

These features that available on ESP platform(s) are not included into the Raspberry Pi port :
* WebUI
* LED ring
* Audio
* optional barometric sensor and/or OLED
* MAVLink protocol
* Bluetooth
* Wi-Fi

They are to be superseded by built-in Raspberry Pi operating system capabilities. There are also chances that some of them will become ported later on.
<br>

**Summary for key differences of the Raspberry Edition relative to other ones** :
* **can receive ADS-B traffic** ;
* **can relay (re-transmit) air traffic of one type (protocol) into a different one** ;
* **system settings can be changed in runtime, "on-the-fly"** <sup>2</sup> ;
* **command-line interface is the only one available now**.

<sup>2</sup> - this makes possible of time shared multiple RF protocol operation.<br>
<br>

## Hardware

## Software

## Use cases


