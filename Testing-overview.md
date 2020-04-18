**Tools**
* [FTDI monitoring cable](https://github.com/neilh10/ModularSensors/wiki/Test-Equipment-Cable-Monitor-FTDI) - no power supplied or reset applied.
* [LiIon Battery Monitoring Cable](https://github.com/neilh10/ModularSensors/wiki/Test-equipment-cable-monitor-LiIon)
* Mayfly for stability monitoring with microSD 
* Solar Panel 5V  5W (or similar to deployed target)

## Do the following tests 
* Monitor Power and check sleep current.[Test01.Power-Demand-Management](https://github.com/neilh10/ModularSensors/wiki/Test01.Power-Demand-Management)
* Read configuration from sd card Mayfly.ini (tbd)
* Test with Xbee S6 WiFi (focus on reliability and power savings). 

## Stability tests 
Configuration : this assumes a Mayfly, with microSD card, LiIon battery, solar panel (5W) and any sensors.    
Create a traceable release for target environment, saving the .pio\build\mayfly\firmware.hex to a defined name.   
Set realistic values for ms_cfg.ini and insert in to Mayfly.     

Mount the mayfly in an outdoor enclosure with solar panel for outdoor unmonitored testing    
![Outdoor Test Station internals](images/mayflyTestStation2a.jpg)

Closed container. Note a) sealed entrance locations, b) sealed and protected USB solar panel connection c) note downward drip loop for power wire
![Outdoor enclosure closed](images/mayflyTestStation1a.jpg)