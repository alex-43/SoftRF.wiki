### Mode

&nbsp;&nbsp;&nbsp;&nbsp; **Normal** - Regular operation. GNSS module is in use as a source of positional information ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bridge** &nbsp; - Raw data packets forwarding to and from a Wi-Fi client's application (Emulator) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **UAV** &nbsp;&nbsp;&nbsp;&nbsp; - for use with MAVLINK 1.0 compatible autopilot .<br>

### Protocol <sup>1</sup>

&nbsp;&nbsp;&nbsp;&nbsp; **Legacy** - [Air V6](https://pastebin.com/YK2f8bfm) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **OGNTP** - [**OGN T**racking **P**rotocol](http://wiki.glidernet.org/ogn-tracking-protocol) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **P3I** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - [PilotAware](http://www.pilotaware.com/wp-content/uploads/2017/03/Protocol.pdf) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **FANET** - [Skytraxx](https://raw.githubusercontent.com/3s1d/fanet-stm32/master/Src/fanet/radio/protocol.txt) (and AirWhere).<br>

<sup>1</sup> - available with SX1276 (SoftRF LoRa) radio only ;

### Region

&nbsp;&nbsp;&nbsp;&nbsp; **AUTO** - Auto-select regional RF ISM band settings based on your GNSS location ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **EU** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Europe (and United Kingdom), 868.2 MHz band. Applicable for: **V6**, **OGNTP**, **FANET** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **RU** &nbsp;&nbsp;&nbsp;&nbsp; - Russia, 868.8 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **CN** &nbsp;&nbsp;&nbsp;&nbsp; - China, 470 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **US/CA** - USA and Canada, 915 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **NZ** &nbsp;&nbsp;&nbsp;&nbsp; - New Zealand, 869.25 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **UK** &nbsp;&nbsp;&nbsp;&nbsp; - United Kingdom (and Europe), 869.52 MHz band. Applicable for: **PilotAware** only ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **AU** &nbsp;&nbsp;&nbsp;&nbsp; - Australia, 921 MHz band.<br>
