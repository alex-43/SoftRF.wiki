![](https://www.dragino.com/media/k2/galleries/106/Lora%20GPS%20Hat_60.png)

* [Architecture](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#architecture)
* [Hardware](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#hardware)
* [Software](Raspberry-Edition#software)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#use-cases)
    * [Example 1](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-1-basic-operation) &nbsp; Basic operation. 
    * [Example 2](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-2-change-settings-onto-p3i-radio-protocol) &nbsp; Change settings onto P3I radio protocol.
    * [Example 3](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-3-nmea-tcp-server) &nbsp; NMEA TCP server.
    * [Example 4](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-4-mix-with-ads-b-traffic) &nbsp; Mix with ADS-B traffic.
    * [Example 5](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-5-runtime-settings-update) &nbsp; Runtime settings update.
    * [Example 6](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-6-ground-station-relay-ads-b-traffic-into-air-for-use-by-ogntp-compatible-airborne-receivers) &nbsp; **Ground station.** Relay ADS-B traffic into air for use by OGNTP compatible airborne receivers.
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#settings)
<!-- * [Example 7](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-7-ground-station-protocol-converter) &nbsp; **Ground station.** Protocol "converter". -->

## Architecture

Raspberry Edition takes most advantages of the SoftRF technology from ESP hardware platform(s) and brings them onto Raspberry Pi. 
Despite that few new hardware components are now in use, majority of proven successful software features were transferred either unmodified or slightly adjusted onto this new platform, such as :
* RF IC hardware drivers ;
    * SX1276 ("SoftRF LoRa")
    * Nordic nRF905
* RF protocol encoders and decoders ;
    * "Legacy"
    * UAT (ADS-B 978 MHz)
    * OGNTP
    * P3I
    * FANET+
* Data link protocols support ;
    * FTD-12 NMEA
    * Garmin GDL90
    * Dump1090
* GNSS input parser ;
* Traffic processing core.


In addition to that, some new features, unique to Raspberry Edition has come up :
* import of ADS-B traffic (both 1090 ES and 978 UAT) from connected USB RTL-SDR hardware and software (aircraft.json) ;
* support for 2 RF ICs (transceivers) connected to one Raspberry Pi over both of SPI buses ;
* Linux GPSD service can be used as GNSS data source ;
* export and import of traffic information in uAvionix PingStation (JSON) format ;
* transmit packets in an arbitrary (raw) data format. The packet has to be "HEX-packed" inside JSON container. This can be useful for issuing OGNTP or FANET weather and other alerts. 

**These features** that available on ESP platform(s) **are NOT included into the Raspberry Pi port** :
* **WebUI**
* **Wi-Fi**
* LED ring
* Audio
* optional barometric pressure sensor and/or OLED display
* MAVLink protocol
* Bluetooth

They are to be superseded by built-in Raspberry Pi operating system capabilities. There are also chances that some of them will become ported later on.
<br>

**Summary for key differences of the Raspberry Edition relative to other ones** :
* **can receive ADS-B traffic** <sup>1</sup> ;
* **can relay (re-transmit) air traffic of one type (protocol) into a different one** ;
* **system settings can be changed in runtime, "on-the-fly"** <sup>2</sup> ;
* **command-line interface is the only one available now**.

<sup>1</sup> - with connected RTL-SDR USB "stick" ;<br>
<sup>2</sup> - this makes possible of time shared multiple RF protocol operation.<br>
<br>

## Hardware

### Single-board computer

Generally, any of Raspberry Pi's that have 40-pin GPIO connector should suffice,<br>
but a multiple-core variant, such as 2 Model B (or more advanced 3 Model B), is highly recommended.

<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/Raspberry-Pi-2-Bare-BR.jpg" height="338" width="425">

### LoRa radio and GNSS

#### Variant 1. Basic.

[Dragino LoRa/GPS HAT](https://wiki.dragino.com/index.php?title=Lora/GPS_HAT)

<!-- <img src="https://wiki.dragino.com/images/c/c2/Lora_GPS_HAT1.png" height="385" width="385"> -->

#### Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|Dragino LoRa/GPS HAT&nbsp;<sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/Dragino_HAT.jpg)|[AliExpress 1](http://s.click.aliexpress.com/e/clVjdbOo)&nbsp;[2](https://www.aliexpress.com/item/-/32891200256.html)&nbsp;[3](http://s.click.aliexpress.com/e/cXxRctSC)&nbsp;[4](http://s.click.aliexpress.com/e/gZK6Emk)
2|GNSS antenna|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/gnss-antenna.jpg)|[AliExpress](http://s.click.aliexpress.com/e/cmHDmNTK)

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

#### Wiring

<br>

![](http://wiki.dragino.com/images/thumb/0/07/Hatpin.png/582px-Hatpin.png)

<br>

#### Variant 2. Advanced.

[SoftRF LoRa module](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) or other SX1276 breakout board.<br>
If you want to make a relay (from one of RF protocols into other) - you will need two of these modules.&nbsp;<sup>4</sup><br>

<sup>4</sup> - due to [libBCM2835](https://www.airspayce.com/mikem/bcm2835/) h/w resource locking, two modules may not currently work on one board at the same time.<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/rfm95w-nrf905-1-0.jpg" height="178" width="359">

#### Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|PCB|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/SoftRF-LoRa-PCB-1.2.JPG)|<!-- <a href="https://oshpark.com/shared_projects/NxDuMzwo"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a> --><a href="https://PCBs.io/share/rYeN0"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a>
2|HopeRF RFM95-868|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/rfm95-868.jpg)|[AliExpress](https://www.aliexpress.com/item/RFM95-RFM95W-868-915-RFM95-868MHz-RFM95-915MHz-LORA-SX1276-wireless-transceiver-module-Best-quality/32832739318.html)
3|Female SMA-KHD|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/sma-khd.jpg)|[AliExpress](https://www.aliexpress.com/item/10-Pcs-SMA-Female-Jack-Solder-Edge-1-6mm-Space-PCB-Mount-Straight-RF-Connector-New/32842094243.html) <!-- (https://www.aliexpress.com/item/Free-Shipping-10pcs-SMA-KE-Jack-Female-Connector-To-Edge-Mount-PCB-Board-Receptacle-Adaptor/1432181391.html) -->
4|Antenna 868 MHz <sup>5</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)  
5|GPS/GLONASS BN-880|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/bn880.jpg)|[AliExpress](http://s.click.aliexpress.com/e/b0KAHkBA)<!-- https://www.aliexpress.com/item/Beitian-BN-880-Flight-Control-GPS-Module-Dual-Module-With-Cable-Connecotr-For-RC-Multicopter-Camera/32823432449.html --> 
6|2x7 male header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/pld14.jpg)|Local
7|Capacitor 10uF|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/decoupler.jpg)|Local
8|1x40 male header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/m40.jpg)|[AliExpress](https://www.aliexpress.com/item/10pcs-40-Pin-1x40-Single-Row-Male-2-54-Breakable-Pin-Header-Connector-Strip-for-Arduino/32806313091.html)
9|40 pcs. female DuPont jumper wires|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/40DuPont.jpg)|[AliExpress](http://www.aliexpress.com/item/40-pcs-30cm-1p-1p-female-to-female-2-54mm-Spacing-Jumper-Wire-Dupont-Cable/1905309688.html) 

<sup>5</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

### Wiring

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/RPI_SPI.jpg)

## Software

To build SoftRF software from source code, please, follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#raspberry-pi).

As a result of the build, two program binaries will become created:
- **SoftRF** - the program code designed to work with Raspberry Pi's primary SPI bus (SPI 0), TCP input port is 30007;
- **SoftRF-aux** - the same program but to run over auxiliary SPI bus (SPI 1), TCP input port is 30008.

## Use cases

### Custom built glider instrument panel.

<br>

Flight computer hardware: **Raspberry Pi**.<br>
EFB software: **XCSoar**. 

<br>

![Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/instrument-panel-1.jpg)|![](https://thingiverse-production-new.s3.amazonaws.com/assets/be/b4/1b/2b/96/flask-mount-4.jpg)|![](https://thingiverse-production-new.s3.amazonaws.com/assets/58/18/43/94/1e/flask-mount-2.jpg)|![](https://thingiverse-production-new.s3.amazonaws.com/assets/d1/23/3e/dc/4c/pitot-static-joint-2.jpg)
:---:|:---:|:---:|:---:
[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/instrument-panel-1.jpg)|[Full picture](https://thingiverse-production-new.s3.amazonaws.com/assets/be/b4/1b/2b/96/flask-mount-4.jpg)|[Full picture](https://thingiverse-production-new.s3.amazonaws.com/assets/58/18/43/94/1e/flask-mount-2.jpg)|[Full picture](https://thingiverse-production-new.s3.amazonaws.com/assets/d1/23/3e/dc/4c/pitot-static-joint-2.jpg)

<br>
<br>

* [Example 1](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-1-basic-operation) &nbsp; Basic operation. 
* [Example 2](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-2-change-settings-onto-p3i-radio-protocol) &nbsp; Change settings onto P3I radio protocol.
* [Example 3](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-3-nmea-tcp-server) &nbsp; NMEA TCP server.
* [Example 4](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-4-mix-with-ads-b-traffic) &nbsp; Mix with ADS-B traffic.
* [Example 5](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-5-runtime-settings-update) &nbsp; Runtime settings update.
* [Example 6](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-6-ground-station-relay-ads-b-traffic-into-air-for-use-by-ogntp-compatible-airborne-receivers) &nbsp; **Ground station.** Relay ADS-B traffic into air for use by OGNTP compatible airborne receivers.
* [Example 7](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#example-7-ground-station-protocol-converter) &nbsp; **Ground station.** Protocol "converter".

<br>

### Example 1. Basic operation. 

"Normal" operation mode.<br>
Default settings activity:
- OGNTP radio protocol is in use ;
- Raspberry Pi system timezone is "Zulu" (UTC) and date&time are in sync with real world ones ;
- GNSS source produces \<CR>\<LF> terminated NMEA sentences ;
- SoftRF takes NMEA GNSS sentences from standard input ;
- it transmits own position report beacon into the RF air within certain time interval ;
- it receives beacons from air traffic around and qualifies them as alerts ;
- SoftRF sends the traffic reports in FLARM-compatible NMEA format over standard output stream.

```
pi@raspberrypi $ cat /etc/timezone
Etc/UTC
pi@raspberrypi $ date ; ntptime | grep 2020
Mon Apr 27 05:27:34 UTC 2020
  time e250ebc6.f3abfb9c  Mon, Apr 27 2020  5:27:34.951, (.951843992),
pi@raspberrypi $ stty -F /dev/ttyAMA0 9600 raw
pi@raspberrypi $ cat /dev/ttyAMA0 | sudo ./SoftRF
SX1276 RFIC is detected.
$GPGSA,A,3,02,30,05,06,07,09,,,,,,,5.09,3.19,3.97*04
$GPRMC,145750.00,A,5XXX.XXX68,N,03XXX.XXX33,E,0.701,,051118,,,A*7E
$GPGGA,145750.00,5XXX.XXX68,N,03XXX.XXX33,E,1,06,3.19,179.2,M,12.5,M,,*5E
$PFLAA,3,0,0,0,2,C5D804!OGN_C5D804,0,,0,00000.0,1*60
$PFLAU,1,1,2,1,3,-30,2,0,0*4E
 
   < ... skipped ... >
```

### Example 2. Change settings onto P3I radio protocol. 

```
pi@raspberrypi $ cat /etc/timezone
Etc/UTC
pi@raspberrypi $ stty -F /dev/ttyAMA0 9600 raw
pi@raspberrypi $ { echo "{class:SOFTRF,protocol:P3I,band:UK}" ; cat /dev/ttyAMA0 ; } | sudo ./SoftRF
SX1276 RFIC is detected.
$GPGSA,A,3,02,30,05,06,07,09,,,,,,,5.09,3.19,3.97*04
$GPRMC,145750.00,A,5XXX.XXX68,N,03XXX.XXX33,E,0.701,,051118,,,A*7E
$GPGGA,145750.00,5XXX.XXX68,N,03XXX.XXX33,E,1,06,3.19,179.2,M,12.5,M,,*5E
$PFLAA,3,0,0,0,2,C5D804!PAW_C5D804,0,,0,00000.0,1*60
$PFLAU,1,1,2,1,3,-30,2,0,0*4E
 
   < ... skipped ... >
```

### Example 3. NMEA TCP server. 

Default settings.<br> 
Listen on TCP port 10110 for incoming connections.<br>
When a client is connected - NMEA data stream is transferred to the client's application. 

```
pi@raspberrypi $ cat /etc/timezone
Etc/UTC
pi@raspberrypi $ stty -F /dev/ttyAMA0 9600 raw
pi@raspberrypi $ cat /dev/ttyAMA0 | sudo ./SoftRF | netcat -l 10110 -k

```

### Example 4. Mix with ADS-B traffic. 

Default settings.

```
pi@raspberrypi $ cat /etc/timezone
Etc/UTC
pi@raspberrypi $ stty -F /dev/ttyAMA0 9600 raw
pi@raspberrypi $ cat /dev/ttyAMA0 | sudo ./SoftRF
SX1276 RFIC is detected.
$GPGSA,A,3,02,30,05,06,07,09,,,,,,,5.09,3.19,3.97*04
$GPRMC,145750.00,A,5XXX.XXX68,N,03XXX.XXX33,E,0.701,,051118,,,A*7E
$GPGGA,145750.00,5XXX.XXX68,N,03XXX.XXX33,E,1,06,3.19,179.2,M,12.5,M,,*5E
$PFLAA,3,0,0,0,2,C5D804!OGN_C5D804,0,,0,00000.0,1*60
$PFLAU,1,1,2,1,3,-30,2,0,0*4E
 
   < ... skipped ... >
```

Open a concurrent shell session. Make sure that **dump1090** <sup>6</sup> (ADS-B) process is running.<br>

```
pi@raspberrypi $ ps -ax | grep dump1090
2381 pts/1    Sl+    1:53 dump1090 --interactive --net
```

<sup>6</sup> - Oliver Jowett's (mutability) variant of **dump1090** from [unmaintained](https://github.com/mutability/dump1090/tree/unmaintained) branch is the only one that is currently supported by SoftRF. Other variants of **dump1090** are known to use a different format of JSON output which is not compatible with **Raspberry Edition**.

Take current ADS-B traffic data from **dump1090** web output port and transfer it onto SoftRF's TCP input port (30007):

```
pi@raspberrypi $ wget -q -O - http://localhost:8080/data/aircraft.json | nc -N localhost 30007
```

One time transfer is shown in the example. To keep the traffic picture up to date - you need to repeat the transfer at certain interval, say, 6-10 seconds.

### Example 5. Runtime settings update. 

"Normal" operation mode. Default settings. <br>

```
pi@raspberrypi $ cat /etc/timezone
Etc/UTC
pi@raspberrypi $ stty -F /dev/ttyAMA0 9600 raw
pi@raspberrypi $ cat /dev/ttyAMA0 | sudo ./SoftRF
SX1276 RFIC is detected.
$GPGSA,A,3,02,30,05,06,07,09,,,,,,,5.09,3.19,3.97*04
$GPRMC,145750.00,A,5XXX.XXX68,N,03XXX.XXX33,E,0.701,,051118,,,A*7E
 
   < ... skipped ... >

```

Open a concurrent shell session.<br>
Change protocol setting onto P3I:

```
pi@raspberrypi $ echo "{ class:SOFTRF,protocol:P3I }" | nc -N localhost 30007
pi@raspberrypi $
```

### Example 6. Ground station. Relay ADS-B traffic into air for use by OGNTP compatible airborne receivers.

"Relay" operating mode.<sup>7</sup>&nbsp; Rest of settings are default.

```
pi@raspberrypi $ cat /etc/timezone
Etc/UTC
pi@raspberrypi $ stty -F /dev/ttyAMA0 9600 raw
pi@raspberrypi $ { echo "{class:SOFTRF,mode:RELAY}" ; cat /dev/ttyAMA0 ; } | sudo ./SoftRF
SX1276 RFIC is detected.

```

<sup>7</sup> - SoftRF application has to be restarted once per every 49 days of uptime to avoid possible issues associated with rollover of 32-bit wide milliseconds counter (drawback of Arduino backend).

Open a concurrent shell session. Make sure that **dump1090** <sup>8</sup> (ADS-B) process is running.<br>

```
pi@raspberrypi $ ps -ax | grep dump1090
2381 pts/1    Sl+    1:53 dump1090 --interactive --net
```

<sup>8</sup> - Oliver Jowett's (mutability) variant of **dump1090** from [unmaintained](https://github.com/mutability/dump1090/tree/unmaintained) branch is the only one that is currently supported by SoftRF. Other variants of **dump1090** are known to use a different format of JSON output which is not compatible with **Raspberry Edition**.

Take current ADS-B traffic data from **dump1090** web output port and transfer it onto SoftRF's TCP input port (30007):

```
pi@raspberrypi $ wget -q -O - http://localhost:8080/data/aircraft.json | nc -N localhost 30007
```

To keep the traffic picture up to date - you need to repeat the transfer at certain interval, say, 6-10 seconds.

<br>

<img src="https://user-images.githubusercontent.com/5849637/71777975-9a73f500-2fb8-11ea-8157-00394014524f.JPG" height="450" width="600">

<!--
### Example 7. Ground station. Protocol "converter".

["Advanced"](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#variant-2-advanced) hardware with two [SoftRF-LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) modules is required to run this example. <sup>7</sup><br>
First radio is receiving PilotAware traffic. Second one is re-transmitting the beacons for local OGNTP air traffic.<br>

<sup>7</sup> - due to [libBCM2835](https://www.airspayce.com/mikem/bcm2835/) GPIO h/w resource locking, two SoftRF processes may not currently work on one Raspberry Pi at the same time.<br>

1) Share your single GNSS receiver by means of Linux GPSD service:
```
pi@raspberrypi $ ps -ax | grep gpsd
 1705 ?        S<s    0:00 /usr/sbin/gpsd -N /dev/ttyAMA0 
```

2) Drive secondary radio in "Relay" mode:
```
pi@raspberrypi $ { echo "{class:SOFTRF,mode:RELAY}" ; gpspipe -r ; } | sudo ./SoftRF-aux
SX1276 RFIC is detected.

```

3) Use primary radio:
- in "Normal" mode ;
- with P3I protocol ;
- transmitter is off ;
- no NMEA ;
- output format is [uAvionix JSON](https://uavionix.com/downloads/pingstation/pingStation-ICD.pdf) ;
- redirect output onto secondary SoftRF TCP JSON input port.

```
pi@raspberrypi $ { echo "{class:SOFTRF,protocol:P3I,band:UK,txpower:OFF,nmea:{output:OFF},json:PING}" ; gpspipe -r ; } | sudo ./SoftRF | nc -N localhost 30008

```
-->

<br>

## Settings

Settings are explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Settings).

**Raspberry Edition** specific JSON keywords are listed in this table:


1|2|3|4|5
---|---|---|---|---
class|SOFTRF|mode|NORMAL
 | | | |RELAY
 | | | | |
&nbsp; | &nbsp; |protocol|LEGACY
&nbsp; | &nbsp; | |OGNTP
&nbsp; | &nbsp; | |P3I
&nbsp; | &nbsp; | |FANET
 | | | | |
&nbsp; | &nbsp; |band|AUTO
&nbsp; | &nbsp; | |EU
&nbsp; | &nbsp; | |RU
&nbsp; | &nbsp; | |CN
&nbsp; | &nbsp; | |US
&nbsp; | &nbsp; | |AU
&nbsp; | &nbsp; | |NZ
&nbsp; | &nbsp; | |UK
&nbsp; | &nbsp; | |IN
&nbsp; | &nbsp; | |IL
&nbsp; | &nbsp; | |KR
 | | | | |
&nbsp; | &nbsp; |aircraft_type|GLIDER
&nbsp; | &nbsp; | |TOWPLANE
&nbsp; | &nbsp; | |POWERED
&nbsp; | &nbsp; | |HELICOPTER
&nbsp; | &nbsp; | |UAV
&nbsp; | &nbsp; | |HANGGLIDER
&nbsp; | &nbsp; | |PARAGLIDER
&nbsp; | &nbsp; | |BALLOON
&nbsp; | &nbsp; | |STATIC
 | | | | |
&nbsp; | &nbsp; |alarm|NONE
&nbsp; | &nbsp; | |DISTANCE
&nbsp; | &nbsp; | |VECTOR
 | | | | |
&nbsp; | &nbsp; |txpower|FULL
&nbsp; | &nbsp; | |LOW
&nbsp; | &nbsp; | |OFF
 | | | | |
&nbsp; | &nbsp; |nmea|gnss|true
&nbsp; | &nbsp; | &nbsp; | |false
 | | | | |
&nbsp; | &nbsp; | &nbsp; |private|true
&nbsp; | &nbsp; | &nbsp; | |false
 | | | | |
&nbsp; | &nbsp; | &nbsp; |legacy|true
&nbsp; | &nbsp; | &nbsp; | |false
 | | | | |
&nbsp; | &nbsp; | &nbsp; |sensors|true
&nbsp; | &nbsp; | &nbsp; | |false
 | | | | |
&nbsp; | &nbsp; | &nbsp; |output|OFF
&nbsp; | &nbsp; | &nbsp; | |UART
&nbsp; | &nbsp; | &nbsp; | |UDP
 | | | | |
&nbsp; | &nbsp; |gdl90|OFF
&nbsp; | &nbsp; | |UART
&nbsp; | &nbsp; | |UDP
 | | | | |
&nbsp; | &nbsp; |d1090|OFF
&nbsp; | &nbsp; | |UART
 | | | | |
&nbsp; | &nbsp; |json|OFF
&nbsp; | &nbsp; | |PING
 | | | | |
&nbsp; | &nbsp; |stealth|true
&nbsp; | &nbsp; | |false
 | | | | |
&nbsp; | &nbsp; |no_track|true
&nbsp; | &nbsp; | |false

