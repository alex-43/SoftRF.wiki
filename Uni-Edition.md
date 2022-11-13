<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-3.jpg" height="516" width="340">

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#compatibility-1)
* [Comparison with **Prime Mark II**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#comparison-with-prime-mark-ii)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#certificates)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#ads-b-out-remark)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#use-cases)
    * [Receiver](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#receiver)
    * [Bridge](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#bridge)
    * [Solo](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#solo)
* [Hardware dependencies](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#hardware-dependencies)
* [Known limitations](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#known-limitations)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#required)
    * [GNSS](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#gnss)
    * [Battery](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#battery)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#recommended)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#wiring)
    * [Receiver](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#receiver-1)
    * [Bridge](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#bridge-1)
    * [Solo](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#solo-1)
* [Periphery connections](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#periphery-connections)
* [Firmware](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#firmware)
* [Antenna](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#antenna)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#enclosure)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#optional-equipment)

<br>

**Uni Edition** has taken it's name as an abbreviation of "_**Uni**versal Access Transceiver_" (UAT), which is one of **ADS-B** standards that operates at 978 MHz aviation radio band. Despite "transceiver" word being used in previous sentence, this particular **SoftRF** device does NOT transmit anything on the 978 MHz band _(dedicated for certified aviation equipment)_. Only receiving capabilities of the device are in use.

**ATTENTION** ! **Purpose of this SoftRF Edition is NOT for new users!** Instead, [Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition),
 [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) or [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) Editions are recommended for you to start with.<br>
**Uni Edition** is for those of **current** SoftRF users who already familiar with other devices and ready to spend own time and efforts to evaluate if unique UAT ADS-B reception feature works appropriately for his or her needs.<br>

**Uni Edition** is based on third-party's hardware - [**TI SensorTag LPSTK-CC1352R**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#bill-of-materials) development kit, which is available for direct purchase from manufacturer at more or less reasonable price - 30 USD <sub>_(plus shipping)_</sub>.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/LPSTK-CC1352R.png)

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|<p align="center">UAT&nbsp;978<br>ADS-B</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)<sup>2</sup></p>
&nbsp;|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png) <sup>3</sup></p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far ;<br>
<sup>2</sup> - [**reception**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#ads-b-out-remark) of traffic 'downlink' frames only ;<br> 
<sup>3</sup> - valid for **Uni Edition** with optional [SoftRF LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) module.<br>

## Comparison with [Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)

These are key features to distinguish **Uni** from other **SoftRF** Editions :
- UAT (ADS-B 978 MHz) reception and decoding is it's built-in functionality ;
- **TI Sensortag** is **FCC**, **CE** and **IC** certified equipment ;
- it is manufactured and distributed by world famous **Texas Instruments** brand ;
- **LPSTK-CC1352R** is a retail product that comes with a nice, factory made enclosure ;
- it is designed to be powered by hazard-free AAA battery cells ;
- easy to install or revert device firmware by means of Bluetooth LE OAD smartphone app.

However, there are few features missing, such as :
- it does not have a built-in GNSS receiver ;
- no built-in Wi-Fi nor 'classic' Bluetooth ;
- unable to operate with FANET protocol _(it uses LoRa modulation)_ 'out-of-the-box' . 

## Certificates

**TI SensorTag** has the following certificates of compliance :

* (EU) CE [Declaration of Conformity](https://www.ti.com/lit/pdf/sszqnf9)
* (US) FCC ID : [Z64-LPSTKCC1352R](https://fccid.io/Z64-LPSTKCC1352R)
* (Canada) IC  ID : 451I-LPSTKCC1352R 

It means that this device is approved by corresponding agencies for:
- land use and
- with genuine factory firmware only.

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 30 USD for the TI SensorTag, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 978 MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage. 

## Use cases

### Receiver

**UAT Receiver** makes reception of UAT signals, then transmits serial data frames over UART @ 2 Mbps.<br>
This data rate and format of the frames were choosen to be compatible with [Stratux UATRadio, Low Power v3](https://www.amazon.com/dp/B07JNSHCLQ/).

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/UATbridge_Stratux.JPG" height="178" width="400">

<br>
<br>

**Receiver** function is better explained on a [separate page](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Receiver).

### Bridge

Purpose of the **UAT bridge** is to receive ADS-B traffic information on UAT (978 MHz) aviation frequency,<br>
then to re-broadcast the data using one of supported RF ISM band protocols.<br>

**Bridge** function is better explained on a [separate page](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Bridge).

### Solo

We assume that you are already familiar with [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) and [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) Editions.<br>
In **Solo** use case the **Uni** is operating exactly the same way as other Editions do:

Radio|UAT|Air V6|OGNTP|P3I|FANET+
---|---|---|---|---|---
Receive|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)&nbsp;<sup>4</sup></p>
Transmit|<p align="center">&nbsp;</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)&nbsp;<sup>4</sup></p>

<sup>4</sup> - valid for **Uni Edition** with optional [SoftRF LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) module.<br>

<br>

Data|Stratux|NMEA|GDL90|Dump1090
---|---|---|---|---
Input||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||
Output||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://play.google.com/store/apps/details?id=com.dda.softrftool)

Procedure of settings change is [similar to that the **Dongle** has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Hardware dependencies

Firmware variant | USB to Serial adapter | GNSS module | Pressure sensor | OLED display | Wi-Fi or BT or BLE adapter
---|---|---|---|---|---
Receiver|**Required**| Not required | Not required | Not required | Not required
Bridge|Required&nbsp;<sup>5</sup>|Highly recommended&nbsp;<sup>6</sup>| Recommended | Not required | Not required
Solo|Required&nbsp;<sup>5</sup>|**Required**| Recommended | Recommended | Recommended

<sup>5</sup> - 'USB to Serial adapter' is in use by **Bridge** and **Solo** variants for the purpose of troubleshooting and settings change only ;<br>
<sup>6</sup> - bridging of UAT traffic into "Air V6" radio protocol needs accurate timing and true own position data to operate properly. It will NOT function in '"Air V6" option without a GNSS source. OGNTP, P3I and (optional) FANET bridging should be fine (in **EU** region) without GNSS.

## Known limitations

1. reception of UAT signals is currently limited to "downlink" (air-to-air) packets only. So, realtime weather and other "bells and whistles" of the UAT protocol are not available ;
2. "Stock" TI SensorTag has built-in passive HF filter to meet FCC compliance. Because of that, sensitivity @ 978 MHz is a bit reduced.

## Disclaimer

SoftRF firmware for Uni Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with TI SensorTag development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TI SensorTag in the firmware at any time.

For the time being ( July '20 ) there were **no** critical hardware issues reported for current version of the SensorTag kit. However things my change over the time...<br>
If you have issues with bringing up your new TI SensorTag or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|TI SensorTag LPSTK-CC1352R|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/LPSTK-CC1352R.png" height="218" width="300">|[TI Store](https://www.ti.com/store/ti/en/p/product/?p=LPSTK-CC1352R)<br> 
2|CP2102 USB 2.0 to TTL UART serial converter|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/cp2102.jpg)|[AliExpress](http://s.click.aliexpress.com/e/_etzIe7)

<br>

## GNSS

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|'noname' NEO-6M GPS module|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-2.jpg" height="266" width="317">|[AliExpress](https://www.aliexpress.com/item/32647149909.html)

This GNSS module is one of the most basic ones that is known to work good enough.<br>
However, you may consider to read [this guide](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module) while looking for an alternative.

<br>

## Battery

**AAA Ni-Zn** (1.6 Volts) is the only battery type applicable for **Uni Edition**.<br>
It is recommended to purchase an appropriate **Ni-Zn charger** as well.<br>

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|AAA Ni-Zn battery cell|4|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/Ni-Zn.jpg" height="189" width="317">|[AliExpress](https://s.click.aliexpress.com/e/_dUKqEoT)

<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|TTGO 0.96" I<sup>2</sup>C OLED display|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/oled-096.jpg)|[AliExpress](https://www.aliexpress.com/item/32922106384.html)
2|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
3|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)
4|Serial WiFi v1.0|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-4.jpg">|[AliExpress 1](http://s.click.aliexpress.com/e/_eO1s3z)&nbsp;[2](http://s.click.aliexpress.com/e/_etRHZz)&nbsp;[3](http://www.aliexpress.com/item/32420325023.html)&nbsp;[4](http://s.click.aliexpress.com/e/_eKB0Wb)&nbsp;[5](http://s.click.aliexpress.com/e/_eMF2bd)
5|Antenna <br>868 MHz <sup>7</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)

<sup>7</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

## Wiring

### Receiver

This use case needs no changes to be applied to the SensorTag's PCB.

### Bridge

It is recommended to solder a wire between pins **21** and **1** of SensorTag's pin header in order to supply 3.3 Volts power to a GNSS module.

### Solo  

Solder additional _power supply_ and _ground_ wires in accordance with this illustration:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-wires-1.jpg)

<br>

## Periphery connections

Type|Thumbnail|Details
---|---|---
Serial|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-serial.jpg" height="80" width="200">|[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-serial.jpg)
USB|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-cp2102.jpg" height="247" width="200">|[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-cp2102.jpg)
Bluetooth|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-bluetooth-1.jpg" height="260" width="200">|[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-bluetooth-1.jpg)
I<sup>2</sup>C|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-i2c.jpg" height="127" width="200">|[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-i2c.jpg)
OLED|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-OLED-1.jpg" height="175" width="200">|[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-OLED-1.jpg)
Sensor|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-baro.jpg" height="151" width="200">|[Full picture](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-baro.jpg)


## Firmware

Depending on your [use case](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition#use-cases), you need to choose an appropriate file from _**Receiver**_, _**Bridge**_ or _**Solo**_ SoftRF [firmware binaries](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/CC13XX/CC1352).

**SoftRF** firmware installation and update is performed by **Bluetooth Low Energy "over-air-download"** (OAD) method from a smartphone/tablet with **Simplelink SensorTag** (Android) or **TI SensorTag** (iOS) application.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-2.jpg" height="355" width="200">

<br>
<br>

For details, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures). 

## Antenna

Sensortag's 'stock' antenna is definitely NOT the best one for 868-915 MHz band:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-ant.jpg)

It is Ok to begin with but it makes sense to further transit onto a better one.<br>
Depending on your geo location and protocol preference you may think about to use a dedicated 868, 915 or 978 MHz antenna from a 
trustworthy source.

## Enclosure

TI Sensortag comes with nice molded plastic case and rubber-like dust cover :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-4.jpg" height="239" width="300">

<br>
<br>

However, if you need more space for your external hardware options - please, consider to use 3D design of 'Sleeve' extension for the SensorTag enclosure :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-3.jpg" height="387" width="300">

<br>
<br>

STL files of this enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/Uni).

## Battery life

Major power consuming component of the **Uni Edition** is a GNSS module being used.<br>
Below are measurements have been taken with ublox 8 based [GG-1802 GNSS module](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#gg-1802) :

GNSS|Not connected|Acquisition Mode|[Power Save Mode](https://github.com/lyusupov/SoftRF/wiki/Settings#power-save)
---|---|---|--- 
Avg. current|<p align="center">10-15 mA</p>|<p align="center">50-60 mA</p>|<p align="center">25-35 mA</p>

Operating time from a full charge depends on your actual battery capacity.

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) is a DIY companion device for **SoftRF Uni Edition**.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-skyview.jpg" height="296" width="344">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>
