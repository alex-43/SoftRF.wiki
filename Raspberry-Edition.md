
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

### Single-board computer

Generally, any of Raspberry Pi's that have 40-pin GPIO connector should suffice,<br>
but a multiple-core variant, such as 2 Model B (or more advanced 3 Model B), is highly recommended.

<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/Raspberry-Pi-2-Bare-BR.jpg" height="338" width="425">

### LoRa radio and GNSS

#### Variant 1. Basic.

1) [Dragino LoRa/GPS HAT](https://wiki.dragino.com/index.php?title=Lora/GPS_HAT)

<img src="https://wiki.dragino.com/images/c/c2/Lora_GPS_HAT1.png" height="385" width="385">

2) GPS antenna

#### Variant 2. Advanced.

1) [SoftRF LoRa module](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) or other SX1276 breakout board.<br>

If you want to make a relay (from one of RF protocols into other) - you will need two of these modules.<br>


<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-1_1-errata.jpg" height="270" width="400">

2) GNSS module

3) female DuPont jumper wires

<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/40DuPont.jpg" height="275" width="343">

## Software

## Use cases


