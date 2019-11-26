1. Plug your **LilyGO&#174; & SoftRF T-Motion** dongle into USB slot of a Windows PC/tablet.<br>
    The board should appear in the list of hardware as a **COM** port:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-13.jpg) 

<br>

2. Connect to the **COM** port while using **PuTTY** utility as follows:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-16.jpg) 

<br>

3. Skip boot-time diagnostic messages and wait for a flow of NMEA sentences to come up:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-18.jpg) 

<br>

4. Open up a browser and follow [this URL](http://soaringweather.no-ip.info/SoftRF/settings.html) to access _**SoftRF on-line settings tool**_.<br>

5. Select your desired SoftRF unit settings.<br>
    The settings are explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Settings) in details.<br>
    _In the example below, default **OGNTP** radio protocol setting is changed onto **Legacy**_.<br> 

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-19.jpg) 

<br>

6. While using your pointing device (mouse, touchpad, etc), select an automatically generated "**NMEA control sentence**" line and do "**Copy**".<br>
    Make sure that you've copied the sentence in full, because trailing invisible "Carriage Return" and "Line Feed" symbols does matter.<br>

7. Switch onto your **PuTTY** window and do "**Paste**".<br>
    You should see that your settings has become applied and restart is initiated:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-20.jpg) 

<br>

8. Your device is ready to go. Plug it out and use for intended purpose.<br>
