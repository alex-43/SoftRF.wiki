* [Installation](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database.#database-installation)
* [Usage](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database.#usage)
* [Add your device into OGN DDB](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database.#add-your-device-into-ogn-ddb)

The **Badge** typically comes with no database been pre-installed.<br>
It is indicated at the device boot time with the following message:<br>

![image](https://user-images.githubusercontent.com/5849637/136579929-2f601bd8-de0a-4aa9-8306-fd26ed7aed85.png)

<br>

## Database installation

1. Power on the **Badge** and wait until completion of the boot sequence. Connect the device to a PC with USB cable ;

2. A pop-up message may come up to indicate that some disk needs to apply a certain format procedure. Confirm to format this 2 Mbyte storage with default FAT filesystem settings. Recommended volume name is **SOFTRF** ;

3. Create 'Aircrafts' folder on the disk ;

4. Download most recent .CDB file that contains OGN Aircrafts Data from [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) ;

5. Copy _ogn.cdb_ file into 'Aircrafts' folder. This is how the disk should look like:<br>

![image](https://user-images.githubusercontent.com/5849637/136578763-996bc9f1-5c68-4a98-9662-1185f58a715a.png)

6. Make safe disconnect of the **Badge** disk from the PC. Then apply power off & power on cycle. When the data is loaded properly - it is indicated by the following screen:<br>

![image](https://user-images.githubusercontent.com/5849637/136582889-7023b43f-238a-4ead-ac93-4e7f6846f5b1.png)

<br>

## Usage

Use [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) for Android to choose _'make & model'_ traffic identification method:<br>

![image](https://user-images.githubusercontent.com/5849637/136583781-7a098ce2-2d3c-472d-b227-8f9233313b5f.png)

<br>

When an air traffic _(if registered in the OGN DDB already)_ is received by your **Badge** - the device will show some additional traffic info on the _['Text Screen'](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)_:<br>

<br>

![image](https://user-images.githubusercontent.com/5849637/136584746-423e06e7-c133-45ca-8c7b-e5e3244c59b4.png)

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

4. Shut the **Badge** down, then restart. When the data gets loaded - it will identify your device as follows:<br>

<br>

![image](https://user-images.githubusercontent.com/5849637/136586891-8462f9f0-c3cb-47b1-92a6-121f27d7f63c.png)

