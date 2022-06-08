![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-10.jpg)

<br>

* [Variants](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#variants)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#wiring)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#quick-start)

SoftRF **USB to Bluetooth adapter** is a low budget (**6-10 USD**) wireless add-on device, which is applicable for certain SoftRF Editions, such as:<br>
* [**Dongle**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ,
* [**Badge**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) ,
* [**Academy**](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition) ,
* [**Lego**](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition) ,
* [**ES**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition) .

The adapter is based upon third-party's hardware - [**Seeeduino XIAO**](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#bill-of-materials) board.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/XIAO-1.jpg)

Features:

* ARM Cortex M0+ CPU (SAMD21G18) 48MHz
* 256 KB Flash, 32 KB SRAM
* USB Type-C **with OTG function**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* SPI, I2C, UART, DMA available
* coin size (20mm x 17.5mm)
* Logic level: 3.3V

<br>

## Variants

"Classic" Bluetooth (with HC-05 module)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/USB-Bluetooth-1.jpg)

Bluetooth LE (with Huamao Tech HM-10 module)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/USB-Bluetooth-2.jpg)

<br>

## Wiring

XIAO|Bluetooth
---|---
GND&nbsp;<sup>1</sup>|GND
3V3|VCC
6|RX
7|TX
VCC&nbsp;<sup>1</sup>|&nbsp;

<sup>1</sup> - one must connect XIAO's VCC and GND pins to an external 5V source when connected SoftRF device do not supply power over USB port on its own.

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few month after initial production. 
 
Because of that, author of SoftRF:
- will reject any hardware related claims associated with Seeeduino XIAO kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Seeeduino XIAO product in the firmware at any time.

For the time being ( June '22 ) there were no critical hardware issues reported for current version of the Seeeduino XIAO. However things my change over the time...<br>
If you have issues with bringing up your new Seeeduino XIAO product or just not happy with the boards - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Seeeduino XIAO|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/XIAO-1.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_A8apoH)<!-- &nbsp;[2](https://www.aliexpress.com/item/32824172488.html)&nbsp;[3](https://www.aliexpress.com/item/32972753170.html) --><br>[Banggood](https://www.banggood.com/custlink/KGmyU2LVJV)
2|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)
3|HM-10 Bluetooth&nbsp;LE module|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/hm10.jpg)|TBD
4|40 pcs. female DuPont jumper wires|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/40DuPont.jpg)|[AliExpress](http://s.click.aliexpress.com/e/_eNSalD)

## Quick start

1. Download an appropriate version of "USB-Bluetooth" firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/SAMD21/USB_Bluetooth) ;
2. Power up the XIAO and apply "double RESET" procedure to enter into firmware download mode

![](https://files.seeedstudio.com/wiki/Seeeduino-XIAO/img/XIAO-reset.gif)

3. "Drag and drop" UF2 file of the firmware into **Arduino** disk in your "File Manager", similar to action shown on this picture

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-2.jpg)

4. Connect all the wires to the Bluetooth module as explained in [Wiring](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#wiring) section
5. Use appropriate USB adapters to attach the device to [**ES Edition**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition) 
6. Open up [**Avare** application](https://play.google.com/store/apps/details?id=com.ds.avare) for Android and set up a connection

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-11.jpg)

