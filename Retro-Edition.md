
**ATTENTION** !

**Purpose of this SoftRF Edition is NOT for new users!** Instead, [Prime Mk II Edition](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) is recommended for you to start with.<br>
It has also little sense for current users of ESP- or RPi- based Editions to consider this platform as any kind of an alternative.
 
## Purpose

1) **Primary focus** of this port of SoftRF firmware onto STM32 platform - is to add support for recent AcSIP's S76G single chip LoRa tracking solution ;
2) **Secondary purpose** of this port - is to retrofit rapidly ageing [STM32 OGN tracker](http://wiki.glidernet.org/stm32-ogn-tracker)'s hardware and firmware (it has not been updated for almost a year). **This gives a chance for current users of STM32 OGN trackers** worldwide to extend service life of this hardware a little bit, then gradually transit onto leading edge SoftRF hardware solutions.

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
1|STM32F103C8 MCU|Yes|revision with 128Kb of flash memory only
2|GNSS module|Yes|
3|RFM95W radio|Yes|
4|BMPx80 barometric sensor|Yes|
5|buzzer|Yes|
6|battery voltage meter (on PB1)|Yes|
7|0.96 OLED display|Yes|optional
8|HC-05 Bluetooth module|Yes|optional, output only
9|USB port|Yes|optional, Serial-over-USB mode only
10|built-in LED (on PC13)|Yes
10|SD card adapter|No|
11|potentiometer|No|
12|RFM69W radio|No|

<br>

## Radio

TBD

## Firmware

Use [these firmware build instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#stm32) in order to update your "**Blue Pill**"'s internal flash memory.

## Conclusion

TBD




