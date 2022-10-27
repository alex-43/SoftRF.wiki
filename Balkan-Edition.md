![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#compatibility-1)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#certificates)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#settings)
* [OLED display](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#oled-display)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#additional-information)

**Balkan Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been made from parts provided by manufacturer located in EU.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Balkan** is based upon third-party's hardware - [**Olimex LoRa-STM32WL-DevKit**](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price.

The **LoRa-STM32WL-DevKit** is an example of cutting edge technology. It contains:
* STMicroelectronics STM32**WLE5**CC Low Power System-on-Chip ;
    * 32-bit ARM Cortex-M4 core @ 48 MHz
    * 256KB Flash **with ECC**
    * 64KB RAM
    * Semtech **SX1262** sub-1 GHz Long Range Low Power RF Transceiver
* Bosch **BME280** I<sup>2</sup>C Humidity and Pressure Sensor ;
* micro-USB data port ;
* on-board debug probe which implements the CMSIS-DAP interface ;
* AA 3V Lithium battery connector ;
* IIS2MDCTR 3-axis magnetometer ;
* UEXT connector for external sensors

The Olimex UEXT GPS module _(based on **U-blox 7** chipset)_ is [sold separately](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#required):

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-5.jpg)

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

## Certificates

The **Olimex LoRa-STM32WL-DevKit** has few **CE** and **RoHS** signs on the product PCB and it's LoRa module.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-2.jpg)

For more information, please, contact to Olimex sales or customer service.

## Disclaimer

SoftRF firmware for Balkan Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with Olimex LoRa-STM32WL development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Olimex LoRa-STM32WL-DevKit in the firmware at any time.

For the time being ( September '22 ) there were **no** critical hardware issues reported for current version of the LoRa-STM32WL kit. However things my change over the time...<br>
If you have issues with bringing up your new Olimex LoRa-STM32WL-DevKit or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LoRa-STM32WL-DevKit&nbsp;<sup>2</sup>|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-1.jpg)|[Olimex](https://www.olimex.com/Products/IoT/LoRa/LoRa-STM32WL-DevKit/)<br>[Mouser](https://eu.mouser.com/ProductDetail/Olimex-Ltd/LoRa-STM32WL-DevKit?qs=TCDPyi3sCW2DF%252BZxsX2dXg%3D%3D)
2|GPS MODULE<br>based on U-BLOX 7|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-5.jpg)|[Olimex](https://www.olimex.com/Products/Modules/GPS/MOD-GPS/)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** .<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|UEXT PORT SPLITTER|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-3.jpg)|[Olimex](https://www.olimex.com/Products/Modules/Interface/UEXTx5/open-source-hardware)
2|UEXT 10-PIN CABLE|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-4.jpg)|[Olimex](https://www.olimex.com/Products/Components/Cables/CABLE-IDC10-15cm/)
3|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
4|Antenna <br>868 MHz <sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** .<br>
<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|868 MHz SMA dipole antenna&nbsp;<sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
2|OLED Display<br>module for UEXT|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-6.jpg)|[Olimex](https://www.olimex.com/Products/Modules/LCD/MOD-OLED-128x64/open-source-hardware)
3|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** .<br>

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition.-Quick-start) to start operating with your delivered **Balkan** board.

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

<br>

## OLED display

This option is useful to monitor the device status.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-8.jpg)

<br>

One may use this button to flip display screens.<br>
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-9.jpg)

## Optional equipment

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-8.jpg" width="500"><br>

<br>

## Additional information

1. [Olimex LoRa-STM32WL DevKIT on GitHub](https://github.com/OLIMEX/LoRa-STM32WL-DevKIT)
