For a Mayfly to Insitu TROLL series interface the following is needed

Insitu Rugged Connector to Pigtail wires  
An interface method of     
a) simple inline Voltage Booster eg Pololu#21127 (Digikey 2183-2117-ND )Boost - any boost board for boosting 3V to 12V (or 9.5-15V)   
b) A SDI-12 spec interface board eg  B033 SDI Interface  (Board reference tbd) 

The Insitu TROLL device may need to be adjusted for the Mayfly SDI-12 protocol.      
The LT500 needs to have the i) SDI-12 protocol ID changed to '1' from default '0' ii) Water depth added, as the third variable  polled by the SDI-12 software.    

A site used for testing mayfly_tu_LT5_200708_1708_0.25.0firmware.hex with a Mayfly 0.5b & LT500 + Acculevel        
https://monitormywatershed.org/sites/tu_rc_test04/

To program    
prog_mayfly  mayfly_tu_LT5_200708_1708_0.25.0firmware.hex  COM17

Background   
The https://github.com/EnviroDIY/Arduino-SDI-12 is an implementation of the SDI-12 protocol, and has been succesfully integrated with the LT500 to read Water Depth and Water Temperature.    
A) For basic operation, solder in booster as in a) above, use Seeed Mayfly V0.5b Connector J6. This uses the switched 3.3V and SDI data as port D7. This interfaces on Maylfy Mega1284 processor port D7 directly to the SDI-12 line.   
Technically this doesn't meet the SDI-12 specification electrical specification. In practice its been close enough under lab conditions for the LT500 with 100ft cable to work. This direct data connection, provides no level shifting for the 4.5V returned from LT500 and no electrical surge capability. For real world deployments the processor may fail in strange ways.             
B) For a reliable standardized SDI-12 interface, b) above, use the B033 board. This plugs into the Mayfly J6, and incorporates a voltage booster, and Surge Protection. The standardized surge protection limits current into the pins instead of level shifting the response. The b033 board has stuffing options to do level shifting, and to switch power directly from the LiIon battery.    