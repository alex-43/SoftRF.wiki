![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-37.jpg)

<br>

* [Hardware](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#hardware)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#bill-of-materials)
* [Assembly](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#assembly)
* [Software](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#software)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#use-cases)
    * [Example 1](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#example-1-operation-together-with-softrf-dongle-edition) &nbsp; Operation together with [**SoftRF Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition)
    * [Example 2](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#example-2-operation-together-with-softrf-prime-mark-ii) &nbsp; Operation together with [SoftRF Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)
    * [Example 3](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#example-3-operation-together-with-generic-serial-input-on-rpi-rxtx-gpio-pins) &nbsp; Operation together with generic serial input on RPi Rx/Tx GPIO pins
    * [Example 4](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#example-4-change-of-radar-view-orientation-and-initial-zoom-level) &nbsp; Change of radar view orientation and initial zoom level
    * [Example 5](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#example-5-auto-start-the-skyview-application-upon-power-up) &nbsp; Auto-start the SkyView application upon power up
    * [Example 6](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#example-6-display-please-wait-splash-screen-at-power-up) &nbsp;  Display PLEASE WAIT splash screen at power up
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#buttons)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#enclosure)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pi#settings)

## Purpose

**SkyView Pi** shows traffic information provided by a **FLARM NMEA** or **Garmin GDL90** data source device.<br>

It is best suited to operate as **a companion device** for [SoftRF](https://github.com/lyusupov/SoftRF) hardware and it helps to visualize nearby traffic in a user friendly manner.

Data input is accepted over:
- Serial interface ;
- USB interface.

**SkyView Pi** has a lot of similarities with [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ).
However, **these features** that available on ESP platform(s) **are NOT included into the Raspberry Pi port** :
* **WebUI**
* **Wi-Fi**
* Bluetooth

They are to be superseded by built-in Raspberry Pi operating system capabilities. There are also chances that some of them will become ported later on.

## Hardware

### Single-board computer

Any of Raspberry Pi's that have 40-pin GPIO connector should suffice.<br>


<p><img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Raspberry-Pi-Zero-FL.jpg" height="278" width="350">&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/Raspberry-Pi-2-Bare-BR.jpg" height="278" width="350"></p>

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of SkyView:
- will reject any hardware related claims associated with Waveshare 2.7 inch e-Paper HAT board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of the e-Paper HAT in the firmware at any time.

For the time being ( April '20 ) there were **no** critical hardware issues reported for current version of the HAT board. However things my change over the time...<br>
If you have issues with bringing up your new Waveshare 2.7 inch e-Paper HAT or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|Waveshare 2.7 inch e-Paper HAT **B&W**&nbsp;<sup>1</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/epaper-hat.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_eL7YS1)&nbsp;[2](https://s.click.aliexpress.com/e/_eNoqu9)&nbsp;[3](https://www.aliexpress.com/item/4000451042057.html)&nbsp;[4](https://s.click.aliexpress.com/e/_eLU3UN)

<sup>1</sup> - **2-color** (black and white) version of the e-Paper HAT **is the only one supported by SkyView software**.

### Recommended

**SkyView Pi** is designed to best operate together with [**SoftRF Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition). 


Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;&nbsp;&&nbsp;SoftRF<br>T-Motion&nbsp;<sup>2</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-motion.jpg)|[AliExpress 1](http://s.click.aliexpress.com/e/ezmTZqhw)&nbsp;[2](https://www.aliexpress.com/item/4000571051141.html)&nbsp;[3](https://www.aliexpress.com/item/4000832674007.html)<br> 


<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

## Assembly

It is not a lot to do at this point - just plug the e-Papaer display into 40 pin socket of your Raspberry Pi.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-35.jpg" height="455" width="342">&nbsp;
<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-36.jpg" height="455" width="350"></p>

Then, connect your Pi to:
* a 5V power supply unit or 'power bank' ;
* your [**SoftRF Dongle**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ;
* <sub>(optional)</sub> amplified speaker or headphones.

## Software

### Executable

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

### Data

1. Create **Aircrafts** folder in the same directory with **SkyView** executable ;

2. Download [**fln.db**](https://github.com/lyusupov/SoftRF/raw/master/software/data/Aircrafts/fln.db) , [**ogn.db**](https://github.com/lyusupov/SoftRF/raw/master/software/data/Aircrafts/ogn.db) and [**icao.db**](https://github.com/lyusupov/SoftRF/raw/master/software/data/Aircrafts/icao.db) files from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/data/Aircrafts) ;

3. Put these files into the **Aircrafts** folder ;

4. Create **Audio** folder in the same directory with **SkyView** executable ;

5. Download [this ZIP file](https://github.com/lyusupov/SoftRF/raw/master/software/data/Audio/google_speech_voices.zip) from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/data/Audio) ;

6. Extract files from the ZIP archive into the **Audio** folder .

<br>

Final structure of your **SkyView** folder should look like this:<br>

```
pi@raspberrypi: $ ls -la
total 2264
drwxr-xr-x 1 pi pi      60 Apr  3 12:55 .
drwxrwxrwt 1 pi pi      60 Apr  3 12:55 ..
drwxr-xr-x 1 pi pi     100 Apr  3 12:55 Aircrafts
drwxr-xr-x 1 pi pi    4096 Apr  2 14:33 Audio
-rwxr-xr-x 1 pi pi 1119848 Apr  3 13:16 SkyView
```

<br>

## Use cases

I suppose here that a reader is already familiar with [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) operation. If not - please, read [**Quick Start**](https://github.com/lyusupov/SoftRF/wiki/SkyView.-Quick-start) instructions of the **EZ** first. **Pi** variant is in general operates very similar to the **EZ** one.

However, **SkyView** software for the Pi - is an application, not a firmware. So the application execution procedure is just a little bit different: 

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
### Example 3. Operation together with generic serial input on RPi Rx/Tx GPIO pins.

```
pi@raspberrypi $ sudo TTYSERIAL_DEVICE_NAME=/dev/ttyAMA0 ./SkyView

SkyView-RPi FW.REV: 0.10 DEV.ID: 58E098B
Copyright (C) 2019-2020 Linar Yusupov. All rights reserved.
Intializing E-ink display module (may take up to 10 seconds)...  done.

   < ... skipped ... >
```

### Example 4. Change of radar view orientation and initial zoom level.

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

### Example 5. Auto-start the SkyView application upon power up.

/etc/inittab :
```
   < ... skipped ... >

#1:2345:respawn:/sbin/getty --noclear 38400 tty1
1:2345:respawn:/bin/login -f pi tty1 </dev/tty1 >/dev/tty1 2>&1

   < ... skipped ... >
```

/home/pi/.profile :
```
   < ... skipped ... >

MYTTY=`tty`
if [ "$MYTTY" = "/dev/tty1" ]; then
        amixer cset numid=3 1
        sleep 1
#       amixer sset PCM,0 60%
#       sleep 1

        cd /home/pi/SkyView;
        sudo ./SkyView >/dev/null 2>&1
        sleep 1
        sudo shutdown -h now
fi

   < ... skipped ... >
```

### Example 6. Display PLEASE WAIT splash screen at power up.

/etc/init.d/asplashscreen :
```
#! /bin/sh
### BEGIN INIT INFO
# Provides:          asplashscreen
# Required-Start:
# Required-Stop:
# Should-Start:
# Default-Start:     S
# Default-Stop:
# Short-Description: Show custom splashscreen
# Description:       Show custom splashscreen
### END INIT INFO

do_start () {
    if [ -x /home/pi/SkyView/SkyView ]; then
       sudo /home/pi/SkyView/SkyView -b >/dev/null 2>&1 &
    fi
    exit 0
}

case "$1" in
  start|"")
    do_start
    ;;
  restart|reload|force-reload)
    echo "Error: argument '$1' not supported" >&2
    exit 3
    ;;
  stop)
    # No-op
    ;;
  status)
    exit 0
    ;;
  *)
    echo "Usage: asplashscreen [start|stop]" >&2
    exit 3
    ;;
esac

```

symlink :
```
pi@raspberrypi ~ $ ls -l /etc/rcS.d/S01asplashscreen
lrwxrwxrwx 1 root root 23 May  9  2015 /etc/rcS.d/S01asplashscreen -> ../init.d/asplashscreen
pi@raspberrypi ~ $
```

## Buttons

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-38-buttons.jpg)


**MODE**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Short press and release &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - change view mode<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Long press ( >2 sec. ) and release - soft power off<br>

**LEFT**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Radar** view - zoom out<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Text** view &nbsp;&nbsp; - previous aircraft info <br>

**RIGHT**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Radar** view - zoom in<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Text** view &nbsp;&nbsp; - next aircraft info <br>

**RESVD**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reserved for UI of settings menu. If you an application developer - you may think about to [CONTRIBUTE](https://github.com/lyusupov/SoftRF/blob/master/CONTRIBUTING.md) this feature into the project.<br>
<br>

## Enclosure

Decision was not to create a unique 3D design of enclosure for **SkyView Pi** purpose because there are plenty of **Raspberry Pi** and **Waveshare** cases on [Thingiverse](https://www.thingiverse.com/). Use [Raspberry Pi](https://www.thingiverse.com/search?q=Raspberry+Pi&type=things&sort=relevant) and [Waveshare epaper](https://www.thingiverse.com/search?q=Waveshare+epaper&type=things&sort=relevant) keywords for your search requests.

This is just [one example](https://www.thingiverse.com/thing:3942216) of such public design:

![](https://cdn.thingiverse.com/assets/d1/66/08/7d/4a/featured_preview_Pwnagotchi_w_WaveShare_2.7_-_1.jpg)


## Settings

Settings are explained on [this page](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

**SkyView Pi** specific JSON keywords are listed in this table:

1|2|3|4
---|---|---|---
class|SKYVIEW|adapter|HAT27
 | | | | |
&nbsp; | &nbsp; |connection|SERIAL
 | | | | |
&nbsp; | &nbsp; |baudrate|4800
&nbsp; | &nbsp; | |9600
&nbsp; | &nbsp; | |19200
&nbsp; | &nbsp; | |38400
&nbsp; | &nbsp; | |57600
&nbsp; | &nbsp; | |115200
&nbsp; | &nbsp; | |2000000
 | | | | |
&nbsp; | &nbsp; |protocol|NMEA
&nbsp; | &nbsp; | |GDL90
 | | | | |
&nbsp; | &nbsp; |orientation|NORTH
&nbsp; | &nbsp; | |TRACK
 | | | | |
&nbsp; | &nbsp; |units|METRIC
&nbsp; | &nbsp; | |IMPERIAL
&nbsp; | &nbsp; | |MIXED
 | | | | |
&nbsp; | &nbsp; |vmode|RADAR
&nbsp; | &nbsp; | |TEXT
 | | | | |
&nbsp; | &nbsp; |zoom|LOWEST
&nbsp; | &nbsp; | |LOW
&nbsp; | &nbsp; | |MEDIUM
&nbsp; | &nbsp; | |HIGH
 | | | | |
&nbsp; | &nbsp; |adb|NONE
&nbsp; | &nbsp; | |AUTO
&nbsp; | &nbsp; | |FLN
&nbsp; | &nbsp; | |OGN
&nbsp; | &nbsp; | |ICAO
 | | | | |
&nbsp; | &nbsp; |idpref|REG
&nbsp; | &nbsp; | |TAIL
&nbsp; | &nbsp; | |MAM
 | | | | |
&nbsp; | &nbsp; |voice|OFF
&nbsp; | &nbsp; | |VOICE1
&nbsp; | &nbsp; | |VOICE2
&nbsp; | &nbsp; | |VOICE3
 | | | | |
&nbsp; | &nbsp; |aghost|OFF
&nbsp; | &nbsp; | |AUTO
&nbsp; | &nbsp; | |2MIN
&nbsp; | &nbsp; | |5MIN
&nbsp; | &nbsp; | |10MIN
 | | | | |
&nbsp; | &nbsp; |filter|OFF
&nbsp; | &nbsp; | |500M

