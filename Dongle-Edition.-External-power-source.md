
It is recommended to use these pads/pins to connect an external power source:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-29.jpg)

The **Dongle**'s operating range is:
* supply voltage should not exceed **6 Volts**
* supply voltage should not drop below **3.1 Volts**

Electric current consumption is:
* about 40-50 mA of active average
* with short peaks of up to 180 mA when the board is transmitting over RF circuit 

If you are supplying power from a battery source, you may consider to utilize onboard ADC circuit. SoftRF firmware is able to monitor supply voltage and will shut the device down if the voltage drops below a threshold level.<br>
The threshold level value is **3.2 Volts**.<br>

To activate the monitor you need to short **Vs**(5V) and **ADC** pads of the board's pin header:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-27.jpg)