<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-3.jpg" height="516" width="340">

<br>
<br>

It is supposed to require limited skills from a builder to begin with and gives an opportunity to evaluate if the **SoftRF** technology is appropriate for your needs.<br>
<br>
**Uni Edition** is based on third-party's hardware - [**TI SensorTag LPSTK-CC1352R**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#bill-of-materials) board, which is available for direct purchase from manufacturer at more or less reasonable price - 30 USD (plus shipping).

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/LPSTK-CC1352R.png)

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|<p align="center">UAT&nbsp;978</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)<sup>2</sup></p>
&nbsp;|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png) <sup>3</sup></p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far ;<br>
<sup>2</sup> - **reception** of traffic 'downlink' frames only ;<br> 
<sup>3</sup> - valid for **Uni Edition** with optional [SoftRF LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) module.<br>

## Use cases

### Receiver

TBD

### Bridge

TBD

### Solo

TBD

## Disclaimer

SoftRF firmware for Uni Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with TI SensorTag development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TI SensorTag in the firmware at any time.

For the time being ( July '20 ) there were **no** critical hardware issues reported for current version of the SensorTag kit. However things my change over the time...<br>
If you have issues with bringing up your new TI SensorTag or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|TI SensorTag LPSTK-CC1352R|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/LPSTK-CC1352R.png" height="218" width="300">|[TI Store](https://www.ti.com/store/ti/en/p/product/?p=LPSTK-CC1352R)<br> 

## Firmware

Depending on your [use case](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#use-cases), you need to choose first one file from _**Receiver**_, _**Bridge**_ or _**Solo**_ SoftRF [firmware binaries](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/CC13XX/CC1352).

**SoftRF** firmware installation and update is performed by **Bluetooth Low Energy "over-air-download"** (OAD) method from a smartphone/tablet with **Simplelink SensorTag** (Android) or **TI SensorTag** (iOS) application.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-2.jpg" height="355" width="200">

<br>
<br>

For details, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures). 

## Antenna

Sensortag's 'stock' antenna is definitely NOT the best one for 868-915 MHz band:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-ant.jpg)

It is Ok to begin with but it makes sense to further transit onto a better one.<br>
Depending on your geo location and protocol preference you may think about to use a dedicated 868, 915 or 978 MHz antenna from a 
trustworthy source.

## Enclosure

TI Sensortag comes with nice molded plastic case and rubber-like dust cover :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-4.jpg" height="239" width="300">

<br>
<br>

However, if you need more space for your external hardware options - please, consider to use 3D design of 'Sleeve' extension for the SensorTag enclosure :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-3.jpg" height="387" width="300">

<br>
<br>

STL files of this enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/Uni).

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) is a DIY companion device for **SoftRF Uni Edition**.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-skyview.jpg" height="296" width="344">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>
