The Mayfly mega1284 has internal EEPROM onboard that can be configured to hold board specific data.
I've divided this into two sections    
1) Mayfly board specific configuration  - serial number, hardware revision   
2) Mayfly application specific configuration.    
To program a specific Mayfly board EEPROM it uses a simple ms_cfg.ini for board specific configuration.    

uSD ms_cfg.ini has a section    
[BOOT]   
; For configuring a Mayfly with unique info from [BOOT]   
BOARD_NAME=mayfly   
BOARD_SN=MAYFLY180347   
BOARD_REV=0.5bR04    
EEPROM_WRITE=YES ;Last operation   

The ms_cfg.ini is read from the 
The code for managing this is in     
<a href="https://github.com/neilh10/ModularSensors/blob/release1/src/iniHandler.h" target="_blank" rel="noopener"><span>github.com/neilh10/ModularSensors/blob/release1/src/iniHandler.h</span> </a>.   
See 
<a href="https://github.com/neilh10/ModularSensors/blob/release1/examples/tu_xx01/src/tu_xx01.cpp" target="_blank" rel="noopener"><span>github.com/neilh10/ModularSensors/blob/release1/examples/tu_xx01/src/tu_xx01.cpp</span> </a>   for how it is called.       

On configuring the .csv file, the board information is written out    
Board: mayfly rev:'0.5bR04' sn:'MAYFLY180347'		

<a href="https://github.com/neilh10/ModularSensors/blob/release1/src/LoggerBaseExtCpp.h" target="_blank" rel="noopener"><span>github.com/neilh10/ModularSensors/blob/release1/src/LoggerBaseExtCpp.h</span> </a>
 : void Logger::printFileHeaderExtra(Stream* stream)     
      stream->print(F("Board: "));		


The App section is more complex, but follow the same principles. See examples in     
<a href="https://github.com/neilh10/ModularSensors/tree/release1/examples/tu_xx01/src/ini_opts" target="_blank" rel="noopener"><span>github.com/neilh10/ModularSensors/tree/release1/examples/tu_xx01/src/ini_opts</span> </a>.   
    