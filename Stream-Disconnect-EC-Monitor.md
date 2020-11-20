wip   

This describes building a Mayfly Electrical Conductivity (EC) sensor, that is used for monitoring when a stream's hydro-graph reaches the disconnect stage.    
The EC sensor uses the Mayfly's analog port to measure a very crude Electrical Conductivity, and indicate when there is sharp decrease in conductivity as the dropping water level separates from the sensor plates.

EC Sensor board - (build, schematic etc tbd)    
[[/images/EC Interface B032r2ann.jpg}

The powering is provided by replaceable battery, and to keep the space requirements simple a 3.6V 'D' LiSOCL2 is used. These have good constant voltage across their discharge life. (Its conceivable that three standard 'D' cells could be used. The voltage would vary from 4.8V to about 3.2V)

[[/images/BudNbb15240Battery.jpg|Bud-NBB14240 with battery ]]

A power cable with an inline electrolytic capacitor provides connection from D cell to Mayfly. The Mayfly resets with out extra capacitance, reducing the effective battery impedance.
[[/images/PowerCable3V6LiSOCL2ann.jpg]]

The Mayfly is modified per 
[Mayfly-ECO-02](/neilh10/ModularSensors/wiki/Hw-Mayfly-ECO-02) to provide a reduction of 11.  By measurement a 1M/100K better matched the ADS1115 input impedance and gave better accuracy than 1M/1M.    
This enables the accurate measurement of the external replaceable battery. See [Mayfly standard battery measurement accuracy](https://www.envirodiy.org/topic/battery-measurement-accuracy/)


The Mayfly Wingboard is used to interface to the electrodes    
[[/images/EC_Interface_B032r2ann.jpg]]


The electrodes are pretty simple - 40ft cable.
