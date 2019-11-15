# First-time firmware installation procedure


## S76G

1. Take STM32 USB firmware upgrade tool (DfuSeDemo) from this location: https://www.st.com/en/development-tools/stsw-stm32080.html#overview <br>

2. Download appropriate DFU variant of the SoftRF firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/STM32/S76G) 

3. Press and hold **BOOT** button on your S76G device, plug the board into your computer's USB slot, then release **BOOT** button

4. _STM Device in DFU Mode_ should appear in the list of hardware:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-7.jpg) 

<br>

5. Run **DfuSeDemo** application, _STM Device in DFU Mode_ should become selected automatically:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-9.jpg)

<br>

6. Press _Choose_ menu button, then select firmware file as follows:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-10.jpg) 

<br>

7. The file is loaded into the program's memory:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-11.jpg) 

<br>

8. Press _Upgrade_ button:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-12.jpg) 

<br>

9. Then wait for completion:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-14.jpg) 

<br>

10. Press _Leave DFU mode_ button:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-15.jpg) 

<br>

11. If the flashing procedure was successful, the S76G board should appear in the list of hardware as **COM** port:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-13.jpg) 

<br>

12. Connect to the **COM** port while using **PuTTY** utility as follows:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-16.jpg) 

<br>

13. A flow of NMEA sentences should come up:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-17.jpg) 

<br>

14. If you see the NMEA sentences - your firmware installation is done.