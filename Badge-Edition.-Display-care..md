## Service life

The Good Display GDEH0154D67 e-Paper panel manufacturer typically estimates the product lifetime as follows:
- minimum of 5 years or
- the times of refresh is 1,000,000.

SoftRF firmware for **Badge Edition** makes one screen refresh every 2 seconds.

Estimated refresh limit is about (1000000 / 3600) * 2 = 554 hours = 23 days.

Thus, it is generally not recommended to use the **Badge Edition** for any other long term activity except flying.

## Residual screen shade

Prolonged use _(more than 20-30 minutes)_ of the device may cause for a residual picture of most used [_'Screen Page'_](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages) to remain visible after power off.<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-41.jpg)

<br>

To get rid of the shade, we recommend to wait 1-2 hours after power off, then apply full power cycle for the **Badge Edition**. This typically helps.<br>

## Long term storage

This is a recommendation from Good Display manufacturer:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-42.jpg)

<br>

SoftRF firmware has implemented a 'screen saver' method to extend service life of the GDEH0154D67 display. <sup>1</sup> <br>

<sup>1</sup> - this feature in **NOT** included yet in the factory pre-installed 1.0-**RC9** version of the SoftRF firmware. To use this function you need either to build & install the firmware from source code by yourself or wait until next official release.

While doing **regular power off procedure**, please, **keep Touch Sensor button activated**.<br>
The **Badge** will proceed into the power off screen saver mode, as follows:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-39.jpg)

<br>

Then the screen will become clear from any black pixels:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-40.jpg)

<br>

Your **Badge Edition** e-Paper screen is now safe for the long term storage purpose.

