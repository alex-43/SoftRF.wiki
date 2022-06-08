![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-10.jpg)

<br>

The adapter is based upon third-party's hardware - [**Seeeduino XIAO**](https://github.com/lyusupov/SoftRF/wiki/USB-to-Bluetooth-adapter#bill-of-materials) board.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/XIAO-1.jpg)

Features:

* ARM Cortex M0 + CPU (SAMD21G18) 48MHz
* 256 KB Flash, 32 KB SRAM
* USB Type-C
* SPI, I2C, UART, DMA available
* coin size(20mm x 17.5mm)
* Logic level:3.3V

<br>

## Variants

"Classic" Bluetooth (with HC-05 module)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/USB-Bluetooth-1.jpg)

Bluetooth LE (with Huamao Tech HM-10 module)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/USB-Bluetooth-2.jpg)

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

4. Connect all the wires to the Bluetooth module as shown on the pictures above
5. Use appropriate USB adapters to attach the device to [**ES Edition**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition) 
6. Open up [**Avare** application](https://play.google.com/store/apps/details?id=com.ds.avare) for Android and set up a connection

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-11.jpg)

