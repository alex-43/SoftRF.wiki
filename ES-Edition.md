
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-1.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#compatibility-1)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#ads-b-out-remark)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#use-cases)
    * [Basic](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#basic)
    * [Wireless](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#wireless)
    * [PortaPack](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#portapack)
    * [PortaPack with Wi-Fi and GNSS](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#portapack-with-wi-fi-and-gnss)
    * [PortaPack with USB-to-Bluetooth adapter](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#portapack-with-usb-to-bluetooth-adapter)
    * [Advanced](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#advanced)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#optional)
<!-- * [Quick start](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#quick-start) -->
* [Settings](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#enclosure)
* [Links](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#additional-information)

**ES Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device that receives air traffic information over worldwide-standard ADS-B 1090 MHz **E**xtended **S**quitter aviation data link.

**ATTENTION** ! **Purpose of this SoftRF Edition is NOT for new users!** Instead, [Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition),
 [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) or [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) Editions are recommended for you to begin with.<br>
**ES Edition** is for those of **current** SoftRF users who already familiar with other devices and ready to spend own time and efforts to evaluate if unique 1090ES ADS-B reception feature works appropriately for his or her needs.<br>
<br>
The **ES** is based upon third-party's hardware - [**HackRF One**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition#required) board, which is available for purchase at more or less reasonable price.<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/Hackrf_One.jpg)

# Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|<p align="center">1090&nbsp;ES<br>ADS-B</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;<sup>3</sup></p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**" and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs. No "bells and whistles" so far.<br>
<sup>2</sup> - Reception of traffic 'downlink' frames only.<br>
<sup>3</sup> - also known as "raw ADS-B"<br>

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 100 USD for the "clone" of HackRF One, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 1090 MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage. 

## Use cases

### Basic

Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#lpc4320) to install SoftRF firmware binary into your **ES Edition**.

The minimum list of hardware to start using the **ES** is:
- HackRF One ;
- USB cable ;
- 1090 MHz antenna 

Default setting is to output air traffic in GDL90 data format over USB. One can see GDL90 "Heartbeat" message on this screenshot right after completion of the boot sequence:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ES-6.png)

Be aware, that when GNSS module is not connected to HackRF One - the SoftRF is unable to supply GDL90 **OwnShip Location Report** message. Your EFB software should use some other GNSS source to locate itself.

<br>

### Wireless

When USB connection to EFB software is unwise or impossible - one can use this **LilyGO&#174; T-Dongle** as a bridge from USB into Wi-Fi:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-1.jpg)

This Espressif ESP32-S2 SoC based device contains a Type-A connector that can operate in USB-OTG mode:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-2.jpg)

When **LilyGO&#174; T-Dongle** is driven by SoftRF [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) firmware - it takes GDL90 messages from **HackRF One** over USB, then transfers the data through Wi-Fi to a connected EFB software client, such as [**Avare** application](https://play.google.com/store/apps/details?id=com.ds.avare):

<p><img src="https://user-images.githubusercontent.com/5849637/167352786-9f39ece6-aa9e-42b9-a186-7bafe30af97e.jpg" width="360">&nbsp;<img src="https://user-images.githubusercontent.com/5849637/167352840-c44c72ed-8a93-411d-a958-a62e796e40a2.jpg" width="360"></p>

<br>

### PortaPack

The **ES Edition** is able to use **PortaPack** add-on board for HackRF One to display certain information on it's TFT screen:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-1.jpg)

**PortaPack** is NOT a required component for SoftRF but it is quite useful HackRF One extension for an amateur radio operator when he or she is not flying.<br>

Specific advantages of PortaPack **H2+** over previous H1 version are:
* bigger screen
* internal **battery with USB voltage output function**
* battery charging circuitry
* internal speaker

## PortaPack with Wi-Fi and GNSS

It is sufficient to use the PortaPack H2+ built-in battery power supply circuit to drive external [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) adapter:

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/ES-12.jpg)

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-5.jpg)

<br>

## PortaPack with USB-to-Bluetooth adapter

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/ES-10.jpg)

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/ES-11.jpg)

<br>

For more details, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter).

### Advanced

One should think about to use an add-on board like this one to achieve full-featured SoftRF **ES Edition**:
 
<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-4.jpg" width="360">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-3.jpg" width="360"></p>

<br>

The add-on board occupies one of the HackRF extension ports:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-2.jpg)

<br>

GNSS module, BMP280 air pressure sensor and (optional) I<sup>2</sup>C OLED display are to be detected at boot time.<br>
To operate with FLARM NMEA over Wi-Fi or Bluetooth one should make an appropriate [settings](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) change prior to next boot.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ES-7.png)

<br>

When everything is fine - the [**WebTop Serial**](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter) interface should look as follows:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ES-8.jpg)

<br>

Now you can connect to the **ES Edition** with your favorite FLARM NMEA application, such as [**XCSoar**](https://xcsoar.org/):

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ES-9.jpg)

## Disclaimer

SoftRF firmware for ES Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with HackRF One board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of HackRF One in the firmware at any time.

For the time being ( May '22 ) there were **no** critical hardware issues reported for current version of the HackRF One board. However things my change over the time...<br>
If you have issues with bringing up your new HackRF One or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|HackRF One|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/Hackrf_One.jpg)|genuine:<br>[GREAT SCOTT GADGETS](https://greatscottgadgets.com/hackrf/one/)<br><br>clone:<br>[AliExpress 1](https://s.click.aliexpress.com/e/_AOMbXD)&nbsp;[2](https://www.aliexpress.com/item/32824172488.html)&nbsp;[3](https://www.aliexpress.com/item/32972753170.html)<br>[Banggood](https://www.banggood.com/custlink/mKDE2zmU6a)
2|Antenna <br>1090 MHz|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[AliExpress](https://www.aliexpress.com/item/1000002017540.html)

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|LilyGO&#174;<br>T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)
2|PortaPack H2+|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/PortaPack_H2.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AkvfNN)<br>[Banggood](https://www.banggood.com/custlink/v3GdkMv24e)

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
2|'noname' NEO-6M GPS module|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-2.jpg" height="266" width="317">|[AliExpress](https://www.aliexpress.com/item/32647149909.html)
3|ESP-01 module|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/esp-01.jpg)|[AliExpress](https://www.aliexpress.com/item/32693314450.html)
4|TTGO 0.96" I<sup>2</sup>C OLED display|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/oled-096.jpg)|[AliExpress](https://www.aliexpress.com/item/32922106384.html)
5|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)

<br>

<!-- ## Quick start -->

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).
<br>

## LEDs

There are three (out of six) LEDs under control by SoftRF firmware.<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-5.jpg)

<br>

Red &nbsp;&nbsp;&nbsp; LED - indicates a system error or malfunction ;<br>
Yellow LED - indicates 1090 MHz radio receive activity ;<br>
Green  LED - indicates positive USB connection with an application software.<br>

## Enclosure

One may consider to use these links to purchase or 3D print an appropriate enclosure for his/her **ES Edition**:
1) [Google](https://www.google.com/search?q=hackrf+enclosure)
2) [Amazon](https://www.amazon.com/s?k=hackrf+enclosure)
3) [AliExpress](https://www.aliexpress.com/wholesale?SearchText=hackrf+enclosure)
4) [Thingiverse](https://www.thingiverse.com/search?q=hackrf+enclosure)

## Additional information

1. [HackRF One Home Page](https://greatscottgadgets.com/hackrf/one/)
2. [HackRF One on GitHub](https://github.com/greatscottgadgets/hackrf)
3. [LilyGO&#174; T-Dongle on GitHub](https://github.com/Xinyuan-LilyGO/T-Dongle-ESP32S2)
4. [PortaPack Mayhem](https://github.com/eried/portapack-mayhem)