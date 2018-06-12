* [Pros](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#pros)
* [Schematics](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#schematics)
* [PCB](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#pcb-manufacturing)
* [BOM](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#bill-of-materials)
* [Errata](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#errata)

This module is designed to be pin-to-pin compatible with Nordic NRF905-based one.<br>
Physical dimensions are very close.

<!-- ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-small.jpg) -->
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-1_2-small.jpg)

# Pros:
* better link budget ;
* very flexible RF chip settings allow implementation for variety of radio protocols, such as (FSK modulated):
    * "Legacy" (FLARM AIR V6) ;
    * [P3I](https://github.com/lyusupov/SoftRF/wiki/PilotAware-compatibility) (PilotAware) ;
    * [OGNTP](https://github.com/lyusupov/SoftRF/wiki/OGNTP-compatibility) (OGN tracker)
* when Semtech's proprietary **LoRa** modulation is in use, operating range of the SoftRF is increasing up to 2-4 times **under same Tx power level**.<br>
One known good implementation of the **LoRa** modulation for aviation proximity awareness is:
    * [FANET](https://github.com/lyusupov/SoftRF/wiki/FANET-compatibility) protocol (Skytraxx)

# Schematics

![](https://github.com/lyusupov/SoftRF/blob/master/hardware/SoftRF-LoRa-schematics-rev1.2.png)

If you would like to print the schematics I would suggest to use [this PDF file](https://github.com/lyusupov/SoftRF/blob/master/hardware/SoftRF-LoRa-schematics-rev1.2.pdf). 

# PCB manufacturing

You can order the PCB direct from manufacturer: <sup>1</sup>

&nbsp;&nbsp;&nbsp;&nbsp; <!-- <a href="https://oshpark.com/shared_projects/NxDuMzwo"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a> --> <a href="https://PCBs.io/share/rYeN0"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a><br>

It should typically cost you around 3 USD for minimum 4 pcs of PCB with basic international shipping included in.

Expect to wait:
- 1 week for panelization
- 2 weeks for fabrication 
- 1-2 weeks for delivery to your location

Alternatively you may pick [these Gerber files](https://github.com/lyusupov/SoftRF/raw/master/hardware/SoftRF-LoRa-PCB-Gerber-rev1.2.zip) and order the PCB from a local manufacturer of your preference.

<sup>1</sup> - SSL Cert error warning may come up - it is known to be safely ignored

# Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|PCB|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/SoftRF-LoRa-PCB-1.2.JPG)|<!-- <a href="https://oshpark.com/shared_projects/NxDuMzwo"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a> --><a href="https://PCBs.io/share/rYeN0"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a>
2|HopeRF RFM95-868|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/rfm95-868.jpg)|[AliExpress](https://www.aliexpress.com/item/RFM95-RFM95W-868-915-RFM95-868MHz-RFM95-915MHz-LORA-SX1276-wireless-transceiver-module-Best-quality/32832739318.html)
3|Female SMA-KHD|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/sma-khd.jpg)|[AliExpress](https://www.aliexpress.com/item/10-Pcs-SMA-Female-Jack-Solder-Edge-1-6mm-Space-PCB-Mount-Straight-RF-Connector-New/32842094243.html) <!-- (https://www.aliexpress.com/item/Free-Shipping-10pcs-SMA-KE-Jack-Female-Connector-To-Edge-Mount-PCB-Board-Receptacle-Adaptor/1432181391.html) -->
4|2x7 male header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/pld14.jpg)|Local
5|Capacitor 10uF|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/decoupler.jpg)|Local
6|1x40 male header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/m40.jpg)|[AliExpress](https://www.aliexpress.com/item/10pcs-40-Pin-1x40-Single-Row-Male-2-54-Breakable-Pin-Header-Connector-Strip-for-Arduino/32806313091.html)

# Errata

## Revision 1.2
<br>
No known errors.

## Revision 1.1
This module revision has no connection between RFM95W's RESET pad and MCU.<br>
<br>
Although there were no any issues detected in operation with current SoftRF firmware, in theory this may
cause unwanted behaviour when SoftRF user switches RF protocol from any FSK-based (Legacy, PAW, OGN) onto LoRa-based (FANET) or backward.<br>
<br>
Full "power off" - "power on" cycle of the unit should help as a workaround.<br>

### Fix

Solder a wire as shown on this picture:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-1_1-errata.jpg)





