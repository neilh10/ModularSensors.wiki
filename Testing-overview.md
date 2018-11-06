# Overview
tools  
- FTDI monitoring cable - no power supplied or reset applied.
- LiIon bat monitoring cable
## FTDI Monitoring Cable 
This is 
## LiIon bat monitoring cable
Using the "High Side DC Current Sensor Breakout"  [Adafruit/904](https://www.adafruit.com/product/904) or [Adafruit/2650](https://www.adafruit.com/product/3650). This is based on INA219 using a shunt R of 0.1ohms that can measure to 0.1mA - sufficient resolution for the measuring the Mayfly's expected sleep current of ~0.35mA.

Build: For the cable, the LiIon battery side is the female socket,  screw the red wire into -Ve. The Mayfly side is the male header, screw that red wire into the +Ve socket
Connect the blacks wires together - optionally add the capacitor to the Mayfly side - I like as I had some some problems with Mayfly reseting with meters in the cable. Also the Adafruit driver code for the INA219 references  the device can be reset with current surges. I see a hardware capacitor solution to a potential current surge, rather that the software solution they use.

The battery cable is two parts
* Digikey/1528-1126-ND	Adafruit/261	CABLE ASSY JST PH 2PIN 4"  
* Dk/1528-2617-ND	Adafruit/3814	JST PH 2 PIN CABLE MALE HEADER 
or Adafruit/1131
Optional capacitor 

* Dk/732-9079-1-ND	CAP ALUM 680UF 20% 10V THRU HOLE LOW ESR 

For the Adafruit/904 also need a Grove cable. Cut in two and strip ends and solder in the Adafruit/904
* Dk/1597-1083-ND	110990037	GROVE 2MM 4PIN R/A CONN 10PACK

For the Adafruit/2650 the parts need to be assembled (tbd)

To test run the driver program either in a dedicated Mayfly 
