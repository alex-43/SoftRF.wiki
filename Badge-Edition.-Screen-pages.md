* [Status](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#status)
* [Radar](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#radar)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)
* [Baro](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#baro)
* [UTC Clock](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#utc-clock)
* [G load](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#g-load)

Regardless of the screen page being selected, the **Badge Edition** does execute the same background tasks all the time.<br>
It means that, when your primary traffic display is the XCSoar or LK8000 app running on a mobile device connected to the **Badge** by Bluetooth LE - it is safe to switch the **Badge** into 'UTC clock', 'Status', 'Baro' or 'G load' screen mode and you will not loose anything this case.

## Status

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-8.jpg)

**ACFTS** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - a number of aircrafts 'in sight'<br>
**BAT** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - battery voltage<br>
**ID** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - unique device ID of this **Badge** unit<br>
**PROTOCOL** - current radio protocol in use<br>
**RX** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - radio packets received<br>
**TX** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - radio packets transmitted<br>


## Radar

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-5.jpg)

**ATTENTION**: 'Radar' screen needs for the **Badge** to get a positive 3D GNSS fix first. When the fix is not available - '**NO FIX**' message will appear on the display.

This illustration shows **one traffic** object located about **1 km left** and it is **higher** than the **Badge** carrier aircraft.

Present GNSS **CoG** is **33** degrees relative to North.

**Full scale** of the radar screen is currently set to **4 km**. Thus, the 'radar' coverage area is 2km left, 2 km right, 2 km ahead and 2 km behind - all relative to your SoftRF device location. 

**ATTENTION**: 'Radar' screen may depict less traffic objects than reported by '_Aircrafts in sight_' value when the ['**Traffic filter**'](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings#traffic-filter) setting is active.

## Text

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-6.jpg)

**ATTENTION**: 'Text' screen needs for the **Badge** to get a positive 3D GNSS fix first. When the fix is not available - '**NO FIX**' message will appear on the display.

At least one air traffic object has to be located within operating range of the device. In the case if there is no any traffic nearby - '**NO TRAFFIC**' message will appear on the display.

## Baro

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-16.jpg)

**ATTENTION**: 'Baro' page is not available when the air pressure sensor is missing.

## UTC Clock

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-7.jpg)

The **Badge** uses internal RTC component to operate the clock. The clock is powered by a separate battery and/or main 3.7V Li-Po battery.

Every time you power on the **Badge** - the device will try to sync the clock up with precise GNSS satellites time. So, if you see that the UTC time on the screen is not available or invalid - move your **Badge** into an area of good GPS/GLONASS reception, then wait for a first fix.

Small 'battery' icon in the right upper corner indicates battery charge level.

When the **Badge** has positive Bluetooth LE connection with a wireless client - the Bluetooth icon will show up near the battery one.

## G load

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-52.jpg)

**ATTENTION**:
1. 'G load' page is not available when the IMU sensor is missing ;
2. in order to use the IMU function - you need either build & install the firmware from source code by yourself or wait until next official release.


