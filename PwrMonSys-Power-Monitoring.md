# PoWeR MONitor SYStem remote monitoring over Cellular LTE

This monitors the V (0-26V) and Current (0-8) of a remote system, and reports the results over cellular LTE-M1  to data.enviroDIY.org

[PwrMonSys Enclosure picture](https://photos.app.goo.gl/BXd2EdT6zJgefETU7)

## Installation
The PwrMonSys  consists of an outdoor IP65 enclosure black 2" ABS pipe with configurable electronics and Cellular LTE modem. One cable with 6 wires connects to the power system being monitored.

The monitoring side of the cable consists of load monitoring R which goes inline with the output of the regulator. 
## Wires are connected as below
The monitoring R is inserted inline on the +V after the regulator. This monitors the V after the regulator and the current. 
The 0V wire is connected to 0V /Ground side of the regulator. The PwrMonSys has no other electrical grounding.
A separate wire is connected to the input side (battery charged by solar shield) for monitoring the power.

## Configuration
An microSD card is required to configure the destination.
The only cloud destination that is supported is data.enviroDIY.org

The software release is here  ...tbd    
The software is a UF2 release and is loaded into the Autonomo via a USB coonection when the Autonomo is put into boot mode.    
The same software can be used on as many Tu_Mon_System as required, and all configuration is via uSD ms_cfg.h

## internal View
![PwrMonSys internal view picture](https://github.com/neilh10/ModularSensors/blob/rel1_dvlp1m/a/tu_mon/docs/PwrSysMon_pic01a.jpg)
[PwrMonSys internal view picture](https://photos.app.goo.gl/BXd2EdT6zJgefETU7)


# 2019 Target release is v0.23.15.release1.xx (tbd)   
Firmware supports monitoring of power from an INA219 and configuration of the destination sensors from SD card. The initial target is https://data.envirodiy.org/sites/TU-RC-01a/.   
data.enviroDiy has specific set of methods for defining sensors and tu_mon fits into these. Please see the Sense Notes for more description   
Battery Voltage - Regulated Voltage (0-24V)   
Discharge - Regulator supplied max current (0-8A)   
Regulator supplied min current (0-8A)   
Battery Voltage - Battery/Solar Charged Voltage (0-26V)   
Battery Voltage - LiIon Voltage (3.8-4.2V) of internal battery    
Sequence number - Record Number since last reset.     

 