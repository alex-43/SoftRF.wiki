
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-22.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#compatibility-1)
* [Comparison with **Prime Mark II**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#comparison-with-prime-mark-ii)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#use-cases)
    * [Transmitter](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#1-transmitter)
    * [Transceiver](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#2-transceiver)
    * [USB GNSS Receiver](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#3-usb-gnss-receiver)
    * [Summary](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#4-summary)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#enclosure)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#optional-equipment)
* [Alternative power source](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#alternative-power-source)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#additional-information-on-t-motion-board) 
* [What's new in year 2021 variant of LilyGO&#174;&nbsp;&&nbsp;SoftRF T-Motion](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#t-motion-of-year-2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

**Dongle Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight "USB stick" form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Dongle** is based upon a partner's hardware - [**TTGO T-Motion**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (20+ USD).<br>

<p><img src="https://user-images.githubusercontent.com/5849637/128623511-4af73ca3-1be6-4ce0-b8ee-9b513cc0304e.png" width="350" height="267"><img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-motion.jpg" width="400" height="400"></p>

**T-Motion** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker's board.<br>
<br>
The board's **design is a joint development** of both **LilyGO&#174;** company and **SoftRF** project.<br>
<br>
The **T-Motion** is an example of cutting edge technology. It contains (_some of the most popular_):
* STMicroelectronics STM32L073Z Low Power MCU ;
* Semtech SX1276 Long Range Low Power RF Transceiver **with TCXO** clock source ;
* Sony CXD5603GF Low Power GNSS Receiver

\- inside very compact [AcSiP's S7xG](http://www.acsip.com.tw/index.php?action=products-detail&fid1=19&fid2=&fid3=&id=41&lang=3) "3-in-1" system-in-package.

Effective from January 16th of year 2020 the **LilyGO&#174;** manufacturer has started to ship the **T-Motion** board with SoftRF firmware been pre-installed **by default**.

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

## Comparison with [Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)

This is a picture of the **Dongle**s and **Prime Mk2**, side by side:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-25.jpg)

<br>

[SoftRF Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) is way more friendly and advanced device.<br>
If you still don't own it - it is recommended to build it first and become familiar with.<br>

"Pros" of **Prime Mark II** are:
* it is **self-powered**
* has much **greater** computational **performance**
* **wireless** (Wi-Fi and Bluetooth)
* has friendly **WebUI** interface 

<br>

However, the **Dongle** is:
* approx. 3-4 times **smaller**
* has **3-4 times less power consumption** (active average)
* **less heavy**
* **does not contain flammable materials**
* less expensive
* a bit easier to start with
* can (optionally) do Wi-Fi and WebUI with assistance of [**WebTop Serial** adapter](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter)

## Use cases

### 1) Transmitter

**Aircraft**, **UAV** <sup>2</sup> , **balloon** or ground **vehicle** onboard location beacon:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-21.jpg)

Just plug the **Dongle** into:
* USB power bank, or
* USB solar panel, or
* car's USB power outlet, or
* aircraft's USB power outlet.

and wait until the device will pick up GNSS satellites. It will start transmitting automatically.

<sup>2</sup> - for **UAV** power supply restrictions, please read [this section](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#alternative-power-source).

By default, the **Dongle** is configured to operate over **OGNTP** radio protocol. You can further select other protocol through [settings change procedure](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#settings).   

When other air traffic with the same radio protocol been enabled will fly around - the pilot will be able to see you and avoid.

Depending on the protocol selection and availability of proper ground stations nearby you may or may not see your active **Dongle** device on a [Open Glider Network](http://wiki.glidernet.org/) live traffic portal(s), such as: http://glidertracker.org/

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-5.jpg)

### 2) Transceiver

In between short transmit sessions, the **Dongle** receives air traffic data with built-in radio, then delivers the data over USB port to a partner device, such as:
* Smartphone <sup>3</sup>
* **Tablet** <sup>3</sup>
* **e-Reader** <sup>3</sup>
* Desktop or laptop PC
* **Raspberry Pi**
* MiniPC
* Wi-Fi router <sup>3</sup>
* Car multimedia <sup>3</sup>

<sup>3</sup> - "USB Host" function is required

This gives an opportunity for you, as a pilot, to see and avoid other nearby air traffic.  

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-35.jpg)

<br>

The **Dongle** is also capable to transfer the data via 3.3 Volts UART interface (38400, 8N1), as well.<br>
Example of use:
* [SkyView EZ](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#optional-equipment)

### 3) USB GNSS Receiver

If you are not flying today, you can still use this device as a generic USB GNSS receiver.<br>
By default, the **Dongle** is producing a NMEA output, which contains most important navigation sentences, such as:
- **RMC**
- **GGA**
- **GSA**  

Example of output sentences:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-17.jpg)

However, when you are going to use it on the ground, it is recommended to either:
- disable radio transmit in [the device settings](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#settings), or
- disconnect it's SMA antenna and substitute it with a 50 Ohm [_dummy load_](http://s.click.aliexpress.com/e/eIkjgJ5q).

### 4) Summary

There is a wide range of application scenarios for the **Dongle** including, but not limited to, these ones:

- You already own a [Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) or a [Standalone](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition), you are happy with the device, but you want to operate SoftRF over more radio protocols, in order to increase your safety :

    while keeping in use of **Prime MkII** or **Standalone** with your most favorite protocol, build a **Dongle**, set it up and operate it on your _secondary_ protocol of preference. Even if the **Dongle** will 'transmit only' - other air traffic will able to see you and avoid ;
 
- You fly with [**SkyView Pi**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi), [**OpenVario**](https://www.openvario.org), [**Stratux**](http://stratux.me/), [**PilotAware**](https://pilotaware.com/pilotawareintroduction/) or other Raspberry Pi or mini-PC based flight assistant which already uses a generic USB GPS dongle as a source of time, location and speed data :

    you may consider to substitute your "GPS stick" with a SoftRF **Dongle**. The **Dongle** will keep supplying your flight assistant with GNSS data, but it also transmits your current location over ISM RF radio and provides your application software with most recent air traffic information as well ;

- You have a Wi-Fi router available on the ground of your home base airfield and you want to monitor local area air traffic from a place whenever you are located now :

    plug the **Dongle** into the router's USB slot, configure "Serial to TCP/UDP" mapping, setup port forwarding into local (Wi-Fi) network and/or Internet, take care about basic security. Once everything is set up - you will be able to read NMEA, GDL90 or D1090 airport traffic data from your **Dongle** anywhere in the world ;

- You operate a **UAV** (or **balloon**) and you want for other air traffic to be able to see it and avoid :

     [set](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#settings) **Dongle**'s radio protocol of your preference, mount the device onto your **UAV** or **balloon** (while taking care of best satellites view possible), [connect it with power supply wires](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#alternative-power-source) and that's it ;    

If you have your own **Dongle**'s use case, you've implemented it and you've succeeded with using it for a while - don't hesitate to share your experience with other SoftRF users over this Community Support Gitter channel: &nbsp;&nbsp;&nbsp; [![Join the chat at https://gitter.im/lyusupov/SoftRF](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/lyusupov/SoftRF?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Disclaimer

SoftRF firmware for Dongle Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with TTGO T-Motion board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Motion in the firmware at any time.

For the time being ( Dec '19 ) there were **no** critical hardware issues reported for current version of the T-Motion board. However things my change over the time...<br>
If you have issues with bringing up your new TTGO T-Motion or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;&nbsp;&&nbsp;SoftRF<br>T-Motion&nbsp;<sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-motion.jpg)|[AliExpress 1](http://s.click.aliexpress.com/e/ezmTZqhw)&nbsp;[2](https://www.aliexpress.com/item/4000571051141.html)&nbsp;[3](https://s.click.aliexpress.com/e/_ABajeT)<br><!-- (http://s.click.aliexpress.com/e/mXuHXFTw) -->[Banggood](https://www.banggood.com/custlink/Km3EK8AZE0)<br>[Ebay](https://www.ebay.com/itm/LILYGO-SoftRF-TTGO-T-Motion-S76G-Lora-Chip-LORA-868-915-923Mhz-Antenna-GPS/114201549280)


<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>
<!--
**NOTICE**: Use comments area of your order to ask seller if they can pre-install SoftRF firmware into your T-Motion board(s) before shipping.<br>
-->

### Recommended

The **T-Motion** has been designed as a multipurpose development board with very limited power consumption. Because of that, **T-Motion** has bare minimum of built-in service features. As an example of that - it has no any LEDs available.<br>
In order for your familiarization process with the board to proceed smoothly, it is **highly recommended** to purchase **external 0.96" OLED status display**, listed below.<br> 

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|TTGO 0.96" I<sup>2</sup>C OLED display|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/oled-096.jpg)|[AliExpress](https://www.aliexpress.com/item/32922106384.html)
2|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
3|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)

#### Example:

1) Isolate:
    * BMP280 **CSB** and **SDD** from touching **Dongle**'s pads
    * **OLED** elements from touching **GNSS antenna** surface
2) Solder:
    * 4 I<sup>2</sup>C bus wires

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-41.jpg" width="600" height="299">

<br>

### Optional

Depending on your Dongle installation location, you may need to use a USB extension cable and/or alternative RF antenna to get better satellites reception and/or "line of sight" radio signal propagation.<br>
When a wireless connection to your smartphone or tablet is required (while use of [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) is not applicable) - there are few options to choose from :
* [SoftRF **WebTop Serial**](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter) Wi-Fi to RS-232C adapter ;
* HC-05 Bluetooth SPP module.

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|868 MHz SMA dipole antenna&nbsp;<sup>5</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
2|USB Extension Cable|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/usb-ext.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Mj2bmXHe)
3|Serial WiFi v1.0|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-4.jpg">|[AliExpress 1](http://s.click.aliexpress.com/e/_eO1s3z)&nbsp;[2](http://s.click.aliexpress.com/e/_etRHZz)&nbsp;[3](http://www.aliexpress.com/item/32420325023.html)&nbsp;[4](http://s.click.aliexpress.com/e/_eKB0Wb)&nbsp;[5](http://s.click.aliexpress.com/e/_eMF2bd)
4|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)
5|micro-USB or Type-C OTG adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/musb-typec.jpg)|[AliExpress](http://s.click.aliexpress.com/e/B3mumMaM)<br>

<sup>5</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition.-Quick-start) to start operating with your delivered **Dongle** board.

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is explained [here](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

If you are an application developer and you think about to add the Dongle configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

## Enclosure

When a basic cover from moisture, grease and dust is sufficient for you - it is quite typical to use a [heat shrink tube](http://s.click.aliexpress.com/e/BZ2bGfUG) for this purpose. Matching diameter of the tube for T-Motion board is 22-24 mm.<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-26.jpg)

<br>

However, it is recommended to consider more solid and much better looking plastic case, like this one:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-21.jpg)

<br>

STL files of this 3D printable enclosure are available. For details, please, read [that page](https://github.com/lyusupov/SoftRF/tree/master/case/Dongle).

There is also an option to purchase a molded plastic enclosure as a part of the **LilyGO&#174;** [**T-Motion 2021**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#t-motion-of-year-2021) board order:

![](https://user-images.githubusercontent.com/5849637/128623511-4af73ca3-1be6-4ce0-b8ee-9b513cc0304e.png)

## Optional equipment
1. **SoftRF** [**WebTop Serial**](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter) adapter

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-6.jpg" height="322" width="350">

<br>
<br>

2. **SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<img src="https://files.gitter.im/5a0a9683d73408ce4f7e7d3e/4BBO/WT-USB-1.jpg" width="500"><br>

<br>

3. [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) and [**SkyView Pi**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi) are DIY companion devices for **SoftRF Dongle Edition**.

<br>

[**EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ)
<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-24.jpg" height="296" width="292">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

[**Pi**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi)
<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-37.jpg" height="422" width="400"></p>

<br>

## Alternative power source

If you are going to supply power to the board from a source other than certified USB outlet - please, consider to become familiar with [this information](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition.-External-power-source) first.

## Additional information on T-Motion board

1. [LilyGO&#174; product info](http://www.lilygo.cn/prod_view.aspx?Id=1254)
2. [LilyGO GitHub](https://github.com/Xinyuan-LilyGO/LilyGO-T-Motion)
3. [Schematics](https://github.com/Xinyuan-LilyGO/LilyGO-T-Beam/blob/master/schematic/T-Motion.pdf)
4. [Outdoor GNSS TTFF test video](https://drive.google.com/open?id=10u-KHQOnb3_quHc_Drc9wpnufucqOCK8)
5. [AcSiP S7xG resources](https://github.com/lyusupov/POST_S76G/wiki/AcSiP-S7xG-resources)
6. [CNXSoft article](https://www.cnx-software.com/2021/08/02/ttgo-t-motion-usb-adapter-lora-gps/)

## T-Motion of year 2021

Effective from May of year 2021 the **LilyGO** manufacturer has started to ship new revision (a.k.a. T97_V1.0 20210401) of the **T-Motion** board. 

LilyGO engineers have made few minor improvements over previous revision of the board, such as:
- RF shield ;
- RESET button.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-46.jpg)

<br>

However, the new board is no longer 'breadboard friendly':

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-44.jpg)

<br>

This T-Motion variant comes with factory made enclosure:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-47.jpg)

<br>

All the electric circuits under the shield and the pin headers mapping are the same as before.<br>
Thus, there is no need to modify a firmware binary to run onto this new design.

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-48.jpg)

<br>

You may try to use [these links](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition#required) to find a store that sells this new **T-Motion** variant.
