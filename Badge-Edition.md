![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-18.jpg)

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#compatibility-1)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#required)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#enclosure)

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Comparison with [Prime Edition MkII](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-20.jpg" height="296" width="400">

## Disclaimer

SoftRF firmware for Badge Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with TTGO T-Echo board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Echo in the firmware at any time.

For the time being ( Apr'21 ) there were **no** critical hardware issues reported for current version of the T-Echo board. However things my change over the time...<br>
If you have issues with bringing up your new TTGO T-Echo or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Echo&nbsp;<sup>2</sup>|1|TBD|TBD<br> 


<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Quick-start) to start operating with your delivered **Badge** board.

## Settings

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

If you are an application developer and you think about to add the **Badge** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

## Enclosure

STL files of 3D printable enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/Badge).

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-19.jpg" height="312" width="400">

<br>
<br>
