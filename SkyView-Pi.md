![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-37.jpg)

<br>

## Hardware

### Single-board computer

Any of Raspberry Pi's that have 40-pin GPIO connector should suffice.<br>


<p><img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Raspberry-Pi-Zero-FL.jpg" height="278" width="350">&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/Raspberry-Pi-2-Bare-BR.jpg" height="278" width="350"></p>


## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|Waveshare 2.7 inch e-Paper HAT **B&W**&nbsp;<sup>1</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/epaper-hat.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_eL7YS1)&nbsp;[2](https://s.click.aliexpress.com/e/_eNoqu9)&nbsp;[3](https://www.aliexpress.com/item/4000451042057.html)&nbsp;[4](https://s.click.aliexpress.com/e/_eLU3UN)

<sup>1</sup> - **2-color** (black and white) version of the e-Paper HAT **is the only one supported by SkyView's firmware**.

### Recommended

**SkyView Pi** is designed to best operate together with [SoftRF Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition). 


Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;&nbsp;&&nbsp;SoftRF<br>T-Motion&nbsp;<sup>2</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-motion.jpg)|[AliExpress 1](http://s.click.aliexpress.com/e/ezmTZqhw)&nbsp;[2](https://www.aliexpress.com/item/4000571051141.html)&nbsp;[3](https://www.aliexpress.com/item/4000832674007.html)<br> 


<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

## Assembly

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-35.jpg" height="455" width="342">&nbsp;
<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-36.jpg" height="455" width="350"></p>

## Software

Although CLI application's source code for Raspberry Edition is located [at the same place](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source)<br> 
and is shared with other SkyView platforms - build instructions for the code are different.

This build has to be done on a Raspberry Pi host.<br>
A known good Raspbian OS version that fits for this purpose is "Stretch".<br>
Make sure that basic development packages (such as: binutils, g++, GNU make & etc) are installed.<br>

1. transfer full content of **SkyView** and **libraries** GitHub folders into a temporary build directory:

    [SkyView](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source/SkyView) **-->** ``<your path>``/SkyView <br>
    [libraries](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source/libraries) &nbsp;**-->** ``<your path>``/libraries <br>

2. change directory on ``<your path>``/SkyView and execute **make** as follows:<br>

```
pi@raspberrypi: $ make -f Makefile.RPi
(cd ../libraries/bcm2835/src/../ ; ./configure ; make)
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /bin/mkdir -p
checking for gawk... no

< ... skipped ... >
```

As a result of the build, **SkyView** program binary will become created:

```
pi@raspberrypi: $ ls -l SkyView
-rwxr-xr-x 1 pi pi 1119848 Apr  3 13:16 SkyView

```

<br>

## Use cases

### Example 1. Operation together with [SoftRF Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition). 


```
pi@raspberrypi $ sudo ./SkyView

SkyView-RPi FW.REV: 0.10 DEV.ID: 58E098B
Copyright (C) 2019-2020 Linar Yusupov. All rights reserved.
Intializing E-ink display module (may take up to 10 seconds)...  done.
$PFLAU,0,0,0,1,0,,0,,,,3A052D,5,0,0*7B
$PGRMZ,820,f,3*11
$GPGGA,125858.00,,,,,0,00,,,,,,,*4B
$GNGSA,A,1,,,,,,,,,,,,,,,*00
$GNRMC,125858.00,V,,,,,,,030420,,,N*65
$PFLAU,0,0,0,1,0,,0,,,,3A052D,5,0,0*7B
$PGRMZ,820,f,3*11

   < ... skipped ... >
```

### Example 2. Operation together with [SoftRF Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII).

```
pi@raspberrypi $ sudo TTYSERIAL_DEVICE_NAME=/dev/ttyUSB0 ./SkyView

SkyView-RPi FW.REV: 0.10 DEV.ID: 58E098B
Copyright (C) 2019-2020 Linar Yusupov. All rights reserved.
Intializing E-ink display module (may take up to 10 seconds)...  done.

   < ... skipped ... >
```

### Example 3. Change of radar view orientation and initial zoom level. 

```

pi@raspberrypi $ echo "{class:SKYVIEW,orientation:TRACK,zoom:LOW}" | sudo ./SkyView

SkyView-RPi FW.REV: 0.10 DEV.ID: 58E098B
Copyright (C) 2019-2020 Linar Yusupov. All rights reserved.
Intializing E-ink display module (may take up to 10 seconds)...  done.
$PFLAU,0,0,0,1,0,,0,,,,3A052D,5,0,0*7B
$PGRMZ,820,f,3*11
$GPGGA,130514.00,,,,,0,00,,,,,,,*4A
$GNGSA,A,1,,,,,,,,,,,,,,,*00
$GNRMC,130514.00,V,,,,,,,030420,,,N*64

   < ... skipped ... >
```
