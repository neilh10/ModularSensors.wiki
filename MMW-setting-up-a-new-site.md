
This pages describes how to register and setup new site and sensors of the fab https://monitormywatershed.org/  

My suggestion is to plan how the viewers will examine the graphs on the page.    

Core graphs should be first - they need to be entered first, and then management data at the end - entered last.   

# Register account and login to landing page.    

Press Register a Site

## Example ID01
Plan - first - LT500 ~ water depth (feet) and temperature (C).   
Then equipment monitoring in the enclosure with Mayfly1.1   
Humidity (RH%) and Temperature (C)   
Equipment monitoring for   
Battery Voltage1 and Battery Voltage2  
SampleNumber   

Site Code - eg TURC-ID01a     
Site Name   Remote monitoring for TU location using Mayfly 1.1    

Latitude/Longitude  - click on map. If not being visible, on owners location.     

Notes: Add context eg sensor type     

Tick Notify me  and set to say **24hrs**    

Register Site    
(It can be updated with the button EDIT.)    

Then, click "Manage Sensors" button    
Then, for a new Sensor click "+"      
(research sensors, and nearest mapping to an available combination)    
Sensor Manufacturer : **Insitu**    
Sensor Model : **Level TROLL 700 Data Logger**    
Measured Variable : **lt700_depth**   
Units: **Foot**   
Sample Medium : **Water**   
Notes : **Sensor LT500, depth 0-10ft.**    

Then, for a new Sensor click "+"   

Sensor Manufacturer : **Insitu**    
Sensor Model : **Level TROLL 700 Data Logger**    
Measured Variable : **lt700_temperature**    
Units: **C**    
Sample Medium : **Water**    
Notes : **Sensor LT500 temperature (C)**    

Then, for a new Sensor click "+"   

Sensor Manufacturer=**EnviroDIY**   
Sensor Model= **Mayfly Data Logger v1**  
Measured Variable = **Sensiron_SHT40_Humidity**    
Units: **%**    
Sampled Medium: **Equipment**   
Notes: **Mayfly v1 board mounted humidity monitor**    
Press button [Add New Sensor]    

Then, for a new Sensor click "+"   

Sensor Manufacturer=**EnviroDIY**   
Sensor Model= **Mayfly Data Logger v1**  
Measured Variable = **Sensiron_SHT40_Temperature**    
Units: **C**   
Sampled Medium: **Equipment**   
Notes: **Mayfly v1 board mounted temperature monitor**   
Press button [Add New Sensor]    

Then, for a new Sensor click "+"

Sensor Manufacturer=**EnviroDIY**    
Sensor Model= **Mayfly Data Logger v1**      
Measured Variable = **EnviroDIY_Mayfly_Batt**   
Units: **V**   
Sampled Medium: **Equipment**   
Notes: **LiIon Voltage (3.8-4.2V) (Filtered 10bit)**     
Press button [Add New Sensor]   

Then, for a new Sensor click "+"   

Sensor Manufacturer=**EnviroDIY**   
Sensor Model= **Mayfly Data Logger v1**   
Measured Variable = **EnviroDIY_Mayfly_SampleNum**   
Units: **Count**   
Sampled Medium: **Equipment**   
Notes: **Record Number since last reset.**   
Press button [Add New Sensor]   

Then, for a new Sensor click "+"   

Sensor Manufacturer=**Digi**   
Sensor Model= **Digi Xbee3 Cellular LTE-M**   
Measured Variable = **Digi_Cellular_RSSI**   
Units: **Decibel milliWatt dBm (level)**   
Sampled Medium: **Equipment**   
Notes: **Signal strength of last connection attempt (dBm)**   
Press button [Add New Sensor]   

Press button[BACK TO SITE DETAILS]    
Press  [VIEW TOKEN UUID LIST]  
and [COPY]. Then paste it into a local file  uuids.txt.    
  

## Example ID02

The plan of the graph, variables, the order of creation is the way it is displayed, (not possible to change the display order).        
For TU-RC its a solar powered regulated voltage being supplied to a PIT Tag monitoring system.    

Suggested order is RegulatedVoltage, Current Max, Current Min, SolarVoltage, LiIon Voltage, Record Num
Scroll to bottom and click button "Manage Sensors"

Site Code - eg TURC-ID02a     
Site Name   Remote monitoring for TU location ID02

Latitude/Longitude  - click on map. If not being visible, on owners location.     

Notes: very valuable context eg     
Monitoring equipment V (24-0V), and high A and low A (0-8A),    
Solar V (0-26V),    
and internal LiIon Battery V (3.8-4.2V)    

Tick Notify me  and set to 24hrs

Register Site
(It can be updated with the button EDIT.     

Then, for a new Sensor click "+"      

Sensor Manufacturer=ALL   
Sensor Model= External Voltage    
Measured Variable = All_ExternalVoltage_Battery   
Units: V   
Sampled Medium: Equipment   
Notes: Regulated Voltage (0-24V) [Sensor INA219]   
Press button [Add New Sensor]   

Sensor Manufacturer=ALL   
Sensor Model= Calculated     
Measured Variable = All_Calc_discharge  
Units: (ignore)   
Sampled Medium: Equipment   
Notes: Regulator supplied max current (0-8A) [Sensor INA219]   
Press button [Add New Sensor]   

Sensor Manufacturer=ALL   
Sensor Model= Calculated     
Measured Variable = All_Calc_discharge  
Units: (ignore)   
Sampled Medium: Equipment   
Notes: Regulator supplied min current (0-8A) [Sensor INA219]   
Press button [Add New Sensor]   


Sensor Manufacturer=ALL   
Sensor Model= External Voltage    
Measured Variable = All_ExternalVoltage_Battery   
Units: V   
Sampled Medium: Equipment   
Notes: Battery/Solar Charged Voltage (0-26V)   
Press button [Add New Sensor]   

Sensor Manufacturer=EnviroDIY   
Sensor Model= Mayfly Data Logger   
Measured Variable = EnviroDIY_Mayfly_Batt  
Units: V   
Sampled Medium: Equipment   
Notes: LiIon Voltage (3.8-4.2V)   
Press button [Add New Sensor]   

Sensor Manufacturer=EnviroDIY   
Sensor Model= Mayfly Data Logger   
Measured Variable = EnviroDIY_Mayfly_SanpleNum   
Units: Count   
Sampled Medium: Equipment   
Notes: Record Number since last reset.   
Press button [Add New Sensor]   


Press button[BACK TO SITE DETAILS]
Press  [VIEW TOKEN UUID LIST] 
and [COPY]. Then paste it into the ms_cfg.ini file.

