* [Installation](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database#database-installation)
* [Usage](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database#usage)
* [Add your device into OGN DDB](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database#add-your-device-into-ogn-ddb)

The **Badge** typically comes with no database been pre-installed.<br>
It is indicated at device boot time by the following message:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-34.jpg)

<br>

## Database installation

1. Power on the **Badge** and wait until completion of the boot sequence. Connect the device to a PC with USB cable ;

2. A pop-up message may come up to indicate that some disk needs to apply a certain format procedure. Confirm to format this 2 Mbyte storage with default FAT filesystem settings. Recommended volume name is **SOFTRF** ;

3. Create 'Aircrafts' folder on the disk ;

4. Download most recent .CDB file that contains OGN Aircrafts Data from [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) ;

**ATTENTION**: Make sure that the file you've downloaded has [valid size](http://soaringweather.no-ip.info/ADB/data/) and MD5 hash ('checksum').

<!-- **ATTENTION**: Effective from October 5th of year 2022 the SoftRF Aircrafts Data file **service is temporarily not available**. -->

5. Copy _ogn.cdb_ file into 'Aircrafts' folder. This is how the disk should look like:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-33.jpg)

6. Make safe disconnect of the **Badge** disk from the PC. Then apply power off & power on cycle. When the data is loaded properly - it is indicated by the following screen:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-35.jpg)

<br>

## Usage

Use [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) for Android to choose _'make & model'_ traffic identification method:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-36.jpg)

<br>

When an air traffic _(if registered in the OGN DDB already)_ is received by your **Badge** - the device will show some additional traffic info on the _['Text Screen'](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)_:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-37.jpg)

<br>

There are few other options of the _'ID preference'_ setting available, such as:<br>
* aircraft type
* tail/CN
* registration number

For more details, please, read [this section](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings#id-preference).

<br>

## Add your device into OGN DDB

1. Visit OGN DDB Wiki page at [this location](http://wiki.glidernet.org/ddb). Register your **Badge Edition** in the database in accordance with the instructions provided there. Use the **Badge** Device ID HEX number from the ['Status Screen'](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#status) ;

2. Wait until **3:01** or **15:01** of **UTC time** (whatever is closer). The .CDB file at [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) gets converted from data of official OGN DDB server twice a day automatically ;

3. Download the .CDB file and copy it into 'Aircrafts' folder of your **Badge** internal storage ;

**ATTENTION**: Make sure that the file you've downloaded has [valid size](http://soaringweather.no-ip.info/ADB/data/) and MD5 hash ('checksum').

<!-- **ATTENTION**: Effective from October 5th of year 2022 the SoftRF Aircrafts Data file **service is temporarily not available**. -->

4. Shut the **Badge** down, then restart. When the data gets loaded - it will identify your device as follows:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-38.jpg)

