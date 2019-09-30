# PwrMonSys remote monitoring/LTE
PoWeR MONitor SYStem remote monitoring over Cellular LTE-M1.   
This monitors the V (0-26V) and Current (0-8) of a remote system, and reports the results over cellular LTE-M1  to data.enviroDIY.org

![PwrMonSys Enclosure picture](https://github.com/neilh10/ModularSensors/blob/rel1_dvlp1m/a/pwr_mon/docs/PwrSysMon_pic01a.jpg)

## Installation
The PwrMonSys  consists of an outdoor IP65 enclosure black 2" ABS pipe with configurable electronics and Cellular LTE modem. One cable with 6 wires connects to the power system being monitored.

The monitoring side of the cable consists of load monitoring R which goes inline with the output of the regulator. 
## Wires are connected as below
The monitoring R is inserted inline on the +V after the regulator. This monitors the V after the regulator and the current.   
The 0V wire is connected to 0V /Ground side of the regulator. The PwrMonSys has no other electrical grounding.   
A separate wire is connected to the input side (battery charged by solar shield) for monitoring the power.   

## Configuration
[Page describing How to generate a new data.EnviroDIY](https://github.com/neilh10/ModularSensors/wiki/PwrMonCfg--a-new-data.enviroDIY)    
[Page describing hardware.](https://github.com/neilh10/ModularSensors/wiki/PwrMonHardware)    
The software release is here  ...tbd    
The software is a UF2 image and is loaded into the Autonomo via a USB connection when the Autonomo is put into boot mode.    
To do this, the autonomo reset switch is pressed twice, then a microUSB cable is plugged into Autonomo and host computer. On the host a USB drive "AUTONOMBOOT" appears, and the .UF2 can be dragged and dropped to upgrade the PwrMonSys firmware. [(UF2 background)](https://github.com/neilh10/uf2-samdx1)   
The same software can be used on many PwrMonSys as required, and all configuration is via uSD ms_cfg.h
An microSD card is required to configure the destination.
The only cloud destination that is supported is data.enviroDIY.org    
Template "[ms_cfg.ini](https://github.com/neilh10/ModularSensors/blob/rel1_dvlp1m/a/pwr_mon/docs/ms_cfg.ini)" use an editor like notepad   
    

[COMMON]   
;This becomes logger file on microSD. Max 80 active chars, not including after any ;    
LOGGER_ID =TU-RC-01a ;Auto Site Reference    
;Update cloud interval - per exampl 60minutes  sampling Interval_minutes * Multiplier   
LOGGING_INTERVAL_MINUTES=1   
LOGGING_INTERVAL_MULTIPLIER=60   
LIION_TYPE = 1 ;0=500mA 1=2AH 2=4AH   
TIME_ZONE=-8  ; -12 to +12 California   
;GEOGRAPHICAL_ID="At TU-RC-01 PitTag Monitor" ;Future   

[NETWORK]    
apn=hologram ;SIM on modem   

[PROVIDER]   
CLOUD_ID=data.enviroDIY.com   

 and more, see template ....    



## internal View
![PwrMonSys internal view picture](https://github.com/neilh10/ModularSensors/blob/rel1_dvlp1m/a/pwr_mon/docs/PwrSysMon_ViewInternal2.jpg)



# 2019 Sept 30 (provisional)  v0.23.15.release1.xx (tbd)   
Firmware supports    
a) monitoring of V & A with an INA219, and    
b) configuration of the destination sensors from SD card.  
The initial cloud display is on  https://data.envirodiy.org/sites/TU-RC-01a/.    
data.enviroDIY has specific set of methods for defining sensors and PwrMonSys uses these.   
On the display page, on each graph of a Sensor, underneath the graph are Notes for more description about the sensor.   
 
The data captured and displayed is:      
Battery Voltage - Regulated Voltage (0-24V)   
Discharge - Regulator supplied max current (0-8A)   
Regulator supplied min current (0-8A)   
Battery Voltage - Battery/Solar Charged Voltage (0-26V)   
Battery Voltage - LiIon Voltage (3.8-4.2V) of internal battery    
Sequence number - Record Number since last reset.     

 