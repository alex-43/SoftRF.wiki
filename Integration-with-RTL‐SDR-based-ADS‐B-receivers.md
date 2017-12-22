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
