**Tools**
* [FTDI monitoring cable](https://github.com/neilh10/ModularSensors/wiki/Test-Equipment-Cable-Monitor-FTDI) - no power supplied or reset applied.
* [LiIon Battery Monitoring Cable](https://github.com/neilh10/ModularSensors/wiki/Test-equipment-cable-monitor-LiIon)
* Mayfly for stability monitoring with microSD 
* Solar Panel 5V  5W (or similar to deployed target)

## Do the following tests 
* Monitor Power and check sleep current.[Test01.Power-Demand-Management](https://github.com/neilh10/ModularSensors/wiki/Test01.Power-Demand-Management)
* Read configuration from sd card Mayfly.ini 
* Use SampleNum and Vproc to verify basic operation   
* Read sensors enabled   
* Test with Xbee S6 WiFi (focus on reliability and power savings). 
* Test with Digi LTE Cat-M1     

## Stability tests 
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