* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#compatibility-1)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#settings)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#optional-equipment)

**Bracelet Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight wristband form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Bracelet** is based upon a partner's hardware - [**TTGO T-Impulse**](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (30+ USD).<br>

<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/Bracelet-1.jpg" width="400" height="400">

**T-Impulse** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN wristband with GNSS receiver and 9DOF sensor.<br>
<br>
The board's **design is a joint development** of both **LilyGO&#174;** company and **SoftRF** project.<br>
<br>
The **T-Impulse** is an example of cutting edge technology. It contains (_some of the most popular_):
* STMicroelectronics STM32L073Z Low Power MCU ;
* Semtech SX127x Long Range Low Power RF Transceiver ;
* Sony CXD5603GF Low Power GNSS Receiver ;
* TDK InvenSense ICM-20948 Inertial Measurement Unit ;
* 0.49" I<sup>2</sup>C OLED display


## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Disclaimer

SoftRF firmware for Bracelet Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with TTGO T-Impulse wristband. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Impulse in the firmware at any time.

For the time being ( Sep '21 ) there were **no** critical hardware issues reported for current version of the T-Impulse wristband. However things my change over the time...<br>
If you have issues with bringing up your new TTGO T-Impulse or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Impulse&nbsp;<sup>1</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Bracelet-2.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AVK1N4)


<sup>1</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

**NOTICE**: Use comments area of your order to ask seller if they can pre-install SoftRF firmware into your T-Impulse wristband(s) before shipping.<br>

