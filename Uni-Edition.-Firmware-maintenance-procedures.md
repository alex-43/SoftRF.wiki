* [Initial installation](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures#initial-installation)
* [Revert back to factory firmware](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures#revert-back-to-factory-firmware)
* [Update](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures#update)
* [Alternative application](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures#alternative-application)

# Initial installation

1. Install [**Simplelink SensorTag**](https://play.google.com/store/apps/details?id=com.ti.ble.sensortag) (Android) or [**TI SensorTag**](https://apps.apple.com/app/ti-sensortag/id552918064) (iOS) application on your smartphone/tablet ;

2. Download appropriate **OAD** binary of the SoftRF firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/CC13XX/CC1352) ;

3. Turn on power of your **SensorTag** and make sure that it's LED is flashing in blue color :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-LED-blue.jpg" height="218" width="300">

<br>
<br>

4. Launch your **Simplelink** app. It should be able to scan BLE devices in the vicinity and detect your **SensorTag** as '_Multi-Sensor_' :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-1.jpg" height="710" width="400">

<br>
<br>

5. Tap on the '**Multi-Sensor**' icon to proceed into this device menu. Select '**TI OAD Service**' menu option :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-2.jpg" height="710" width="400">

<br>
<br>

6. Tap onto '**SELECT CUSTOM FW**' button :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-3.jpg" height="710" width="400">

<br>
<br>

7. A pop-up message should come up. Tap onto '**OK**' , then select downloaded (on Step 2) **SoftRF** firmware binary file from your smartphone/tablet filesystem :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-4.jpg" height="710" width="400">

<br>
<br>

8. A progress indicator should come up next :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-5.jpg" height="710" width="400">

<br>
<br>

9. Upon reaching 100% value the smartphone/tablet should self-disconnect from the **SensorTag** :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-6.jpg" height="710" width="400">

<br>
<br>

10. and indicate successfull completion of the procedure :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-7.jpg" height="710" width="400">

<br>
<br>

11. The **SensorTag** will restart by itself. When **SoftRF** firmware is properly installed - the device power-up LED color should change on green :

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-LED-green.jpg" height="216" width="300">

<br>
<br>

# Revert back to factory firmware

1. Turn on power of your **SensorTag** and make sure that it's LED color is constant green ( _this indicates that **SoftRF** firmware is up and running_ ) :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-LED-green.jpg" height="216" width="300">

<br>
<br>

2. Turn power off. Press and hold left button.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-button-left.jpg" height="568" width="600">

<br>
<br>


3. Turn power on again. The LED should become **alternating red, green, blue** :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-LED-rgb.jpg" height="221" width="300">

<br>
<br>

4. Keep holding left button for more than 5 seconds until the LED will turn off by itself. Then cycle power with the switch. Flashing blue LED will indicate that **SensorTag** factory firmware has become restored :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-LED-blue.jpg" height="218" width="300">

<br>
<br>

# Update

1. At first, revert the **Sensortag** to the factory state by following [these instructions](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures#revert-back-to-factory-firmware)

2. Then install new firmware by following [these instructions](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition.-Firmware-maintenance-procedures#initial-installation)

# Alternative application

If you have not succeed with **Simplelink SensorTag** app - you may try [**OAD upgrader for TI BLE device**](https://play.google.com/store/apps/details?id=com.brainsystems.OADUpgrade) as an alternative.

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-fw-8.jpg)

