![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-16-ePaper-vs-OLED.jpg)

* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#quick-start)
* [Firmware](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#firmware)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#buttons)
* [SD card](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#sd-card)
* [Speaker](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#speaker)
* [Serial connection wiring](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#serial-connection-wiring)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#enclosure)
* [Two seater](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#two-seater)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#battery-life)
* [Links](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ#additional-information-on-ttgo-t5s-board)

<br>

**SkyView EZ** shows traffic information provided by a **FLARM NMEA** or **Garmin GDL90** data source device.<br>

It is best suited to operate as **a companion device** for [SoftRF](https://github.com/lyusupov/SoftRF) hardware and it helps to visualize nearby traffic in a user friendly manner. It was also reported by builders that it operates with **SkyEcho**, **Stratux** and **PilotAware** as well.

Data input is accepted over:
- "classic" **serial interface** ;
- **Wi-Fi** UDP connection ;
- Bluetooth **SPP** ;
- Bluetooth **LE**
<!-- <sup>1</sup>

<sup>1</sup> - with optional HC-05 (SPP) or HM-10 (LE) module. -->
<br>

This in-flight illustration shows one traffic object 5+ km left, behind and below of SoftRF & SkyView carrier aircraft:
<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-30-distance.jpg" height="372" width="700">

<br>
<br>

The **EZ** is considered as a "quick build kit" that requires very basic skills from a builder to assemble a complete unit.<br>
 
This **SkyView**'s variant is based on third-party's hardware - [**TTGO T5S**](http://s.click.aliexpress.com/e/Zp4ygfQ) board, which is available for direct purchase from manufacturer at more or less reasonable price (30+ USD).

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ttgo-t5s-front.jpg" height="310" width="300"><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ttgo-t5s-rear.jpg" height="310" width="191"></p>

<!--

Effective from July 13th the **LilyGO** manufacturer has started to ship the **T5S** board with SkyView firmware been pre-installed **by default**.

-->

<!--
:exclamation: **NOTICE**: The manufacturer may ship you the board with outdated firmware (1.0-RC3) that have no support of **T-Beam**'s built-in GPS receiver yet :

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-5.jpg) 

<br>

In this case, follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#esp32) to update your firmware onto the most recent one.
<br>
-->

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of SkyView:
- will reject any hardware related claims associated with TTGO T5S board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T5S in the firmware at any time.

For the time being ( May '19 ) there were **no** critical hardware issues reported for current version of the T5S board. However things my change over the time...<br>
If you have issues with bringing up your new TTGO T5S or just not happy with the board - be prepared to execute your Purchase Protection plan.


## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|TTGO T5S **B&W**&nbsp;<sup>2</sup>|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ttgo-t5s-front.jpg" height="310" width="300">|[AliExpress 1](http://s.click.aliexpress.com/e/Zp4ygfQ)&nbsp;[2](http://s.click.aliexpress.com/e/RD43jx6)&nbsp;[3](https://www.aliexpress.com/store/product/TTGO-T5s-V2-1-ESP32-2-7-EPaper-Plus-Module-for-Alexa-I2S-DAC-MAX98357A-MEMS/2090076_32867880658.html)
2|62x35x6 mm<br>Li-Po battery<br>1450 mAh|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/lipo-1450.jpg" height="171" width="300">|[AliExpress 1](http://s.click.aliexpress.com/e/cL7SOKla)

<sup>2</sup> - **2-color** (black and white) version of the T5S **is the only one supported by SkyView's firmware**.

### Recommended

**SkyView EZ** uses micro SD card to:
- retrieve aircraft's information, such as: registration number, tail/CN, make and model ;
- retrieve voice traffic alert files (stored in WAV format). 

It also uses onboard I2S DAC IC to play the voice alerts. So, if you would like to use this feature - you will need to wire your TTGO T5S with 4 Ohm speaker.

<br>

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-12.jpg" height="445" width="300">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-18.jpg" height="445" width="300"></p>

<br>

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
3|micro SD card|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" height="188" width="252">|Local
4|4 Ohm speaker|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/speaker.jpg)|TBD

<br>

### Optional

When wired RS232 connection to some legacy NMEA or GDL90 equipment is necessary - one may consider to use this type of adapters.<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/max3232.jpg" height="260" width="300">

<br>
<br>

It is also worth to mention, that with use of provided connection wires, **SkyView EZ** is able to operate together with a Bluetooth module.<br>

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-14.jpg" height="564" width="400">

<br>
<br>
<br>

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
5|MAX3232 RS232<br>TTL adapter|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/max3232.jpg" height="260" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32968604067.html)
6|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/SkyView.-Quick-start) to start operating with your delivered **SkyView EZ** board.

## Firmware

Firmware binaries for the **EZ** can be downloaded from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32/SkyView).<br>
Please, read [**Release Notes**](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/ESP32/SkyView/README.md) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif) to keep track of every new update.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

## Buttons

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-19-buttons.jpg)


**MODE**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Short press and release &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - change view mode<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Long press ( >2 sec. ) and release - soft power off<br>

**UP**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Radar** view - zoom out<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Text** view &nbsp;&nbsp; - previous aircraft info <br>

**DOWN**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Radar** view - zoom in<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Text** view &nbsp;&nbsp; - next aircraft info <br>

**RESET**&nbsp;<sup>3</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/power_button.jpg)<br>

<sup>3</sup> - **T5S V2.8**: ON/OFF function is not applicable for this revision of the board;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**T5S V1.9** and **V2.1**: do not press and hold RESET button down for 2 seconds or more - ON/OFF feature will no longer function until you disconnect/reconnect battery. Watch [this video](https://www.youtube.com/watch?v=R-qp-GwPrRk) as an illustration.

<br>

## SD card

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/SkyView.-SD-card) on how to make a proper SD card for **SkyView** firmware.

<br>

## Speaker

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-21-speaker.jpg)

Use pads **1** when you need to solder or pins **2** if you want to plug. 

<br>

## Serial connection wiring

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-20-serial.jpg)

<br>

Example of connecting the **EZ** to a [**Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition): ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-24.jpg" height="607" width="600">

<br>
<br>

Associated **Dongle** pins mapping:

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-28.jpg" height="339" width="600">

<br>

## Enclosure

STL files of 3D printable enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/SkyView).

<br>

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-22-enclosure.jpg" height="230" width="332">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-25.jpg" height="230" width="170">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-24.jpg" height="230" width="167"></p>
<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-28.jpg" height="484" width="680"></p>

<br>

## Two seater

Multiple of **SkyView EZ** units can be connected to one **SoftRF** device.<br>

 ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-41-2seater.jpg)

This use case makes sense for a two seat glider.<br>
Recommended connection method is: **Wi-Fi UDP**<br>

## Battery life

Current consumption from 3.7 Volts battery:

Mode|Average current
---|--- 
Active|<p align="center">90-100 mA</p>
Sleep|<p align="center">micro SD out - 0.1 mA<br>micro SD in &nbsp;&nbsp;- 0.2 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

<!--
## Storage

Be aware that TTGO T5S board draws about 1-2 mA of battery current in **Sleep** mode.<br>
Thus, recommended 1400 mAh battery will last about 30 days until it gets fully discharged. During 'high season', do battery recharging process no later than this period will expire.<br>
When you are not going to use **SkyView EZ** for a long term - disconnect the battery from TTGO T5S board in advance.
-->

## Additional information on TTGO T5S board
1. [LilyGO&#174; product info](http://www.lilygo.cn/prod_view.aspx?Id=1148)
2. [TTGO's GitHub](https://github.com/LilyGO/TTGO-T5S-Epaper)
3. Schematics: [V2.1](https://github.com/Xinyuan-LilyGO/T5-Ink-Screen-Series/blob/master/schematic/T5_V2.1.2.pdf) and [V2.8](https://github.com/Xinyuan-LilyGO/T5-Ink-Screen-Series/blob/master/schematic/T5_v2.8_27.pdf)
4. [Dual boot](https://github.com/lyusupov/SoftRF/wiki/SkyView.-Dual-boot) and [Internet Radio](https://github.com/TioRuben/iArradio)

<img src="https://files.gitter.im/lyusupov/SoftRF/jfjh/ez-webradio.jpg" height="253" width="400">

<br>
<br>

5. [Weather Display](https://github.com/G6EJD/ESP32-e-Paper-Weather-Display)
<img src="https://github.com/G6EJD/ESP32-e-Paper-Weather-Display/raw/master/Waveshare_2_7.jpg" height="273" width="400">

<br>
<br>

6. [CALE.es](https://cale.es/) - e-Paper screen content organizer

<img src="https://user-images.githubusercontent.com/5849637/76404991-8376c800-6398-11ea-8d49-8a4d4f7b046b.png" height="250" width="400">