
## New Individual Node geographical configuration;  microSD ms_cfg.ini  - v0.17.2b.nh
### New files to ModularSensors 

ms_cfg.ini  - defines specific node geographical customizations. Many nodes all running the same ModualrSensors build can be customized with unique ms_cfg.ini files for each node.    


ms_cfg.h  - manages the way the ModularSensors software is build. All constants are in one file.

### How to use the ms_cfg.ini file to customize a build - base feature added v0.17.2b.nh
A file on the microSD disk called "ms_cfg.ini" has configuration and read at boot.  
This type of configuration file has a long history ~ [INI files description](https://en.wikipedia.org/wiki/INI_file)  
It uses sections for documenting, and in each section there is a **name=value**  pair.  
The **name** is descriptive and describes the purpose in human text, while the **value** is for ModularSensors configuration.   
After the value if ';' then the rest of the line, to 80 chars, is treated as a human readable comment.   
The  ms_cfg.ini contains node specific or geographically specific customized values.  
Typically, for scaling a number of ModularSensor nodes, a unique file for each node is created, and needs to be managed in a secure environment. These files should not, except as an example, be stored on the internet (in open githubs or any other open form).   
The structure of the file is :     
    
[COMMON]   
LOGGER_ID =TU-ID-Test01a ;Site Reference and log file name   
LOGGING_INTERVAL_MINUTES=5   
TIME_ZONE=-8  ; -12 to +12    
[NETWORK]   
;apn=hologram   
WiFiId=<wifi name>   
WiFiPwd=<wifi pwd> ; or none if open network   
[PROVIDER]   
CLOUD_ID=data.enviroDIY.com   
REGISTRATION_TOKEN=7ff7ae1b-9274-4376-afa8-get-from-MMW ; Device registration token   
SAMPLING_FEATURE=  42c01940-952e-4a68-9d34-get-from-MMW ; Sampling feature UUID   
[UUIDs]   
Batt_UUID=        479f16f0-1e46-4d3e-8a80-286b7997608e ;Battery voltage (EnviroDIY_Mayfly_Batt)   
SampleNumber_UUID=737aacd2-0259-4be1-9190-07308b9fdae4 ;Sequence number (EnviroDIY_Mayfly_SampleNum)   
    
    
## Graceful Power Demand Management API (BMS) base feature added v0.17.2b.nh
A Batter Management System that provides an API for Power Demand Managment  

## How to download a target (eg mayfly) image without rebuilding
see https://github.com/neilh10/ModularSensors/wiki/Image-download-with-out-rebuilding

##  On building a ModularSensors for a target (eg Mayfly) 
To ensure a clean reproducible build, the development environment needs a clean build. See 
https://github.com/neilh10/ModularSensors/wiki/Image-build-for-reproducible-output



 