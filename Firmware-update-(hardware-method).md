
# Disclaimer

Author of this guidance is not responsible for any hardware damage or other issues caused by improper use of the following instructions.

This example is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

# Tools

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|CH341A<br>USB programmer|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ch341a.jpg)|TBD<br>
2|SOP8 Testing Clip|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ch341a-clip.jpg)|TBD<br>


# Connections

**!!! ATTENTION !!!**

* **At first, disconnect 18650 battery from the TTGO T-Beam device !**
* You may also need (_or may not_) to press and hold **RESET button** through all the procedure steps below in order to prevent ESP32 from accessing the flash memory IC at the same time you do with your programming device

<br>
<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-7.jpg)

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-8.jpg)

# Procedure

1. Download and install [Ch341Programmer](https://www.google.com/search?q=Ch341Programmer) software

2. Install CH341A device driver, then plug the programming device into spare USB slot of your PC

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-6.jpg)

3. Execute the **CH341A Programmer** utility, then select **Winbond W25Q32FW** flash memory chip as follows

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-1.jpg)

4. Read current flash memory content. Backup it into a file

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-2.jpg)

5. Erase the flash memory chip

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-3.jpg)

6. Read target firmware from a file into the buffer. Then write the buffer into the chip.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-4.jpg)

7. Verify that flash memory content do match with buffer's one.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/BFF-5.jpg)

8. Close the software. Disconnect the programming device.
