[back to index]{https://github.com/neilh10/ModularSensors/wiki/Testing-overview}   
Description: Test the capability to run on a local power source - battery.
The battery, as an electrochemical device,  has a limited charged associated with it.
and need to verify that ModularSensors gracefully manages the charge availability.
The ModularSensors has a hierarchy of uses, that should fit with battery.
If there is sufficient power to startup - the battery can be in a state
_UNUSEABLE_STATUS.....(____ V) - not enough power to do anything   
_BARELYUSEABLE_STATUS.(____ V) enough power to do basics including reading low power sensors and writing to SD card   
_LOW_STATUS...........(____ V) enough power for high power sensors+    
_MEDIUM_STATUS........(____ V) enough power for a low power modem+   
_HEAVY_STATUS.........(____ V) enough power for a cellular modem+   
Tools: Low mA battery - 500mAH (could try with a 100mAHr)   
 
Time: This is best to run overnight and as a background task.   
Tools: a load built with processorStatus.h debugging enabled   
A variable power supply, with current limit capabilities. 0-5V and 0-100mA   
An FTI debug cable   
A test Mayfly 0.5b with serial debug reset capacitor removed, and two comms devices enabled. A low power Xbee WiFi and a high power Xbee Cellular.
A LiIon battery of 500mA or smaller.
Enable debuging on the module, compile and load it into a test system.
 
1) With a liIon battery with reasonable charge, at least above 4.1V - start the system. Verify it runs and transmits to the cloud.
Note: the thresholds defined 
eg
2) With the debug monitoring let it run overnight, and observe the LiIon batter drop through the thresholds.