* [Settings](https://github.com/lyusupov/SoftRF/wiki/Integration-with-RTL%E2%80%90SDR-based-ADS%E2%80%90B-receivers#webui-settings)
* [Generic connection](https://github.com/lyusupov/SoftRF/wiki/Integration-with-RTL%E2%80%90SDR-based-ADS%E2%80%90B-receivers#generic-dump1090-connection)
* [Stratux](https://github.com/lyusupov/SoftRF/wiki/Integration-with-RTL%E2%80%90SDR-based-ADS%E2%80%90B-receivers#stratux) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif)

# WebUI settings

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/dump1090_settings.jpg)



# Generic Dump1090 connection

1. Connect your SoftRF unit with an USB cable to your Raspberry Pi based ADS-B receiver ;

2. Make sure that USB connection is established and **cp210x** driver has been attached:

```
    pi@raspberrypi:~ $ dmesg | grep ttyUSB
    [86899.192314] usb 1-1.5.3: cp210x converter now attached to ttyUSB0
    pi@raspberrypi:~ $
```

3. Set up connection baud rate onto 38400:

```
    pi@raspberrypi:~ $ stty -F /dev/ttyUSB0 38400
    pi@raspberrypi:~ $
```

4. Test that the SoftRF unit is feeding data of aerial traffic nearby :

```
    pi@raspberrypi:~ $ head -4 /dev/ttyUSB0
    *8ED99C19580D1157E108842F7152;
    *8ED99C19580D14B88CD1F4AF478B;
    *8ED99C19093C7139E43C797557AD;
    *8ED99C19990001067004008ACCE1;
    pi@raspberrypi:~ $
```

5. Check if **dump1090** is already up and running:

```
    pi@raspberrypi:~ $ ps -a | grep dump1090
    13892 pts/2    00:00:08 dump1090
    pi@raspberrypi:~ $
```

If not - bring up your own one:

```
    pi@raspberrypi:~ $ dump1090 --net-only --interactive
    Fri Dec 22 10:05:51 2017 UTC  dump1090-mutability  starting up.
    Net-only mode, no RTL device or file open.
```

6. Start feeding data to the **dump1090** :

```
    pi@raspberrypi:~ $ cat /dev/ttyUSB0 | nc 127.0.0.1 30001
```

7. When everything is fine your **dump1090** text UI should have a look like this:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/dump1090_TXTUI.JPG)

8. Open up a web browser and go to your Raspberry Pi's IP and port number **8080**:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/dump1090_WEBUI.JPG)

# Stratux

**UPDATE**: Effective from January 2020, [Stratux "**Europe Edition**"](https://github.com/b3nn0/stratux/releases/tag/v1.6r1-eu013) has native support for **SoftRF** [Standalone](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition), [Prime Mark II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) and [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) **Editions**. Default FLARM NMEA traffic data link is in use.

<hr>

Since Sep 12th of 2018, Stratux has [initial support for SoftRF](https://github.com/cyoung/stratux/commit/d0b447dc7a6efb2ecf30e5ffb71c0d57d3d6f387) as a companion device.<br>
Make sure you are using [most recent build of Stratux software](http://updates.stratux.me/builds/). If not - please, update.
 
1. Connect your SoftRF unit with an USB cable to your Stratux ADS-B receiver ;

2. Make use of [cp210x-program utility](https://github.com/VCTLabs/cp210x-program) and alter your SoftRF built-in USB-to-Serial converter's "Product ID" string from default value onto the custom one: <sup>1</sup>

```
    root@raspberrypi:~# cp210x-program --write-cp210x -m 10C4:EA60 --set-product-string="DIY SoftRF"
```
<sup>1</sup> - It is not recommended to alter product ID string of TTGO T-Beam board because they use OTP (“One-Time Programmable”) CP2104 chip.<br>

3. Disconnect your SoftRF from Stratux USB port, then re-connect ;
<!--
3. Create new SoftRF **udev** rule and restart **udev** service:

```
    root@raspberrypi:~# cat /etc/udev/rules.d/99-softrf.rules
    # SoftRF Standalone (NodeMCU or DoIt ESP32 devkit with CP2102 chip)
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{product}=="DIY SoftRF", SYMLINK+="softrf"
    # TTGO T-Beam (ESP32 with OTP CP2104 chip)
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{product}=="CP2104 USB to UART Bridge Controller", SYMLINK+="softrf"

    root@raspberrypi:~# /etc/init.d/udev restart
```
4. Patch or manually edit your Stratux source code to match this **diff** output:

```
    diff --git a/main/ping.go b/main/ping.go
    index 2039cfa..384898a 100644
    --- a/main/ping.go
    +++ b/main/ping.go
    @@ -40,6 +40,9 @@ func initPingSerial() bool {

            if _, err := os.Stat("/dev/ping"); err == nil {
                    device = "/dev/ping"
    +       } else if _, err := os.Stat("/dev/softrf"); err == nil {
    +               device = "/dev/softrf"
    +               baudrate = int(38400)
            } else {
                    log.Printf("No suitable Ping device found.\n")
                    return false
```
5. Re-build and re-install **/usr/bin/gen_gdl90** binary. Restart **stratux** service.
-->

4. Open up the Stratux **Settings** web page in a browser and enable **Ping ADS-B** option:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/dump1090_stratux_2.JPG)

<br>

5. Proceed into **Traffic** menu section and "Voila!":

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/dump1090_stratux_1.JPG)
