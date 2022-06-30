
![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/WebTop-8.jpg)

<br>

* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB#bill-of-materials)
* [Links](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB#additional-information)

<br>

**WebTop USB** is a Wi-Fi Wireless Access Point add-on device, which can be used in combination with certain SoftRF Editions, such as:<br>
* [**Dongle**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ,
* [**Badge**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) ,
* [**Academy**](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition) ,
* [**Lego**](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition) ,
* [**ES**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition) .

The **WebTop USB** provides a Web interface and data transport to:
* monitor status of connected SoftRF device , and
* change settings , and
* deliver own position and air traffic data from the SoftRF device to a smartphone/tablet by UDP over Wi-Fi.

The **WebTop USB** is based upon third-party's hardware - [**LilyGO&#174; T-Dongle**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB#required) product, which is available for purchase at more or less reasonable price.<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-1.jpg)

This Espressif ESP32-S2 SoC based device contains a Type-A connector that can operate in USB-OTG mode:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-2.jpg)

<br>

There is a option to use the **T-Dongle** with a small GNSS module to feed it's NMEA data into USB port of connected SoftRF device.

<br>

![](https://user-images.githubusercontent.com/5849637/171600106-7911c66a-c9fa-440e-bad1-ca46c2b1504b.jpg)

<br>

![](https://user-images.githubusercontent.com/5849637/171600232-fb3b7dca-5e98-4c3e-ac06-38a0287f8ba5.jpg)

<br>

This is how it looks in combination with SoftRF [**ES Edition**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition):

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/ES-12.jpg)

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/WebTop-5.jpg)

## Disclaimer

The firmware for SoftRF **WebTop USB** is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of the firmware:
- will reject any hardware related claims associated with LilyGO&#174; T-Dongle board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T-Dongle in the firmware at any time.

<!-- For the time being ( June '22 ) there were **no** critical hardware issues reported for current version of the LilyGO&#174;T-Dongle board. However things my change over the time...<br> -->
If you have issues with bringing up your new LilyGO&#174; T-Dongle or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|LilyGO&#174; 4 pin cable|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-4.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DdLiquf)
2|'noname' NEO-6M GPS module|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-2.jpg" height="266" width="317">|[AliExpress](https://www.aliexpress.com/item/32647149909.html)

## Additional information

1. [LilyGO&#174; T-Dongle on GitHub](https://github.com/Xinyuan-LilyGO/T-Dongle-ESP32S2)
