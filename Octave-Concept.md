
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Octave-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Octave-Concept#compatibility-1)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Octave-Concept#disclaimer)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Octave-Concept#use-cases)
* [Epilogue](https://github.com/lyusupov/SoftRF/wiki/Octave-Concept#epilogue)

<br>

The **Octave Concept** is an experimental SoftRF design which purpose is to operate with every of air traffic radio protocols within single device.<br>
It can use up to eight independent radio modules, each of them can transmit and receive. Operation over ISM bands (439-470 MHz, 868-915 MHz) is provided by [**Ebyte E78**](https://s.click.aliexpress.com/e/_ArL6AD) component(s). Operation over UAT 978 MHz band - by [**Ebyte E70**](https://s.click.aliexpress.com/e/_DetlwSb) one.<br>  

NMEA data from single **GNSS** module (uBlox or MediaTek based) is shared across every of the radio module connected.
**BMP280** I<sup>2</sup>C air pressure sensors and **HC-05** UART-to-Bluetooth wireless adapters are bound to every module as a per-node resource.

Mix of air traffic data coming from every node is to be done at application level. There are certain EFB apps that can do this in software. One known good example is **XCSoar 7**. [It was already explained before](https://github.com/lyusupov/SoftRF/wiki/Combined-use-of-multiple-SoftRF-units) on how to mix two streams from different SoftRF devices. However, the **XCSoar 7** can actually handle up to six NMEA sources simultaneously...

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">978&nbsp;UAT<br>ADS-B</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far ;<br>
<sup>2</sup> - [**Reception**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#ads-b-out-remark) of traffic 'downlink' frames only.

## Disclaimer

SoftRF firmware for Octave Concept is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

## Use cases

Be aware that certain old Android versions can not handle more that two Bluetooth SPP connections at the same time.

### Android 5

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Octave-2.jpg)

<br>

However it is no longer a factor for the recent Android releases, such as **Android 11**:

### Android 11

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Octave-4.jpg)

<br>

### Linux

It was also confirmed that the **Octave Edition** can operate with **XCSoar 7 for Linux** as well:

```
$ hcitool scan
Scanning ...
	20:17:03:06:09:81	SOFTRF-OGN
	20:17:02:27:04:01	SOFTRF-FAN
	20:17:03:06:06:44	SOFTRF-LEG
	20:16:10:31:77:28	SOFTRF-P3I
	20:17:03:13:14:40	SOFTRF-UAT
$ sudo rfcomm bind rfcomm0 20:17:03:06:06:44
$ sudo rfcomm bind rfcomm1 20:17:03:06:09:81
$ sudo rfcomm bind rfcomm2 20:17:03:13:14:40
$ sudo rfcomm bind rfcomm3 20:17:02:27:04:01
$ sudo rfcomm bind rfcomm4 20:16:10:31:77:28
$ rfcomm
rfcomm0: 20:17:03:06:06:44 channel 1 clean 
rfcomm1: 20:17:03:06:09:81 channel 1 clean 
rfcomm2: 20:17:03:13:14:40 channel 1 clean 
rfcomm3: 20:17:02:27:04:01 channel 1 clean 
rfcomm4: 20:16:10:31:77:28 channel 1 clean 
$ stty -F /dev/rfcomm0 raw
$ stty -F /dev/rfcomm1 raw
$ stty -F /dev/rfcomm2 raw
$ stty -F /dev/rfcomm3 raw
$ stty -F /dev/rfcomm4 raw
$ xcsoar

```

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Octave-3.jpg)

## Epilogue

We remind to everyone that the **Octave** is a concept which purpose is to meet our own goals.<br>

No doubts that there are only a few individuals in the world that have a wish and sufficient skills level to build the device by themselves. We are pretty much sure that supplied materials, such as:
* idea
* picture
* [SoftRF source code](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SoftRF/src/platform/ASR66.h)
* SoftRF firmware binaries for [E78](https://github.com/lyusupov/SoftRF/raw/master/software/firmware/binaries/ASR6601/SoftRF-firmware-v1.1-ASR6601.bin) and [E70](https://github.com/lyusupov/SoftRF/raw/master/software/firmware/binaries/CC13XX/CC1310/SoftRF-Solo-v1.1-CC1310RSM.ihex) modules
* [E7x breakout PCB design](https://github.com/lyusupov/Ebyte-E78-breakout-PCB)

&nbsp;are sufficient for an experienced user to reproduce the design.

For the rest of the world we recommend to use multiple SoftRF [**Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) devices to achieve the multi-protocol operation.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Octave-5.jpg)
