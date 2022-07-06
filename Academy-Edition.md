
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/Lora_GPS_Shield_2.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#compatibility-1)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#settings)
* [Power supply](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#power-supply)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#enclosure)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition#additional-information)

**Academy Edition** is a variant of SoftRF technology which is recommended for use by aviation education facilities, such as Flight Academy or Akaflieg.

This SoftRF model is based upon an award-winning and world famous **Arduino** (Zero/M0) hardware platform:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/arduino_m0.jpg)

**Arduino M0** or **Zero** tech specs:<br>
- ATSAMD21G18, 32-Bit ARM Cortex M0+ MCU @ 48 Mhz
- 256 KB FLASH, 32 KB SRAM
- 3.3V operating voltage
- Arduino standard 68x53mm form factor

<br>

License free ISM band radio receive/transmit and GPS location features are provided by the **Dragino Lora/GPS** shield:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/Lora_GPS_Shield_1.jpg)

**Dragino Lora/GPS Shield** tech specs:<br>
- Semtech SX1276 Long Range Low Power RF Transceiver
- Quectel L80 (based on MT3339) GPS Receiver
- operating voltage is 3.3V, but the board inputs are 5V tolerant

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

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of SoftRF:
- will reject any hardware related claims associated with Dragino Lora/GPS Shield. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Dragino Lora/GPS in the firmware at any time.

For the time being ( December '21 ) there were no critical hardware issues reported for current version (1.3) of the Dragino Lora/GPS Shield. However things my change over the time...<br>
If you have issues with bringing up your new Lora/GPS Shield or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Wemos Arduino m0 or Zero|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/hw819.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_A3rOnm)&nbsp;[2](https://s.click.aliexpress.com/e/_9I6nr2)
2|Dragino Lora/GPS Shield v1.3 <sup>2</sup>|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/Lora_GPS_Shield_1.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_9uMy9m)&nbsp;[2](https://s.click.aliexpress.com/e/_AVJsJI)&nbsp;[3](https://s.click.aliexpress.com/e/_9h8FNA)&nbsp;[4](https://s.click.aliexpress.com/e/_AkRcYy)<br><!-- [Banggood](https://www.banggood.com/custlink/Dm3dNWsQlh)<br>i -->[Seeed Studio](https://www.seeedstudio.com/LoRa-GPS-Shield-For-Arduino-p-2802.html)
<!-- 3|Antenna <br>868 MHz <sup>2</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html) -->

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|GNSS antenna|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/gnss-antenna.jpg)|[AliExpress](http://s.click.aliexpress.com/e/cmHDmNTK)
2|TTGO 0.96" I<sup>2</sup>C OLED display|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/oled-096.jpg)|[AliExpress](https://www.aliexpress.com/item/32922106384.html)
3|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
4|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)

<br>

## Quick start

1. plug the Dragino board on top of your Arduino Zero; connect antenna to the LoRa sub-module ;
2. use an USB cable to connect the Arduino to a PC ;
3. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#samd21) to upload **SoftRF** sketch into your Arduino board

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).
<br>

## Power supply

Typical average active current value of the Arduino board with the Dragino shield while operating with SoftRF firmware is around 40-50 mA.

There are two main options of connecting the **Academy** to a power supply:
1) micro-USB port (5 Volt only), or
2) dedicated power port.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Academy-1.jpg)

The power port of the Wemos board is rated up to 24 Volt which makes it possible to connect the device direct to an aircraft's power supply source.

You may use this picture as a reference if you have plans to connect your own extensions to the **Academy Edition**:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Academy-2.jpg)

<br>

## Enclosure

One may consider to use these links to purchase or 3D print an appropriate enclosure for his/her **Academy Edition**:
1) [Google](https://www.google.com/search?q=arduino+enclosure)
2) [Amazon](https://www.amazon.com/s?k=arduino+enclosure)
3) [AliExpress](https://www.aliexpress.com/wholesale?SearchText=arduino+enclosure)
4) [Thingiverse](https://www.thingiverse.com/search?q=arduino+enclosure)

## Optional equipment

Below is an illustration of how to solder Bosch BMP280 air pressure sensor direct onto the  0.96" I<sup>2</sup>C OLED display:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-baro.jpg)

Use this pins mapping to connect the sensor and/or OLED display to the **Academy Edition** with jumper wires:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Academy-3.jpg)

<br>

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-8.jpg" width="500"><br>

<br>

## Additional information

1. [Dragino Lora/GPS Shield wiki](https://wiki.dragino.com/index.php?title=Lora/GPS_Shield)
2. [Dragino Lora/GPS Shield schematic](https://github.com/dragino/Lora/raw/master/Lora%20GPS%20Shield/mother%20board/v1.3/Lora%20GPS%20Shield%20v1.3.sch.pdf) and [GitHub page](https://github.com/dragino/Lora/tree/master/Lora%20GPS%20Shield)
3. [Arduino m0 schematic](https://www.arduino.cc/en/uploads/Main/arduino-M0-schematic.pdf)
4. [Dragino LoRa Shield range test video](https://www.youtube.com/watch?v=adhWIo-7gr4), made by Andreas Spiess ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
