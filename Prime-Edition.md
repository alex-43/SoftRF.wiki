* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Prime-BOM)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/Prime-Wiring)
* [Enclosure](https://github.com/lyusupov/SoftRF/tree/master/case/v1)

Prime is considered as an entry-level hardware for beginners.

![](https://github.com/lyusupov/SoftRF/blob/master/case/v1/SoftRF-Case-v1-Exterior.jpg)

Prime Edition is normally operating as a partner of emulation software being running on a Android host.

To set this partnership up, please, switch firmware's operation into the "Bridge" mode.
 
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/firmware-settings-bridge.jpg)

## Implementation limitations

Approved configuration for the Prime:
- RF module is NRF905
- firmware mode is Bridge
- assistant software is Emulator for Android (or Raspberry)

Emulator has support for:
- "Legacy" radio protocol
- FLARM NMEA data port protocol


Since Prime has neither source of positional information nor precision timing - it is **unable** to provide such advanced features as:
- location based automatic RF band selection
- time based frequency hopping
  
