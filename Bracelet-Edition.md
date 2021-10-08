
![](https://via.placeholder.com/800x100/FF0000/000000?text=ATTENTION)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Validation of the LilyGO&#174;TTGO T-Impulse wristband is still in progress...**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**It is NOT recommended at this time to use the information below to make your purchasing decision !**<br>
<br><br><br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#compatibility-1)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#screen-pages)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#additional-information-on-t-impulse-wristband)

**Bracelet Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight wristband form factor.

It is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Bracelet** is based upon a partner's hardware - [**LilyGO&#174;TTGO T-Impulse**](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (30+ USD).<br>

<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/Bracelet-1.jpg" width="600" height="600">

<br>
<br>

**T-Impulse** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN wristband with GNSS receiver and 9DOF sensor.<br>
<br>
The **T-Impulse** is a direct successor of [**LilyGO&#174;&nbsp;&&nbsp;SoftRF T-Motion**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) product that had entered into this market in January of 2020 and got a lot of positive user's appreciations since then.<br>
<br>
The **T-Impulse** is an example of cutting edge technology. It contains (_some of the most popular_):
* STMicroelectronics STM32L073Z Low Power MCU ;
* Semtech SX1276 Long Range Low Power RF Transceiver **with TCXO** clock source ;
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
Data&nbsp;<sup>2</sup>|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.<br>
<sup>2</sup> - the data gets delivered over USB connection only. It requires for the ["No Receive"](https://github.com/lyusupov/SoftRF/wiki/Settings#power-save) power save setting to be NOT engaged.

## Use cases

### 1) Transmitter

* In the air:

    **Aircraft**, **UAV** or **balloon** onboard location beacon.

* On the ground:

    One can use it to track an **elderly relative**, **kid**, **pet**, **alpine climber**, **vehicle** & etc. location.

Just turn your **Bracelet** on, then wait until the device will pick GNSS satellites up. It will start transmitting automatically afterwards.

By default, the **Bracelet** is configured to operate over **FANET** radio protocol. You can further select other protocol through [settings change procedure](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#settings).   

When other air traffic with the same radio protocol been enabled will fly around - the pilot will be able to see you and avoid.

You may consider to use it in conjunction with SoftRF [**Badge Edition**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg).

<br>

<img src="https://user-images.githubusercontent.com/5849637/128589692-65be8b4f-a426-43bf-af70-daf7f0acbe9b.png" width="500" height="451">

<br>

### 2) OGN network traffic source

Depending on the protocol selection and availability of proper ground stations nearby you may or may not see your active **Bracelet** device on a [Open Glider Network](http://wiki.glidernet.org/) live traffic portal(s), such as: http://glidertracker.org/

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-motion-5.jpg)

<br>

## Disclaimer

SoftRF firmware for Bracelet Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174;TTGO T-Impulse wristband. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174;TTGO T-Impulse in the firmware at any time.

<!-- For the time being ( Sep '21 ) there were **no** critical hardware issues reported for current version of the T-Impulse wristband. However things my change over the time...<br> -->
If you have issues with bringing up your new LilyGO&#174;TTGO T-Impulse or just not happy with the device - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;TTGO<br>T-Impulse&nbsp;<sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Bracelet-2.jpg)|<!-- [AliExpress](https://s.click.aliexpress.com/e/_AVK1N4) -->TBD


<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

**NOTICE**: Use comments area of your order to ask seller if they can pre-install SoftRF firmware into your T-Impulse wristband(s) before shipping.<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
2|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_2.jpg)|[AliExpress](https://www.aliexpress.com/item/32879401562.html)
3|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
4|868 MHz SMA dipole antenna&nbsp;<sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
5|micro-USB or Type-C OTG adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/musb-typec.jpg)|[AliExpress](http://s.click.aliexpress.com/e/B3mumMaM)<br>

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition.-Quick-start) to start operating with your delivered **Bracelet** device.

## Settings

<!--
[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)
-->

The **T-Impulse** wristband comes with a Type-C USB cable that is applicable to alter the device configuration.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Bracelet-2.jpg" height="453" width="600">

Procedure of settings change is explained [here](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

If you are an application developer and you think about to add the Bracelet configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

## Buttons

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Bracelet-3.jpg" height="635" width="600">

### Touch button function

When unit is **Off**:<br>
- touch and release Touch button to turn the unit **On**.

When unit is **On**:<br>
- touch and release Touch button to cycle between [screen pages](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition#screen-pages) available, or
- touch and keep holding Touch button for 2-3 seconds to turn the unit **Off**.

### Reset button function

- press and release Reset button one time to restart the SoftRF unit.

### Boot button function

- press and keep holding Reset button, then
- press and keep holding Boot button, then
- release Reset button, then
- release Boot button, to enter the device into (firmware) service mode.

## Screen pages

<img src="https://user-images.githubusercontent.com/5849637/121484632-135e5400-c9d8-11eb-80e7-fb70bc3a43e6.jpg" width="600">

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active<br>receive OFF|<p align="center">25 mA</p>
Active<br>receive ON|<p align="center">35 mA</p>
Sleep|<p align="center">0.1 mA</p> 

Operating time from a full charge depends on your actual battery capacity.<br>
T-Impulse 'stock' 250 mAh battery is confirmed to operate over 9 hours in 'active' mode.<br>

![image](https://user-images.githubusercontent.com/5849637/136512652-cfcbc9e0-001e-462c-a1ec-482381fc920c.png)

## Optional equipment
1. [**SoftRF Badge Edition**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) is a companion device for the **Bracelet**.

<br>

<img src="https://user-images.githubusercontent.com/5849637/128589692-65be8b4f-a426-43bf-af70-daf7f0acbe9b.png" width="500" height="451">

## Additional information on T-Impulse wristband

1. LilyGO&#174; T-Impulse [product support pages on GitHub](https://github.com/Xinyuan-LilyGO/LilyGo-T-Impulse)
2. [touch sensor function video](https://drive.google.com/file/d/1x43FG6ydkH6SPIshF08DeZ86DqYLWhOC/view?usp=sharing)

