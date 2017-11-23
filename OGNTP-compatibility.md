# Testbed

The test unit has [SoftRF LoRa module](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module) connected.<br>
A picture of the module (purple) in comparison with NRF905 (green):<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-small.jpg)

The link partner is a very basic assembly of [DIY OGN tracker](https://github.com/glidernet/diy-tracker) (Device ID is **33484F**) :<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_DIY_OGN_tracker.jpg)

Test SoftRF unit has **F7FB35** device ID:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_OGN_3.jpg)

<br>

# Transmission 

SoftRF unit is configured as follows:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_OGN_6.jpg)

OGN tracker gives report of detected traffic with ID **F7FB35** over UART port:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_OGN_1.JPG)

When the OGN tracker is connected to XCSoar, the traffic is becoming indicated in graphics:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_OGN_2.JPG)

# Reception

SoftRF unit is configured as follows:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_OGN_4.jpg)

Then the OGN tracker (**33484F**) is displayed on the SoftRF "radar screen":<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Validation_OGN_5.jpg)

# OGN Live Tracking

On the screenshots below three different instances of SoftRF unit are involved.<br>
Each one is operating in specific compatibility mode.<br>

First one is running in "Legacy" mode:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ogn_7.JPG)

Second one is in DIY OGNTP tracker mode:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ogn_8.JPG)

And the third one is in PilotAware mode:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ogn_6.JPG)
