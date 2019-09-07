* [Hardware](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#hardware)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#bill-of-materials)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#buttons)
* [microSD card slot](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#microsd-card-slot)
* [Barometric pressure sensor](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#barometric-pressure-sensor)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#settings)
* [Credits](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder#credits)

<br>

**ATTENTION** !

---

_This **Flight Recorder** is NOT certified by IGC GFAC as an "approved" flight data logger_.<br>
_And there is no any intention to apply for the certification procedure either soon or in the future_.

---

This equipment is designed to give a simple and affordable way to record a flight:
- straight into **IGC** <sup>1</sup> data **format**, and 
- direct onto an **SD card** storage. 

<sup>1</sup> - **A** and **B** record types are the only two supported out of full [IGC FR technical specifications](http://www.ukiws.demon.co.uk/GFAC/documents/tech_spec_gnss.pdf).

Below is an illustration of how the recorded file is shown in most commonly used [**SeeYou**](https://www.naviter.com/products/seeyou/) flight analysis software:
<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-SeeYou.JPG">

## Hardware

### Variant 1. Watch.

[TTGO T-Watch](http://www.lilygo.cn/claprod_view.aspx?TypeId=21&Id=1124&FId=t28:21:28)
<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-boot.jpg" width="300" height="418">

<br>
<br>

### Variant 2. Do-It-Yourself.

If you have reasons not to buy a complete product, you may consider to build the device by yourself:
<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-DIY.jpg" width="400" height="414">

<br>
<br>
<br>

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of Flight Recorder:
- will reject any hardware related claims associated with TTGO T-Watch product. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Watch in the firmware at any time.

For the time being ( August '19 ) there were **no** critical hardware issues reported for current version of the T-Watch product. However things my change over the time...<br>
If you have issues with bringing up your new TTGO T-Watch or just not happy with the product - be prepared to execute your Purchase Protection plan.

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|TTGO T-Watch<br>**with NEO-M8N GPS** (H326)|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/t-watch-gps.jpg" width="300" height="272">|[AliExpress 1](http://s.click.aliexpress.com/e/KdVJjhL6)&nbsp;[2](https://www.aliexpress.com/item/33038999162.html)&nbsp;[3](http://s.click.aliexpress.com/e/LFKHlQVK)<br>[Banggood 1](https://www.banggood.com/custlink/3GK3LCGngb)&nbsp;**+**&nbsp;[2](https://www.banggood.com/custlink/KKGmjphDQH)

<br>

Built-in **T-Watch** battery's capacity is rated for 200 mAh only.<br>
The battery life time when **Flight Recorder** firmware is running - about 4 hours. <sup>2</sup><br>

<sup>2</sup> - valid for most recent <sub>(not released yet)</sub> firmware revision.

If you need more endurance - think about external battery or a power bank, like this one:

### Recommended
     
Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Magnetic Power Bank<br>Type-C|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/powerbank-typec.jpg" width="300" height="293">|[AliExpress 1](http://s.click.aliexpress.com/e/ODpXCWfW)&nbsp;[2](http://s.click.aliexpress.com/e/Ni6edMPe)

<br>
<br>

## Buttons

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-buttons.jpg" width="400" height="207">

<br>
<br>
<br>

**Power button function**

When unit is **Off**:<br>
 - press and release power button to turn the unit **On**.

When unit is **On**:<br>
* when backlit is **Off**:
    * press and release power button to turn backlit on 
* when backlit is **On**:
    * press and release power button for 2-3 seconds to put the unit in **Sleep mode**, or
    * press and keep holding the button for 6+ seconds to put the unit in complete **Power Off** state.


## microSD card slot

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-microSD.jpg" width="400" height="398">

<br>
<br>

## Barometric pressure sensor

The **Watch** has 4-pin connector for (optional) external BMP/BME280 I2C barometric pressure sensor:
<br>  

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-I2C.jpg" width="400" height="273">

<br>
<br>

When the sensor is detected - both pressure and GNSS altitudes will be recorded.<br>
If not - IGC **type B** records will contain GNSS altitude only.

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder.-Quick-Start) to start operating with your delivered **T-Watch**.

## Settings

To alter logger's default settings onto your own ones:
1) download [settings.py](https://raw.githubusercontent.com/lyusupov/SoftRF/master/software/firmware/source/iLogger/settings.py) file ;
2) copy the file into root directory of your SD card ;
3) edit **settings.py** file on the SD card as follows -

    Substitute:
    * 'John Doe' with 'Your Name'
    * 'Jessica Alba' with 'Your copilot's Name', if any
    * 'Duo Discus' with 'your aircraft's Model'
    * 'RF-012345' with 'your aircraft's Registration'
    * 'ZZ' with 'your aircraft's tail/CN' 
    * 'Doubleseater' with 'your aircraft's Class'

While doing these modifications, be careful and keep the syntax within the Python programming language one's.<br>
Your device will likely fail to boot properly otherwise. If this happens to you - remove **settings.py** file from SD card, then repeat the instructions from the beginning.

## Credits

Name|Subject
---|---
[Tobias Bieniek](https://github.com/Turbo87)|Python [IGC format encoder](https://github.com/Turbo87/aerofiles)
[LilyGO company](http://www.lilygo.cn/)|[TTGO T-Watch](http://www.lilygo.cn/claprod_view.aspx?TypeId=21&Id=1124&FId=t28:21:28)
[Boris Lovosevic](https://github.com/loboris)|[port of MicroPython on ESP32](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo)
[Lewis He](https://github.com/lewisxhe)|[MicroPython library for AXP202](https://github.com/lewisxhe/AXP202_PythonLibrary)


 