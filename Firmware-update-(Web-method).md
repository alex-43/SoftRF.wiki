- [NodeMCU](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28Web-method%29#nodemcu) (ESP8266)
- [ESP32](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28Web-method%29#esp32)

# NodeMCU

1. Download **SoftRF-firmware-XXXXXX.bin** file of most recent firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/NodeMCU) ;


2. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point ;<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

3. Open up a browser then proceed to this URL: _http://192.168.1.1_ 

4. [Backup](https://github.com/lyusupov/SoftRF/wiki/Settings#backup-and-restore) your settings ;

5. Inspect your current firmware version ID. Touch "**Firmware update**" button ; 

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-7.jpg)

<br>
<br>

6. Touch "**Choose file**" button then select **SoftRF-firmware-XXXXXX.bin** file ; 

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-2.jpg)

<br>
<br>

7. Touch "**Update**" button ;

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-6.jpg)

<br>
<br>

8. Wait until progress indicator reaches 100%. Then wait 5-10 seconds more. When update is completed - the SoftRF device does typically reboot automatically ;

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-10.jpg)

<br>
<br>

9. Re-connect to the SoftRF Wi-Fi Access Point and inspect firmware version ID ;

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-8.jpg)

<br>
<br>

10. [Restore](https://github.com/lyusupov/SoftRF/wiki/Settings#backup-and-restore) your settings if necessary ;

11. If you have not succeed with this firmware update method - proceed to [
first-time firmware installation procedure](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nodemcu). 

# ESP32

1. Download **SoftRF-firmware-XXXXXX-ESP32.zip** file of most recent firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32) ;

2. Unzip the firmware file ;<br> 

3. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point ;<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

4. Open up a browser then proceed to this URL: _http://192.168.1.1_ 

5. [Backup](https://github.com/lyusupov/SoftRF/wiki/Settings#backup-and-restore) your settings ;

6. Inspect your current firmware version ID. Touch "**Firmware update**" button ; 

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-1.jpg)

<br>
<br>

7. Touch "**Choose file**" button then select **SoftRF.ino.bin** file from unzipped firmware ; 

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-2.jpg)

<br>
<br>

8. Touch "**Update**" button ;

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-3.jpg)

<br>
<br>

9. Wait until progress indicator reaches 100%, then wait more...

**ATTENTION!** On ESP32 platform the update progress indicator shows file transfer completion only. So be patient and wait 25-30 seconds more, otherwise you will likely get a dead device. 

When update is completed - the SoftRF device does typically reboot automatically.

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-9.jpg)

<br>
<br>

10. Re-connect to the SoftRF Wi-Fi Access Point and inspect firmware version ID ;

<br>
<br>
  
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-4.jpg)

<br>
<br>

11. [Restore](https://github.com/lyusupov/SoftRF/wiki/Settings#backup-and-restore) your settings if necessary ;

12. If you have not succeed with this firmware update method - proceed to [
first-time firmware installation procedure](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#esp32). 