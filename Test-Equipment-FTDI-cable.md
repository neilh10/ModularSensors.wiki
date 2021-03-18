## FTDI Monitoring Cable
This plugs in to Mayfly/J2 to monitor with out causing a reset or supply power. It can't be used to program the Mayfly - that should be done through the USB cable.  
Parts:  
Digikey/768-1015-ND  FTDI TTL-232R-3V3  
Digikey/??  two SIL 0.1" 6way connectors

Solder SIL connectors together - so one side inserts in Mayfly/J2 and the other side in the FTDI connector.  
Clip pins USB5V/Pin3 (counted from Gnd) and DTR/Pin6.  

For an FTDI cable to be used as a passive monitoring cable, break the connections pin 3 (USB5V) and pin 6(DTR). Optionally for powerdown measurements break pin 4(RxD).    
This can be done with a 0.1" connector, that interfaces between the Mayfly J2 "FTDI Programming" female and the FTDI female.

The standard mayfly rev 0.5b has a connection between DTR to C4 and reset that causes the board to RESET whenever a debug port is opened.
This is very bad for doing passive stability monitoring.  Its useful for ensuring the board always responds to a programming request, and this can still be done through the USB.    
The J2 ports, also supports USB5V which will provide some power to the board, and FTDI TX to the Mayfly's RX which provides some leakage power. 

For realistic in the field stability testing, only want the power to come from the Mayfly's sources, ie typically LiBattery or USB5V/Solar   

[[/images/FtdiDebugConnectorModifiedTxOnly.jpg| FTDI Connector Modified for Tx Only]]  

