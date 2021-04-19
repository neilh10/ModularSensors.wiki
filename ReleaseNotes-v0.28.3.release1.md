Enhancements on top of these features  https://github.com/EnviroDIY/ModularSensors/releases/tag/v0.28.3    
Built from examples/tu_xx01/src/tu_xx01.cpp tag: v0.28.3-release1.210408   
using envrel1\ModularSensors\examples\tu_xx01\doMe.ps1 0.28.3    

Release notes from v0.25.0.release1 $ git log --decorate --stat  --after="2020-Sep-5"   
(tbd ... https://github.com/neilh10/ModularSensors/releases/tag/v0.27.5.release1_210203)    

battery management   
set time from console   
         
 add src/sensors/STSTC3100_Sensor.x 
 add src/BatteryManagement.x   

add to ms_cfg.ini    
[COMMON] add to section    
BATTERY_mAhr=<size of battery>      
 
[PROVIDER]  add section and move   
; monitormywatershed.org/sites info   
CLOUD_ID=data.enviroDIY.com   
REGISTRATION_TOKEN=<> ; registration token Test06   
SAMPLING_FEATURE=<> ; Sampling feature   
TIMER_POST_TOUT_MS=5000; Gateway Timeout (ms)   
TIMER_POST_PACE_MS=1000; 
 
[PROVIDER_MMW] Change to distinct Monitor My Watershed section.
 enlarge to upto 13 entries. (after that exceeds a buffer in POST)

eeprom internal add PROVIDER to match ms_cfg.ini
enhance workflow with build all .hex from doMe.ps1

InProcess features:
add to EEPROM for simultaneous reporting to ubiodots and thingSpeak. 
Standard push verified (not reliable upload)

---Boot. Sw Build: src\tu_xx01.cpp Apr  8 2021 09:47:07  .       
Sw Name: tu_LT5_lte LT500,Acculevel      
ModularSensors version 0.28.3     
TinyGSM Library version 0.10.9     