* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28hardware-method%29#disclaimer)
* [Tools](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28hardware-method%29#tools)
* [Connections](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28hardware-method%29#connections)
* [Procedure](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28hardware-method%29#procedure)

# Disclaimer

Author of this guidance is not responsible for any hardware damage or other issues caused by improper use of the following instructions.

This example is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

<br>

# Tools

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|CH341A USB programmer|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ch341a.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_Ar495f)<br>
2|SOP8 Testing Clip|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ch341a-clip.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_A6UIi5)<br>

<br>

# Connections

**!!! ATTENTION !!!**

* **At first, disconnect 18650 battery from the TTGO T-Beam device !**
* You may also need (_or may not_) to press and hold **RESET button** through all the procedure steps below in order to prevent ESP32 from accessing the flash memory IC at the same time you do with your programming device

<br>
<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-7.jpg)

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-8.jpg)

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-9.jpg)

<br>

# Procedure

1. Download and install [Ch341Programmer](https://www.google.com/search?q=Ch341Programmer) software

<br>

2. Install CH341A device driver, then plug the programming device into spare USB slot of your PC

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-6.jpg)

<br>

3. Execute the **CH341A Programmer** utility, then select **Winbond W25Q32FW** flash memory chip as follows

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-1.jpg)

<br>

4. Read current flash memory content. Backup it into a file

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-2.jpg)

<br>

5. Erase the flash memory chip

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-3.jpg)

<br>

6. Read target firmware from a file into the buffer. Then write the buffer into the chip.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-4.jpg)

<br>

7. Verify that flash memory content do match with buffer's one.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-5.jpg)

<br>

8. Close the software. Disconnect the programming device.
