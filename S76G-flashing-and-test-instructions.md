## Intro

TTGO T-watch S7xG LoRa+GNSS board comes with factory preinstalled firmware been developed by AcSiP company.<br>
Command line interface of this "stock" firmware is explained in these documents:
* [LoRa](http://community.acsip.com.tw:2882/S7xS/Documentation/S7678S_Commands_Set_Reference_K_1.6.0_v2.pdf)
* [GNSSS](https://github.com/Xinyuan-LilyGO/TTGO-T-Watch/blob/master/datasheet/S7678G_Commands_Set_Reference_1.6.5.pdf)

Native SoftRF firmware for S76G SiP is designed to replace the factory one.<br>

You can always revert your S76G chip's state back into factory configuration by re-flashing the genuine AcSiP firmware,<br>
then issuing _**sip**_ _**factory**_\__**reset**_ command.

Genuine AcSiP **v1.6.5-g9** firmware binary can be downloaded from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/STM32/S76G/factory).

## Hardware

I know about two variants of TTGO T-Watch S76xG LoRa+GNSS board hardware:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-watch-lora-1.jpg)

Flashing of SoftRF firmware into **V1.3** board is possible but tricky.<br>
Below I will assume that you have **V1.6** or later revision of the board.

## Tools

In order to flash SoftRF firmware into the S76G you will need an **ST-LINK V2** adapter, like this one:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-watch-lora-2.jpg)

… and few DuPont jumper wires.

## Flashing software

I suppose that any of STM32 firmware flashing utilities should suffice.<br>
Few of the most common options are:
* [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) for Windows ;
* [Stlink](https://github.com/texane/stlink) for Linux OS .

## SoftRF/S76G firmware binary

Releases of SoftRF firmware for S76G SiP can be downloaded from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/STM32/S76G).<br>
At this moment, only test release [SoftRF-firmware-test.bin](https://github.com/lyusupov/SoftRF/raw/master/software/firmware/binaries/STM32/S76G/SoftRF-firmware-test.bin) file is available.<br>
It's primary purpose if for LilyGO engineers to test the board before production.

## T-Watch 'UART bypass' Arduino sketch

The T-Watch S7xG LoRa+GNSS board does not have any of UART interfaces readily available for immediate connection through pads or pins.<br>
In order to go through this issue, you need to use your primary T-Watch baseboard as an adapter.<br>
Below is the **Bypass.ino** Arduino sketch source code:

```
#include <Arduino.h>
#include <Wire.h>
#include "axp20x.h"

#define SOC_GPIO_PIN_TWATCH_SEN_SDA     21
#define SOC_GPIO_PIN_TWATCH_SEN_SCL     22
#define SOC_GPIO_PIN_TWATCH_RX          34
#define SOC_GPIO_PIN_TWATCH_TX          33

AXP20X_Class axp;

void setup()
{
    Serial.begin(38400);

    Wire1.begin(SOC_GPIO_PIN_TWATCH_SEN_SDA , SOC_GPIO_PIN_TWATCH_SEN_SCL);

    axp.begin(Wire1, AXP202_SLAVE_ADDRESS);
    axp.setLDO3Mode(1);
    axp.setPowerOutPut(AXP202_LDO3, AXP202_ON); // S76G (MCU + LoRa)
    axp.setLDO4Voltage(AXP202_LDO4_1800MV);
    axp.setPowerOutPut(AXP202_LDO4, AXP202_ON); // S76G (Sony GNSS)

    Serial1.begin(38400, SERIAL_8N1, SOC_GPIO_PIN_TWATCH_RX, SOC_GPIO_PIN_TWATCH_TX);
}

void loop()
{
  while (Serial.available() > 0) {
    Serial1.write(Serial.read());
  }
  while (Serial1.available() > 0) {
    Serial.write(Serial1.read());
  }
}
```
Purpose of this sketch is to transfer serial data from S76G pins through ESP32 down to T-Watch USB-C connector and vice versa.


Build the **Bypass.ino** with Arduino/ESP32 IDE and flash it into your T-Watch.

## Diagnostic

Once you've flashed both:
* S76G board with SoftRF binary, and
* T-Watch with **Bypass.ino** sketch

connect everything up (including S76G board GNSS antenna) and plug the T-Watch into a laptop or (mini)PC with use of bundled USB-C\<-\>USB adapter.

Use a TTY terminal emulation software of your preference.<br>
Serial port settings are: **38400**, **8N1**.<br>

Below are illustrations been taken with **minicom** utility on a Raspberry Pi host.

## SoftRF/S76G boot sequence log

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-watch-lora-3.JPG)

## Radio Rx and Tx validation

Once you see the boot log, put your T-Watch in an area of good GNSS satellites reception, then wait few minutes until it will catch up the satellites.<br>

Take a spare TTGO T-Beam board with SoftRF/ESP32 firmware installed. Power it on and wait until it gets a GNSS fix.<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-watch-lora-5.jpg)

Make sure that the T-Beam operates over the (default) **OGN protocol**.

The T-Beam should indicate that number of received (Rx) packets is increasing.

Then take a look onto your (mini)PC TTY screen :

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-watch-lora-4.JPG)

You should see appearance of **$PFLAA** NMEA messages. They indicate reception of inbound radio packets from the T-Beam.<br>
As you may see on the screen above, these messages contain **88BE08** hexadecimal number, which is ID of the T-Beam pictured.
