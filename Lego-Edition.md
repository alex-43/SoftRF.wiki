![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-11.png)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#compatibility-1)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#certificates)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#enclosure)
* [Alternative hardware option](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#alternative-hardware-option)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#optional-equipment) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#additional-information)

**Lego Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented as a set of factory made 'building blocks'.

Core of the system is WisBlock RAK11310 (MCU + LoRa 'combo') module produced by RAKwireless company.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-1.png)

The specifications:
* MCU – Raspberry Pi RP2040 dual-core Cortex-M0+ microcontroller @ 133MHz with 246 kB RAM
* LoRa connectivity
    * SX1262 LoRa transceiver
    * Worldwide frequency coverage
        * RAK11310L – EU433, CN470
        * RAK11310  – EU868, US915, AU915, KR920, AS923, IN865, RU865
* I/O ports – UART, I2C, GPIO, USB
* Debugging – Serial Wire Debug (SWD) interface
* Supply Voltage – 2.0 V ~ 3.6 V

The WisBlock RAK11310 Core sits on top of **RAK5005-O** WisBlock Base Board:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-2.png)

RAK1910 WisBlock **GNSS Location** Module is based upon ublox-7 chipset.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-5.png)

It occupies 'Sensor Slot A' of the Base:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-10.png)

There is a possibility to connect Bosch BMP280 air pressure (I<sup>2</sup>C) sensor and/or (I<sup>2</sup>C) OLED display.<br>
Use **J12** connector for this purpose.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-4-2.png)

<br>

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

It was reported by RAKwireless that the RAK11300 module's RF design is approved by appropriate government agencies.<br>
The FCC ID and CE mark are located on it's label:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-3.png)

These approvals are typically applicable for:
- land use and
- with genuine factory firmware.

For more information, please, contact to RAKwireless sales or customer service.

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of SoftRF:
- will reject any hardware related claims associated with RAKwireless WisBlock components. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of RAK WisBlock products in the firmware at any time.

For the time being ( March '22 ) there were no critical hardware issues reported for current version of the RAK11310 WisBlock Core. However things my change over the time...<br>
If you have issues with bringing up your new RAK WisBlock products or just not happy with the boards - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|RAK11310 WisBlock<br>LPWAN Module&nbsp;<sup>2</sup>|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-3.png)|[AliExpress 1](https://www.aliexpress.com/item/1005003411490536.html)
2|RAK5005-O WisBlock<br>Base Board|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-4-1.png)|[AliExpress 1](https://www.aliexpress.com/item/1005001656626828.html)
3|RAK1910 WisBlock<br>GNSS Module|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-5.png)|[AliExpress 1](https://www.aliexpress.com/item/1005001640248420.html)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|WisBlock RAKBox-B2<br>Enclosure|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-12.png)|[AliExpress 1](https://www.aliexpress.com/item/1005001656579699.html)
2|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
3|Antenna <br>868 MHz <sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
4|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
5|1x40 female header 2.54mm|2|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/f1x40.jpg)|Local

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|868 MHz SMA dipole antenna&nbsp;<sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
2|RAK1921 WisBlock<br>OLED Display|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/oled-096.jpg)|[AliExpress](https://www.aliexpress.com/item/1005001656906482.html)
3|RAK18001 WisBlock<br>Buzzer Module|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-13.png)|[AliExpress 1](https://www.aliexpress.com/item/1005002498902191.html)
4|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition.-Quick-start) to start operating with your delivered **Lego** board.

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).
<br>

<br>

## Enclosure

There are [few options of factory made enclosure](docs.rakwireless.com/Product-Categories/WisBlock/RAK11310/Overview/#product-description) that can accommodate **RAK5005-O** WisBlock Base with modules.<br>

The most advanced one is probably **RAKBox-B2** product. It has built-in solar panel and it is outdoor IP67/NEMA6 rated (weather proof).<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Lego-12.png)

<br>

## Alternative hardware option

There is also a possibility to create the **Lego Edition** from WaveShare brand 'building blocks' in combination with genuine **Raspberry Pi Pico** board:<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-6.jpg)

The required minimum of modules is:<br>

1. [**WaveShare Pico-LoRa-SX1262-868M**](https://www.aliexpress.com/item/1005003273874362.html) sub-1GHz ISM band radio daughter board

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-7.jpg)

2. [**WaveShare Pico-GPS-L76B**](https://www.aliexpress.com/item/1005002921170993.html) GNSS daughter board

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-8.jpg)

When you need an air pressure sensor (Bosch BME280), you should consider to purchase the [**WaveShare Pico Environment Sensor**](https://s.click.aliexpress.com/e/_9jpXcX) module as well:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lego-9.jpg)

However, please, be aware that:
1. we see no indication that WaveShare Pico-LoRa-SX1262-868M module is FCC/CE compliant ;
2. we don't know if any enclosure can accommodate the modules set listed above ; 
3. we do not provide SoftRF firmware binaries for this variant - you will need [to build the firmware](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#rp2040) by yourself ;
4. it is recommended to solder R20 _(0 Ohm)_ resistor ('factory' state is NC) of Pico-GPS-L76B board to provide precise pulse-per-second signal to GPIO16 of RP2040 MCU.
 
<br>

## Optional equipment

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-8.jpg" width="500"><br>

<br>

## Additional information

1. [RAK11310 WisBlock LPWAN Module](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK11310/Overview/)
2. [RAK5005-O WisBlock Base Board](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK5005-O/Overview/)
3. [RAK1910 WisBlock GNSS Location Module](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK1910/Overview/)
4. [WisBlock RAKBox-B2 Enclosure](https://docs.rakwireless.com/Product-Categories/Accessories/RAKBox-B2/Overview/)
5. [RAK1921 WisBlock OLED Display](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK1921/Overview/)
6. [RAK18001 WisBlock Buzzer Module](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK18001/Overview/)
7. [WaveShare Pico-LoRa-SX1262-868M](https://www.waveshare.com/wiki/Pico-LoRa-SX1262-868M)
8. [WaveShare Pico-GPS-L76B](https://www.waveshare.com/wiki/Pico-GPS-L76B)
9. [WaveShare Pico Environment Sensor](https://www.waveshare.com/wiki/Pico-Environment-Sensor)

