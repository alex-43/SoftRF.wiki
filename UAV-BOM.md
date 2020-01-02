SoftRF UAV Edition has two options of MCU selection:
- ESP32 (DoIt DevKit)
- ESP8266 (NodeMCU)

and two options of RF module:

- NRF905
- [SoftRF LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module)

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/softrf-uav-internals-2.jpg)

# PCB manufacturing

You can order the PCB direct from manufacturer: <sup>1</sup>

&nbsp;&nbsp;&nbsp;&nbsp; <a href="https://PCBs.io/share/4xgbg"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a><br>

Estimated price for minimum 4 pcs of the PCB with basic international shipping included in is around 7 USD.<br>

Expect to wait:
- 1 week for panelization
- 2 weeks for fabrication 
- 1-2 weeks for delivery to your location

Alternatively you may pick [these Gerber files](https://github.com/lyusupov/ESP32-NODEMCU-ADAPTER/raw/master/gerber/ESP32-NODEMCU-ADAPTER-v1.1.zip) and order the PCB from a local manufacturer of your preference.

<sup>1</sup> - SSL Cert error warning may come up - it is known to be safely ignored<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ESP32-NODEMCU-ADAPTER-PCB.JPG)

# Bill of materials 

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|PCB|1|![](https://s3.amazonaws.com/pcbsio/svgs/e35706dacc5c602ce8189f8155dde1864330ef9521bdc46b84b4bb962c59313d/top.svg)|<a href="https://PCBs.io/share/4xgbg"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a>
2|NodeMCU DEVKIT V1.0 Amica|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/nodemcu.jpg)|[AliExpress](http://www.aliexpress.com/item/1pcs-Wireless-module-NodeMcu-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266-CP2102-with-pcb/32733851178.html)
3|NRF905 868/915 MHz|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/nrf905.jpg)|[AliExpress](http://s.click.aliexpress.com/e/OlPXU9Oo) <!-- (http://www.aliexpress.com/item/915M-wireless-module-NRF905-wireless-transceiver-module-including-the-antenna-to-provide-routine/32438352870.html) -->
4|Antenna 868 MHz G410(SMA-M)|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)
5|2x7 female header 2.54mm R/A type|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/fa2x7.jpg)|Local
6|1x40 female header 2.54mm|2|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/f1x40.jpg)|Local
7|1x40 male header 2.54mm R/A type|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ma40.jpg)|Local