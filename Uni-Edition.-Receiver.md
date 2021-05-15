**UAT Receiver** makes reception and decoding of certain UAT signals, then transmits serial data frames over UART @ 2 Mbps.<br>
This data rate and format of the frames were choosen to be compatible with [Stratux UATRadio, Low Power v3](https://www.amazon.com/dp/B07JNSHCLQ/).

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/UATbridge_Stratux.JPG" height="178" width="400">

<br>
<br>

The [Stratux UATRadio, Low Power v3](https://www.amazon.com/dp/B07JNSHCLQ/) data format can de decoded by:
* SoftRF [**Standalone Edition**](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition)
* SoftRF [**Raspberry Edition**](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition)
* [**Stratux**](http://stratux.me/) itself.

For this particular use case, there are no options to choose from:

Radio|UAT|Air V6|OGNTP|P3I|FANET+
---|---|---|---|---|---
Receive|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||||
Transmit|||||

Data|Stratux|NMEA|GDL90|Dump1090
---|---|---|---|---
Input||||
Output|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||

Use of batteries is not required if you supply **Ground** and 3.3 Volts **Power** wires to **SensorTag** from an external source, such as:
- USB-Serial adapter
- SoftRF Standalone unit
- Raspberry Pi


