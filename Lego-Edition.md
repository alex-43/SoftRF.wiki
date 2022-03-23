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
* [Links](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#additional-information)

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

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

### Recommended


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

## Additional information

1. [RAK11310 WisBlock LPWAN Module](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK11310/Overview/)
2. [RAK5005-O WisBlock Base Board](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK5005-O/Overview/)
3. [RAK1910 WisBlock GNSS Location Module](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK1910/Overview/)
4. [WisBlock RAKBox-B2 Enclosure](https://docs.rakwireless.com/Product-Categories/Accessories/RAKBox-B2/Overview/)
5. [RAK1921 WisBlock OLED Display](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK1921/Overview/)
6. [RAK18001 WisBlock Buzzer Module](https://docs.rakwireless.com/Product-Categories/WisBlock/RAK18001/Overview/)
