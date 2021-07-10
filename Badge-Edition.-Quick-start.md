* [General operations](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Quick-start#general-operations)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Quick-start#bluetooth-le)

## General operations

1. Download firmware binaries into your **Badge Edition**. Follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840). <sup>1</sup>

    <sup>1</sup> - this operation is typically not required when the **T-Echo** board comes with factory pre-installed SoftRF firmware.<br>

2. Turn on power of your SoftRF unit. A boot logo like this one should come up:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-3.jpg)

<br>

3. The sequence will proceed through **P**ower-**o**n **S**elf **T**est operation:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-4.jpg)

<br>

4. **Status** screen will follow up next:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-8.jpg)

<br>

5. Move your **Badge** into an area of good GPS/GLONASS reception and wait until it will pick satellites up.

6. Use **Mode** button to switch between **Radar**, **Text**, **Baro** and **UTC Clock** screens

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-16.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-7.jpg)
:---:|:---:|:---:|:---:

<br>

7. Press and hold **Mode** button for longer than 2 seconds to turn the **Badge** off.

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-9.jpg)

<br>

## Bluetooth LE

1. Install [XCSoar app](https://play.google.com/store/apps/details?id=org.xcsoar) from Google Play.<br>

2. Open the **XCSoar** app in **Fly** mode. Double tap the screen then select **Config**:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p3.jpg)

<br>
<br>

3 Select **Devices**:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p4.jpg)

<br>
<br>

4. Push **Edit** button then configure the device as follows:

<br>
<br>

![Full picture](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-10.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-11.jpg)
:---:|:---:

<br>
<br>

5. Use **Monitor** button to inspect appropriate NMEA data flow

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-12.jpg)

<br>
<br>

6. Return all the way back to **XCSoar** main screen:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p7.jpg)

<br>
<br>

7. Swipe three times to the left to reach **Radar View**. When any other traffic <sup>(another **SoftRF** unit or **OGN Tracker**)</sup> is around - you should see it on this screen:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-13.jpg)

<br>
<br>
