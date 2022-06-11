
**ATTENTION** !

**Purpose of this SoftRF Edition is NOT for new users!** Instead, [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) or [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) Editions are recommended for you to start with.<br>
It has also a little sense for current users of ESP-, RPi-, S76G-, CC13-, ASR6x-, nRF52-, SAMD-, RP2040- or LPC43- based Editions to consider this device as any kind of an alternative.

* [Purpose](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#purpose)
* [Benefits](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#benefits)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#status)
* [Radio](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#radio)
* [Firmware](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#firmware)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#settings)
* [Epilogue](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition#epilogue)

## Purpose

1) **Primary focus** for this port of SoftRF onto STM32 platform - is to develop the firmware for recent AcSIP's S76G single chip LoRa tracking solution ;
2) **Secondary purpose** of this port - is to retrofit rapidly ageing [STM32 OGN tracker](http://wiki.glidernet.org/stm32-ogn-tracker)'s hardware and firmware (it has not been updated for more than **two years**). **This gives a chance for current users of STM32 OGN trackers** worldwide to extend service life of this hardware a little bit, then gradually transit onto leading edge SoftRF hardware solutions.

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
1|STM32F103C8 MCU|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|revision with 128Kb of flash memory only
2|GNSS module|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|
3|RFM95W radio|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|
4|RFM69W radio|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|operates through OGN driver with OGNTP protocol only
5|BMPx80 barometric sensor|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|
6|buzzer|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|test tones only
7|battery voltage meter (on PB1)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|
8|0.96 OLED display|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|optional
9|HC-05 Bluetooth module|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|optional, output only
10|USB port|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|optional, Serial-over-USB mode only
11|built-in LED (on PC13)|![](hhttps://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_yes.png)|
12|SD card adapter|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_no.png)|
13|potentiometer|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/icon_no.png)|


<br>

## Radio


Different OGN tracker designs are typically using different radio modules.<br>
Applicability of certain unit for SoftRF firmware depends on what particular radio module does it have :<br>

### RFM95W (SX1276)

**The best variant**.<br>
SoftRF firmware has built-in native driver for this RF IC.<br>
Provides access to all 4 radio protocols supported.<br>
Genuine OGN tracker firmware does also have support for this module since year 2017.<br>

### RFM69HCW (SX1231)

SoftRF firmware has limited support for this Semtech SX1231 RF IC through genuine OGN driver.<br>
However, **this module is known to be pin-to-pin compatible with RFM95W** ([full article](https://lowpowerlab.com/guide/moteino/transceivers/)) :<br>

<br>

![](https://lowpowerlab.com/wp-content/uploads/2016/09/LowPowerLab_transceivers-1.png)

<br>

This is an illustration of that compatibility -<br>
I use RFM69**HC**W been soldered on the same [SoftRF LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) PCB design, that RFM95W module uses as well :<br>
<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/stm32_rfm69.jpg">

<br>
<br>

Because of that, it is highly recommended to upgrade your OGN tracker's PCB with SX1276 radio by un-soldering an old RFM69HCW and soldering new RFM95W module.<br>
It is considered as "win-win" case, since genuine OGN tracker firmware does already have support for this new module.<br>
So if you will decide to step back - there will be no need to return RFM69HCW onto the PCB.<br>


### RFM69W (SX1231)

Cheapest one.<br>
Most widely used in a variety of different OGN tracker designs.<br>
Unlike RFM69HCW , this module is **NOT** pin-to-pin compatible with RFM95W one.<br>
In order to use it with SoftRF firmware you should uncomment these lines in [_Platform_STM32.h_](https://github.com/lyusupov/SoftRF/blob/0abe37c11d91348bff43e3084178d245cfb7c5c7/software/firmware/source/SoftRF/Platform_STM32.h#L100):

```
#define USE_OGN_RF_DRIVER
//#define WITH_RFM95
#define WITH_RFM69
//#define WITH_SX1272
//#define WITH_SI4X32
```
then [build the binary from source code](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#stm32). 

Be aware, that **OGNTP** is the only protocol available for this module and driver !<br>
To get more - think about to migrate your hardware onto RFM95W radio.<br>

## Firmware

Use [these firmware build instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#stm32) in order to update your "**Blue Pill**"'s internal flash memory.

An evaluation binary of **SoftRF** firmware for "**Blue Pill**" board is located [here](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/STM32/BluePill).

## Settings

Procedure of settings change is explained [here](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Epilogue

Once you decide to initiate upgrade of your OGN tracker onto **SoftRF** firmware, I would recommend you to:

1) At first, build the binary of **SoftRF** firmware with 'OGN radio driver' activated and flash it into your tracker.<br>
There will be no any hardware mods necessary in this case. After the update, the unit should work just fine, like it did before, but with no extra radio protocols available yet.<br>

2) if you are ready to get more and fortunate to have RFM69HCW in your tracker - upgrade the module onto RFM95W and take advantage of three more radio protocols ;

3) Want the same plus Wi-Fi and extra features ? Move toward:
* **SoftRF** [Prime Edition MkII](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) ,
* [Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ,
* [Uni Edition](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) ,
* [Mini Edition](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition) ,
* [Standalone Edition](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition) or
* [Raspberry Edition](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition).  
 
And, once again, I've created this port of **SoftRF** firmware on STM32F103C8 **not** to give you **a SOLUTION** !<br>
But to give you **a CHANCE** !<br>
You have to decide yourself - use it or loose it...<br>





