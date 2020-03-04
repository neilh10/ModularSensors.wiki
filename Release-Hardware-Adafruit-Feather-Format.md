    * * * Base specification, but could change * * *   
A board designed for ModularSensors software with the Adafruit Feather modules - Arduino Framework software for [Feather_M4_Express](https://learn.adafruit.com/adafruit-feather-m4-express-atsamd51).    
- With board dimensions 1.9" x 6.7" fits inside a 2" PVC tube for unobtrusive deployment. 2"PVC tube, IP65, can be cut to appropriate size for all ancillary equipment including antenna.    
- an Adafruit Feather socket for the smarts - #1 is [Feather M4 Express](https://www.adafruit.com/product/3857) ram192Kbytes  
- communication an Xbee socket, supporting switched 3.3V or option Vbat (3.4-4.2V LTE)   
- 4 Analog 16bit ADS1115, 2*Groove4pin Vswitched; option for two 20mA resistors.   
- 1 Analog Differential ADC12bit INA219, Screw terminals; option Current & Voltage(-26Vto+26V) Monitor & can be re-purposed.   
- I2C Groove 4pin
- two uncommitted Digital proc pins Groove 4pin    
- two ext Alarm (10mA fuse protected) on Groove 4pin   
- microSD card external,    

With the **Feather M4 Express** and software has  
- Dedicated Instrument Serial UART with switched/muxed power for each of 1) RS485 +12V, 2) SDI-12 (+5V), 3) One-Wire. Groove 4pin or Screw Terminal   
- Dedicated serial UART XbeeSocket Comms   
- Dedicated serial UART debug with 6pin FTDI connector
- 4 Analog 12Bit samd51,2*Groove4pin Vswitched; option two channels 20mA resistors, option two channels with switched accurate Vref. 1V2/0.2% for temperature or EC.   
- Feather_M4 Li-Ion MCP73831 (Extended to 0.7A charging)  
- Power Off ( Objective < 100uA with Feather M4 modification)
- has Fast QSPI 2Mbyte internal. Can run Micropython.   

General Peripherals   
- Accurate RTC PCF2127 with 512bytes backup ram
- Custom boot with OTA upgrade ready   
- EEPROM with 128bits and unique EUI-64 (64bit ID) 
## External Powering    
- USB 5V, also upgrade port with dropable UF2 image   
- 5V from pluggable) Barrel connector, easy pugin USB Solar Panel, or USB pack/
- 6-26V Switched Solar, Screw Terminal   
- 3.6V 18Ahr "D Cell" holder; Li-SOCl2 Replaceable Primary Battery   

An installed device could look like this -
![Field deployed example](images/SmartSensorEnclosureTuRcSmall.jpg)    

The base enclosure    
![base enclosure](images/SmartSensorEnclosureAsmall.jpg)

The board that fit in the 2" "tube"       
![Carrier Board with a Feather Processor](images/SmartSensorBoardWithSupportsSmall.jpg)

The Feather M4 express benefits from a couple of modifications to two R
![FM4e](images/FeatherM4e_annoted.png)
