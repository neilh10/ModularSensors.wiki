Built from examples/tu_xx01/src/tu_xx01.cpp  tag : v0.25.0.release1_200906   
Release notes from 0.21.4. (2019 May10)   
- reliable delivery to MonitorMyWatershed (EnviroDIYPublisher.xxx)   
   built with ms_cfg.h_LT5  ~ LT5/SDI12 & Acculevel/RS485    
- EC simple prong sensor from processor ADC/ and 3.6V LiIon primary battery.    
  built with ms_cfg.h_EC     


Added sensor/analogElecConductivity.   
Added build configuration name    
Expanded uSD:ms_cfg.ini for a number of parameters to support new reliable delivery   
    SendEveryX=8   
    SendOffset=1   

fix oversampling/#15 and .csv order/#16   
2020 Jul 8 clang-format -i *.cpp *.h    

2020 Jun 16  
1. Board information in EEPROM for traceability   
1. Traceable information written to microSD log file   
1. Standalone support – when no comms Xbee hybrid, microSD can be swopped out with all logging info.   
1. Using BMS (Battery Management System), defined in ms_cfg.h   
1. Different Versions in sperate ms_cfg.h_XX   
1. Mayfly Standalone EC – expecting to using 3.6V Battery, no communications modem.   
1. Mayfly Digi LTE with LT500/SDI12 + Acculevel, LiIon battery Solar Powered   

Prior to 2020 June 3    
* Adding ExternalVoltage measurement for characterizing Mayfly uP ADC.  
* Add in Battry Type LiSiOCL2 and battery management   
* Enable Mayfly EEPROM for standalone parameters. Includes SD card name (geographical ID), Board params including Serial Number.   
* Tested analogElecConductivity   

Prior 2020 May - SAMD51 support   

commit 6439a56aed24e81b2a7d1ca5d9d4d12e179e3a49
Author: Sara Damiano <sdamiano@stroudcenter.org>
Date:   Thu May 14 17:45:01 2020 -0400

    Fix modem battery voltage

