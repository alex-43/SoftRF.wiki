# Testbed

The test unit has [SoftRF LoRa module](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) connected.<br>
A picture of the module (purple) in comparison with **NRF905** (green):<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-small.jpg)

# Settings

Test SoftRF unit has **D99C19** device ID and is configured to communicate in accordance with **FANET** protocol:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebUI_FANET_settings.jpg)

# FANET link partner

One of commercial implementations for FANET protocol is Skytraxx:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Skytraxx_2_fanet.jpg)

But "behind the scenes" of the Skytraxx is that the FANET was contributed there by **Juergen Eckert**.<br>
His FANET R&D is actually open for public and located at GitHub.<br>
This is the link on FANET : https://github.com/3s1d/fanet <br>
And this is the link on FANET+ : https://github.com/3s1d/fanet-stm32 <br>

Genuine FANET hardware platform is STM32 L1/L4 MCU and Semtech SX1272 radio.<br>
Genuine FANET software platform is Arduino/Eclipse IDE.<br>

At first I've made a quick port of the FANET onto NodeMCU (ESP8266) and Semtech SX1276 radio ([SoftRF LoRa module](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module)):<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/FANET_testbed.jpg)

# FANET command line interface

Genuine FANET firmware is controlled over UART port at 115200 baud rate.<br>
Full set of commands is listed here: https://github.com/3s1d/fanet/blob/master/com/serial.h<br>
When entered instruction is invalid or empty, the CLI gives an error response:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_FANET_1.JPG)

This is explanation of four basic commands:

1. Set vendor and device IDs of a FANET unit: <br>
   Syntax: #FNA \<Vendor ID\>, \<Device ID\><br>
   
   Example:
```
       #FNA AB,CDEF
       #FNR OK
```
2. Set aircraft type and online logging flag:<br>
   Syntax: #FNC \<Aircraft type\>, \<online logging\><br>
   
   Example:
```
       #FNC 1,1
       #FNR OK
```
3. Enable or disable RF module:<br>
   Syntax: #DGP \<state\><br>
   
   Example:
```
       #DGP 1
       #DGR OK
```  
4. Set FANET state:<br>
   Syntax: #FNS \<lat\>,\<lon\>,\<alt\>,\<speed\>,\<climb\>,\<heading\>,\<turn\><br>
   
   Example:
```
       #FNS 56.0092,38.3710,430,10,3,45,7
       #FNR OK
``` 

# Transmission

As soon as FANET unit gets configured with **#FNA**, **#FNC** and **#DGP** instructions it starts to receive<br>
packets been transmitted from nearby SoftRF unit:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_FANET_2.JPG)

Reception of each packet is indicated by **#FNF** status line.<br>
You may noticed that each line contains **D9,9C19** which is ID of the transmitting SoftRF unit.

# Reception

Let's configure FANET unit with this sequence:
```
       #FNA AB,CDEF
       #FNC 1,1
       #DGP 1
``` 
Then we set state of the unit multiple times:
```
       #FNS 56.0092,38.3710,430,10,3,45,7
       #FNS 56.0092,38.3710,430,10,3,45,7
       ...
       #FNS 56.0092,38.3710,430,10,3,45,7
``` 
Each time the **#FNS** command is issued, the FANET unit is transmitting an RF packet.<br>
SoftRF unit located nearby is receiving the packets and displaying the traffic on XCSoar's "FLARM view" screen:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_FANET_3.JPG)
  

