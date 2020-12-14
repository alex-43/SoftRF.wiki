![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-7.jpg)

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#compatibility-1)
* [Comparison with Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#comparison-with-dongle-edition)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#certificates)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#recommended)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#enclosure)

<br>

**Mini Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight board form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Mini** is based upon a partner's hardware - [**Heltec Cubecell-GPS**](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (20+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/CubeCell-GPS.jpg" width="400" height="208">


**Cubecell-GPS** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker's board.<br>
<br>
The **Cubecell-GPS** is an example of cutting edge technology. It contains:
* Cypress PSoC4100S Low Power MCU ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* Air530 (GK9501 based) Low Power GNSS (GPS/GLONASS/Beidou) Receiver module ;
* 0.96" 128x64 I<sup>2</sup>C OLED display

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Comparison with [Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition)

This is a picture of the **Mini** and **Dongle**, side by side:

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-8.jpg" height="480" width="500">

<br>
<br>

"Pros" of the **Dongle** are:
* it typically comes with SoftRF firmware been factory pre-installed,
* has Type-A plug for direct connection into a PC, Mini-PC or tablet's USB slot and
* built-in SMA RF antenna connector

<br>

However, the **Mini**:
* is certified _(by Heltec)_ to meet FCC and CE requirements,
* has mini-USB connector for power or/and data transfer and
* built-in 0.96" 128x64 I<sup>2</sup>C OLED display and
* user-defined push button and
* external Li-Po battery connector and charging circuit

## Certificates

**Heltec CubeCell-GPS** (HTCC-AB02S) has the following certificates :

* (EU) CE [Certificate of compliance](https://resource.heltec.cn/download/CubeCell/E028.190.912.006.HAT_EMC_Certificate-EN.pdf)
* (US) FCC [Verification of conformity](https://resource.heltec.cn/download/CubeCell/E028.190.912.008.HAT_FCC_Certificate.pdf)

## Use cases

TBD

## Disclaimer

SoftRF firmware for Mini Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with Heltec CubeCell-GPS development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Heltec CubeCell-GPS in the firmware at any time.

For the time being ( December '20 ) there were **no** critical hardware issues reported for current version of the CubeCell-GPS kit. However things my change over the time...<br>
If you have issues with bringing up your new Heltec CubeCell-GPS or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 

<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---

## Enclosure


<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-4.jpg" height="356" width="500">

<br>
<br>

STL files of this enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/Mini).
