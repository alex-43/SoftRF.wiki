* [Dependencies](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#dependencies)
* [Pins mapping](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#pins-mapping)
* [Requirements](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#requirements)
* [Generic ublox 6 GPS module](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#generic-ublox-6-gps-module)
* [Quectel L80](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#quectel-l80)
* [GG-1802](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-GNSS-module#gg-1802)

# Dependencies

Firmware variant | GNSS module| Comment
---|---|---
Receiver| Not required |
UAT bridge|Highly recommended| Bridging of UAT traffic into 'legacy' radio protocol needs accurate timing and true own position data to operate properly. It will NOT function in 'legacy' option without a GNSS source.<br> OGNTP, P3I and (optional) FANET bridging should be fine without GNSS.
Solo|**Required**|

<br>

# Pins mapping

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-10.jpg)

<br>

**ATTENTION** : be aware that 'stock' **SensorTag** has 'GNSS power pin' not assigned (NC) to any power source.<br>
You need to solder a connection to the nearby **VDD** pin as shown on this picture:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-wires-1.jpg)

<br>

# Requirements

1) a GNSS module candidate has to operate from 3.0-3.3 Volts power source. Since **SensorTag** is normally battery powered and it's core CC1352 chip is able to operate down to 1.8 Volts - the GNSS can be the weakest component of the design if it requires more than 3.3 Volts to operate properly. Try to find a module that has 1.8V-3.6V supply power range ;

2) **SensorTag**'s core CC1352 MCU+Radio takes just around 12-15 mA of current at 'full power' (when not transmitting). Thus, in order to extend battery life, try to find least power consuming GNSS module possible ;

3) PPS signal output is required

# Generic ublox 6 GPS module

It is recommended to begin with very cheap (3-4 USD) 'noname NEO-6' module available at numerous online stores:

- it has appropriate pins mapping ;
- it is known to operate Ok within 3.0-3.3 Volts of power supply ;
- it takes 15-20 mA while having a fix in 'power save' mode (50+ mA in 'acquisition' mode).

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-1.jpg" height="266" width="400">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-2.jpg" height="266" width="317"></p>

It can be connected directly onto **SensorTag** pin header:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-3.jpg) 

and has a good fit together with 'stock' rubber cover:
 
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-4.jpg)

<br>

# Quectel L80

This GNSS module is based upon an MTK chipset.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-7.jpg" height="264" width="380">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-6.jpg" height="264" width="362"></p>

It needs jumper wires to connect the module to **SensorTag**:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-5.jpg)

<br>

# GG-1802

This GNSS module is based upon ublox 8 chipset.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-8.jpg" height="400" width="370">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-9.jpg" height="400" width="365"></p>



