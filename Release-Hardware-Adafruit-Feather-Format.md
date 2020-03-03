    * * * DRAFT * * *   
A board designed for ModularSensors software with the Adafruit Feather modules - Arduino Framework software for [Feather_M4_Express](https://learn.adafruit.com/adafruit-feather-m4-express-atsamd51).    
- With board dimensions 1.86" x 6.5" fits inside a 2" PVC tube for unobtrusive deployment. 2"PVC tube, IP65, can be cut to appropriate size for all equipment including antenna.    
- an Adafruit Feather socket for the smarts - #1 is Feather_M4/SAMD51   
- communication an Xbee socket, supporting switched 3.3V or option Vbat (3.4-4.2V LTE)   
- 4 Analog 12Bit samd51,2*Groove4pin Vswitched; option two channels 20mA resistors, option two channels with switched accurate Vref. 1V2/0.2% for temperature or EC.   
- 4 Analog 16bit ADS1115, 2*Groove4pin Vswitched; option for two 20mA resistors.   
- 1 Analog Differential ADC12bit INA219, Screw terminals; option Current & Voltage(-26Vto+26V) Monitor & can be re-purposed.   
- Dedicated Instrument Serial UART with switched/muxed power for each of 1) RS485 +12V, 2) SDI-12 (+5V), 3) One-Wire. Groove 4pin or Screw Terminal   
- Dedicated serial UART XbeeSocket Comms   
- Dedicated serial UART debug with FTDI connector
- I2C Groove 4pin
- two uncommitted Digital proc pins Groove 4pin    
- two ext Alarm (10mA fuse protected) on Groove 4pin   
- microSD card external, Fast QSPI 2Mbyte internal.
- Feather_M4 Li-Ion MCP73831 (Charge 1A)  
- Accurate RTC PCF2127 with 512bytes backup ram
- Power Off (Objective < 100uA)
- Custom boot with OTA upgrade ready   
## External Powering    
- USB 5V, also upgrade port with dropable UF2 image   
- 6-26V Switched Solar, Screw Terminal   
- 3.6V 18Ahr "D Cell" holder; Li-SOCl2 Replaceable Primary Battery   

An installed device could look like this -
![Field deployed example](images/SmartSensorEnclosureTuRcSmall.jpg)    

The base enclosure    
![base enclosure](images/SmartSensorEnclosureAsmall.jpg)

The internals that fit in the "tube"       
![Carrier Board with a Feather Processor](images/SmartSensorBoardWithSupportsSmall.jpg)

The Feather M4 express benefits from a couple of modifications to two R
![FM4e](images/FeatherM4e_annoted.png)
