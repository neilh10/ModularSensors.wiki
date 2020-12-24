**Equipment/Tools**
* Mayfly 0.5b for stability monitoring 
* [FTDI monitoring cable](https://github.com/neilh10/ModularSensors/wiki/Test-Equipment-Cable-Monitor-FTDI) - no power supplied or reset applied.
* microSD uSD ~ SDSQUNB-016G (white, can write an ID) SanDisk Utra microSDHC UHS-I 16GB Range:-25Cto85C 
* LiIon Battery 4AHr   Adafruit-354, Charging temperature 0 to +45C, discharge -20 to +60C
* XB2B-WFWT-001 (wire antenna) or any of XB2B-WFxx

optional ..... 
* Pimoroni AM2320 –Temperature/Humidity  Adafruit-3721
* Solar Panel 5V  5W (or similar to deployed target)
* [LiIon Battery Monitoring Cable](https://github.com/neilh10/ModularSensors/wiki/Test-equipment-cable-monitor-LiIon)

## Do the following tests 
* Monitor Power and check sleep current.[Test01.Power-Demand-Management](https://github.com/neilh10/ModularSensors/wiki/Test01.Power-Demand-Management)   
* Read configuration from sd card Mayfly.ini   
* Use SampleNum and Vproc to verify basic operation   
* Read sensors enabled   
* Test with Xbee XB2B  WiFi (focus on reliability and power savings).   
* Test with Digi LTE Cat-M1      

## Stability test on WiFi
Run for a week with accelerated testing of 2minute sampling time.   

## Stability tests on Cellular LTE
Configuration : this assumes a Mayfly, with microSD card, LiIon battery, and any sensors.    
micros SDHC UHS-I Card 16GB ~ partially white so can be written on.     
The mayfly modem is Mayfly LTE adapter + CAT-M1 Digi XB3-C-A2-UT-001 + flat patch antenna SRFC011-100  4.1dbi    
solar panel (Lixada 10W with 5V USB ) + Cable USBType A to micro USB    
Enclosure Bud NBF-32310 + Cable pass through + sealant    
Create a traceable release for target environment, saving the .pio\build\mayfly\firmware.hex to a defined name.   
Set realistic values for ms_cfg.ini copy to uSD, and insert in to Mayfly.     

Mount the mayfly in an outdoor enclosure with secondary protective plastic bag to prevent condensation.
    
![Outdoor Test Station internals](images/mayflyTestStation2a.jpg)

Closed container. Note a) sealed cable gland to prevent insects coming in b) sealed and protected USB solar panel connection c) note downward drip loop for power wire
![Outdoor enclosure closed](images/mayflyTestStation1a.jpg)