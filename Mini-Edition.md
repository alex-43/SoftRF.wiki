![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-7.jpg)

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#compatibility-1)
* [Comparison with Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#comparison-with-dongle-edition)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#certificates)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#use-cases)
    * [Embedded component](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#embedded-component)
    * [Autonomous unit](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#autonomous-unit)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#enclosure)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#buttons)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#leds)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#additional-information-on-cubecell-gps-board) 

<br>

**Mini Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight board form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Mini** is based upon third-party's hardware - [**Heltec Cubecell-GPS**](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (20+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/CubeCell-GPS.jpg" width="400" height="208">


**Cubecell-GPS** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker board.<br>
<br>
The **Cubecell-GPS** is an example of cutting edge technology. It contains:
* Cypress PSoC4100S Low Power MCU ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* Air530 (GK9501 based) or Air530Z (AT6558 based) Low Power GNSS (GPS/GLONASS/BD) Receiver module ;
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
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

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
* is **certified** _(by Heltec)_ to meet **FCC and CE** requirements,
* has micro-USB connector to supply power or/and data transfer, and
* built-in 0.96" 128x64 I<sup>2</sup>C OLED display, and
* push button with software defined function, and
* external Li-Po battery charging circuit

## Certificates

**Mini** is the second _( after [**Uni**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) )_ SoftRF Edition that uses RF design approved by appropriate government agencies.

**Heltec CubeCell-GPS** (HTCC-AB02S) has the following certificates :

* (EU) CE [Certificate of compliance](https://resource.heltec.cn/download/CubeCell/E028.190.912.006.HAT_EMC_Certificate-EN.pdf)
* (US) FCC [Verification of conformity](https://resource.heltec.cn/download/CubeCell/E028.190.912.008.HAT_FCC_Certificate.pdf)

These approvals are typically applicable for:
- land use and
- with genuine factory firmware.

## Use cases

### Embedded component

The **Mini** is a drop-in replacement for a wired GPS module that is typically used by e-Readers adapted for aviation purpose, such as Rakuten **Kobo**. 

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-11.jpg)

<br>

This is an illustration on how to wire a **Kobo Mini** with the Heltec CubeCell-GPS , e-Reader side: 

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-9.jpg" height="435" width="600">

<br>
<br>

From the **CubeCell** side: <sup>2</sup>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-10.jpg" height="412" width="600">

<br>

<sup>2</sup> - it is recommended to connect VDD with pin 7 of the CubeCell-GPS header _(as shown on the picture above)_. This is a signal for the SoftRF firmware to make it's battery voltage monitor inactive.

For serial port pins mapping of other **Kobo** e-Reader variants, please, read the [Get High, Stay High](http://gethighstayhigh.co.uk/kobo-self-build/) web page.

**Connection settings**: 38400, 8, N, 1

<br>

### Autonomous unit

The **Mini** is also good to operate as a standalone, battery powered device - similar to most of other [**SoftRF Editions**](https://github.com/lyusupov/SoftRF#highlights) do.

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-3.jpg)

<br>

The bare **CubeCell** board comes without any of built-in 2.4 GHz wireless interfaces nor pressure sensors.
If you think you need these extensions - you may consider to solder a 'daughterboard' that will provide these features missing.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-6.jpg" height="436" width="600">

<br>
<br>

The BLE + Baro daughter board is attached to the back of the **Mini** unit.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-5.jpg" height="355" width="600">

<br>
<br>

Use the [HM-10 datasheet](ftp://imall.iteadstudio.com/Modules/IM130614001_Serial_Port_BLE_Module_Master_Slave_HM-10/DS_IM130614001_Serial_Port_BLE_Module_Master_Slave_HM-10.pdf) to become familiar with and configure the BLE module prior to first use with the SoftRF **Mini Edition**.  

An example of proper XCSoar Device assignment:

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-14.jpg" height="528" width="600">

<br>
<br>

## Disclaimer

SoftRF firmware for Mini Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Heltec CubeCell-GPS development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Heltec CubeCell-GPS in the firmware at any time.

For the time being ( December '20 ) there were **no** critical hardware issues reported for current version of the CubeCell-GPS kit. However things my change over the time...<br>
If you have issues with bringing up your new Heltec CubeCell-GPS or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Heltec<br>CubeCell-GPS&nbsp;<sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/CubeCell-GPS.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_AaoUDH)&nbsp;[2](https://s.click.aliexpress.com/e/_ABa6kv)&nbsp;[3](https://www.aliexpress.com/item/4001112191614.html)<br> 


<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>

<br>

The following parts are optional and could make sense for **Autonomous device** use case.

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|602248 560mAh Li-Po battery with JST 1.25mm 2pin connector|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/JST125-602248.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AcmEAN)<br>
2|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
3|HM-10 Bluetooth&nbsp;LE module|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/hm10.jpg)|TBD
4|SoftRF [**WebTop Serial**](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter)|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-4.jpg">|[AliExpress 1](http://s.click.aliexpress.com/e/_eO1s3z)&nbsp;[2](http://s.click.aliexpress.com/e/_etRHZz)&nbsp;[3](http://www.aliexpress.com/item/32420325023.html)&nbsp;[4](http://s.click.aliexpress.com/e/_eKB0Wb)&nbsp;[5](http://s.click.aliexpress.com/e/_eMF2bd)

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition.-Quick-start) to start operating with your delivered **Mini** board.

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

If you are an application developer and you think about to add the **Mini** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

## Enclosure

Decision was not to create a unique 3D design of enclosure for **Embedded** use case because there are plenty of **Kobo** cases available on the [Thingiverse](https://www.thingiverse.com/) portal. Just use [Kobo + case](https://www.thingiverse.com/search?q=kobo+case&type=things&sort=relevant) keywords for your search requests.

However, there is a SoftRF custom 3D design applicable for **Autonomous device** use case:  

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-4.jpg" height="356" width="500">

<br>
<br>

STL files of this enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/Mini).

## Buttons

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-12.jpg)

### Mode button function

When unit is **Off**:<br>
- press and release mode button to turn the unit **On**.

When unit is **On**:<br>
- press and release mode button to scroll onto next OLED information page, or
- press and keep holding mode button for 2-3 seconds to turn the unit **Off**.

## LEDs

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-13.jpg)

Green LED flashes when built-in GNSS module has proper satellites fix.<br>
Orange LED indicates battery charging status and/or power supply over micro-USB port _(when battery is not connected)_.

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active|<p align="center">56 mA</p>
Sleep|<p align="center">0.4 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) is a DIY companion device for **Mini Edition**.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Mini-16.jpg" height="296" width="349">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

## Additional information on CubeCell-GPS board

1. [Heltec product info](https://heltec.org/product/htcc-ab02s/)
2. [Heltec ASR650x Arduino DE on GitHub](https://github.com/HelTecAutomation/ASR650x-Arduino)
3. [Schematics](https://resource.heltec.cn/download/CubeCell/HTCC-AB02S/HTCC-AB02S_SchematicDiagram.pdf)
