* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter#quick-start)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter#wiring)
* [Web interface](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter#web-interface)


![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-3.jpg)


**SoftRF WebTop Serial** is an extremely low budget (**less than 5 USD**) Wi-Fi Wireless Access Point add-on, which is applicable for almost every of wired SoftRF Editions, such as:<br>
* [**Uni**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) ,
* [**Dongle**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ,
* [**Mini**](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition) ,
* [**Retro**](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition) ,
* and, possibly, [**Raspberry**](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition). <sup>1</sup>

<sup>1</sup> - unlike other Editions, [**Raspberry**](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition) one have no support of NMEA remote control feature at this time.

The **WebTop Serial** provides a Web interface and data transport to:
* monitor status of connected SoftRF device , and
* change settings , and
* deliver own position and air traffic data from the SoftRF device to a smartphone/tablet by UDP over Wi-Fi.

The **WebTop** is based upon a third-party's hardware - ["Serial WiFi" adapter](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial-adapter#bill-of-materials), which is available for purchase from numerous online webstores:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-4.jpg)


## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of SoftRF:
- will reject any hardware related claims associated with "Serial WiFi" adapter. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of "Serial WiFi" adapter in the firmware at any time.

If you have issues with bringing up your new "Serial WiFi" adapter or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Serial WiFi v1.0|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-4.jpg">|[AliExpress 1](http://s.click.aliexpress.com/e/_eO1s3z)&nbsp;[2](http://s.click.aliexpress.com/e/_etRHZz)&nbsp;[3](http://www.aliexpress.com/item/32420325023.html)&nbsp;[4](http://s.click.aliexpress.com/e/_eKB0Wb)&nbsp;[5](http://s.click.aliexpress.com/e/_eMF2bd)

### Recommended

In order to install the SoftRF **WebTop Serial** firmware into the "Serial WiFi adapter" at first time - you will need to utilize a USB to serial converter. 

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
2|40 pcs. female DuPont jumper wires|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/40DuPont.jpg)|[AliExpress](http://s.click.aliexpress.com/e/_eNSalD)
3|CP2102 USB 2.0 to TTL UART serial converter|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/cp2102.jpg)|[AliExpress](http://s.click.aliexpress.com/e/_etzIe7)

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/WebTop-Serial.-Quick-Start) to start operating with your delivered **WebTop Serial** Wi-Fi adapter.

## Wiring

### Dongle Edition

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-6.jpg)

## Web interface

### Status

1. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

2. Open up a browser then proceed to this URL: _http://192.168.1.1_ 

3. A page like this should come up:<br>


![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-1.jpg)

<br>

### Settings

Tap on the _Settings_ button to proceed to settings menu.<br>

Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-2.jpg)
