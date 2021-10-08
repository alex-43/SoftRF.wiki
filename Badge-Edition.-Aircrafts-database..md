* [Installation](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database.#database-installation)
* [Usage](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database.#usage)

The **Badge** typically comes with no database been pre-installed.<br>
It is indicated at the device boot time with the following message:<br>

![image](https://user-images.githubusercontent.com/5849637/136579929-2f601bd8-de0a-4aa9-8306-fd26ed7aed85.png)

<br>

## Database installation

1. Power on the **Badge** and wait until completion of the boot sequence. Connect the device to a PC with USB cable ;

2. A pop-up message may come up that some DISK needs to apply format procedure. Format the small 2 Mbyte storage with default filesystem settings. Recommended volume name is **SOFTRF** ;

3. Create 'Aircrafts' folder on the disk ;

4. Download most recent .CDB file that contains OGN Aircrafts Data from [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) ;

5. Copy _ogn.cdb_ file into 'Aircrafts' folder. This is how the disk should look like:<br>

![image](https://user-images.githubusercontent.com/5849637/136578763-996bc9f1-5c68-4a98-9662-1185f58a715a.png)

6. Make safe disconnect of the **Badge** disk from the PC. Then apply power off & power on cycle. When the data is loaded properly - it is indicated by the following screen:<br>

![image](https://user-images.githubusercontent.com/5849637/136582889-7023b43f-238a-4ead-ac93-4e7f6846f5b1.png)

<br>
<br>

## Usage

Use **SoftRF Tool** for Android to choose _'make & model'_ traffic identification method:<br>

![image](https://user-images.githubusercontent.com/5849637/136583781-7a098ce2-2d3c-472d-b227-8f9233313b5f.png)

When an air traffic _(already registered in the OGN DDB)_ will be received by your **Badge**, it should indicate it on the _'Text Screen'_:<br>
 
![image](https://user-images.githubusercontent.com/5849637/136584746-423e06e7-c133-45ca-8c7b-e5e3244c59b4.png)

