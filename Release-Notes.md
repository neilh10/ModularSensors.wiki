# 2019 May9 [candidate in process: tag (rel1_dvlp1m):  v0.21.4.rel1_dvlp1m]
Provisional: This is a development branch synced with master:v0.21.4  Supports a working SAMD21 with Autonomo/SAMD21/Xbee WiFi with basic SmartSensor functionality- simple one sensor. Works with  Adafruit M4 Express and proto wired Xbee WiFi    
Tested: ModularSensors\a\atlMayfly\src on a modified Adafruit M4 Express with RTC+SD FeatherWing   
The Autonomo/SAMD21 was found to be poorly supported with Autonomo and required much guess work for physical pin layout.   

Known issue: With Adafruit M4 Express/SAMD51 the RTC doesn't sleep. The SAMD51 RTC registers are enhanced  over SAMD21 and the processor isn't going to sleep.   

src/ms_cfg.h greatly enahcned options for different target builds   
platformio.ini enhancements for multiple platform builds   
Requires new SAMD51 compatible RTCsamdLooUQ   
lib:enviroDIY_DS2321 for external RTC   

# 2019 Mar2 tag (release1):  v0.17.6.release1a
This is a maintenance release preparing for a separate Autonomo/SAMD21+wingBoard RS485/SDI12 

This syncs with v0.17.6 which has some SAMD21 accomodations
a\atlMayfly\src\atlMayFly.cpp is sync with examples\menu_a_la_carte\menu_a_la_carte.ino   

Known Issues: Using Mayfly0.5b the Xbee S6 WiFi handling is causing non response initially, but starts working on 2nd pass.

https://github.com/neilh10/ModularSensors/wiki/ReleaseNotes-detailv0.17.6.release1a

# 2019 Jan21 tag release1(default):  v0.17.3.release1a   

It looks for ms_cfg.ini on SD card for custom configuration information. See [format of ms_cfg.ini](https://github.com/neilh10/ModularSensors/wiki/Feature-INI-file)   
The [UUIDs] section now matches a "Label" and searches the list of sensors in VariableList[] for a match, and then substitutes the defined UUID.   
Format is:    
LABEL_UUID=UUID   
eg   
SampleNumber_UUID=0cf94fc8-a5d2-4fbe-82f2-2a8165051234   

The production output is stored in ModularSensors\a\atlMayfly\src\atlMayfly.cpp - this is the only file compiled and tested in this ModularSensors fork.   
The inih reading ms_cfg.ini processing is still largely done in atlMayfly.cpp: inihUnhandledFn() - some of the sections persistent storage has been moved to the relevant classes.  
ms_cfg.ini has been extensively tested with Xbee S6 WiFiSsid and WiFiPwd, but not at this point with APN 

The objective is for atlMayfly.cpp: inihUnhandledFn() to be moved into the classes that use the data.   
The internal reference .hex on booting  has date: : Jan 21 2019 14:01:55
   
# 2018Dec24 v0.17.2b.nh -  
https://github.com/neilh10/ModularSensors/releases/tag/v0.17.2b.nh  
based on Major Release v0.17.2  
https://github.com/EnviroDIY/ModularSensors/releases/tag/v0.17.2  
https://github.com/EnviroDIY/ModularSensors/pull/173  
This adds  
mayfly.ini,  
battery management  