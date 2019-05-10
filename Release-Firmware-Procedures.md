# Intro
This describes a procedure for capturing a firmwware release.   
The value of this is that defined firmware load can be downloaded multiple times.   
The procedure of building the release can be upgraded over time, and this procedure is just my method of doing it, other methods could work equally as well.    

# Release Procedure
As of 2019May10: Build the target release    
In Platformio/VSC - Open folder ModularSensors\a\atlMayfly\platformio.ini   
- In platformio.ini select env_default = mayfly   
- press icon "Platformio: Clean"  
- press build icon  
- the process should build completely    

look for   
Environment mayfly              [SUCCESS]       
the resulting firmware is in   
ModularSensors\a\atlMayfly\.pioenvs\mayfly\firmware.hex    

Step to .pioenvs\mayfly\, and copy firmware.hex to another directory giving it a name mayfly(rel)(branch)(date).hex   
eg  firmware\mayfly0_21_05_rel1_dvlp1m_190510.hex