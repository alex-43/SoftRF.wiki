
**ATTENTION** !

**Purpose of this SoftRF Edition is NOT for new users!** Instead, [Prime Mk II Edition](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) is recommended for you to start with.<br>
It has also little sense for current users of ESP- or RPi- based Editions to consider this platform as any kind of an alternative.
 
## Purpose

1) **Primary focus** of this port of SoftRF firmware onto STM32 platform - is to add support for recent AcSIP's S76G single chip LoRa tracking solution ;
2) **Secondary purpose** of this port - is to retrofit rapidly ageing [STM32 OGN tracker](http://wiki.glidernet.org/stm32-ogn-tracker)'s hardware and firmware (it has not been updated for almost a year). **This gives a chance for current users of STM32 OGN trackers** worldwide to extend service life of this hardware a little bit, then gradually transit onto leading edge SoftRF hardware solutions.

## Benefits

**In addition to** a single [**OGN T**racking radio **P**rotocol](http://wiki.glidernet.org/ogn-tracking-protocol) that comes with standard OGN tracker,<br>
SoftRF firmware gives three more options to choose from : <sup>1</sup>

&nbsp;&nbsp;&nbsp;&nbsp; **Legacy** &nbsp;&nbsp; - [Air V6](https://pastebin.com/YK2f8bfm) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **P3I** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - [PilotAware](http://www.pilotaware.com/wp-content/uploads/2017/03/Protocol.pdf) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **FANET** &nbsp;&nbsp; - [Skytraxx](https://raw.githubusercontent.com/3s1d/fanet-stm32/master/Src/fanet/radio/protocol.txt) .<br>

<sup>1</sup> - valid for RFM95W (SX1276) radio module in conjunction with native SoftRF radio driver.

And **in addition to** a single FLARM **NMEA data protocol** that comes with standard OGN tracker,<br>
SoftRF firmware provides two more:

- &nbsp; [**Garmin GDL90**](https://github.com/lyusupov/SoftRF/wiki/Garmin-GDL90-compatibility) ;<br>
- &nbsp; [**Dump1090**](https://github.com/lyusupov/SoftRF/wiki/Integration-with-RTL‐SDR-based-ADS‐B-receivers) .<br>

## Status

SoftRF/STM32 firmware operation has been validated on STM32F103C8 "**Blue Pill**" hardware platform.<br>
Pins assignment and wiring was intentionally chosen to match those of that genuine [STM32 OGN tracker](http://wiki.glidernet.org/stm32-ogn-tracker) design has.<br>

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/stm32_breadboard.jpg" height="418" width="600">


<br>


<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/stm32_ognweb_1.JPG" height="387" width="600">

<br>
<br>

### List of components supported:

Number|Component|Status|Comment
---|---|---|---
1|STM32F103C8 MCU|![](https://placehold.it/100x50/00A000/000000?text=Yes)|revision with 128Kb of flash memory only
2|GNSS module|![](https://placehold.it/100x50/00A000/000000?text=Yes)|
3|RFM95W radio|![](https://placehold.it/100x50/00A000/000000?text=Yes)|
4|RFM69W radio|![](https://placehold.it/100x50/FFFF00/000000?text=Yes)|operates through OGN driver with OGNTP protocol only
5|BMPx80 barometric sensor|![](https://placehold.it/100x50/00A000/000000?text=Yes)|
6|buzzer|![](https://placehold.it/100x50/00A000/000000?text=Yes)|
7|battery voltage meter (on PB1)|![](https://placehold.it/100x50/00A000/000000?text=Yes)|
8|0.96 OLED display|![](https://placehold.it/100x50/00A000/000000?text=Yes)|optional
9|HC-05 Bluetooth module|![](https://placehold.it/100x50/FFFF00/000000?text=Yes)|optional, output only
10|USB port|![](https://placehold.it/100x50/00A000/000000?text=Yes)|optional, Serial-over-USB mode only
11|built-in LED (on PC13)|![](https://placehold.it/100x50/00A000/000000?text=Yes)|
12|SD card adapter|![](https://placehold.it/100x50/FF0000/000000?text=No)|
13|potentiometer|![](https://placehold.it/100x50/FF0000/000000?text=No)|


<br>

## Radio

TBD

## Firmware

Use [these firmware build instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#stm32) in order to update your "**Blue Pill**"'s internal flash memory.

## Conclusion

TBD




