
This describes building a Mayfly Electrical Conductivity (EC) sensor, that is used for monitoring when a stream's hydro-graph reaches the disconnect stage. Also known as a "Connectivity Logger" or "Stream Intermittency Logger" .    

The electrodes sitting in the stream to measure when a threshold is passed  can be - 40ft cable store bought cable - with wall plug end cutoff and crimp connectors applied for easy connection.    

Modify the end plug as below - ~ bend the earth lug through 90degrees until it breaks off, modify one prong so that it has a kink in it. Apply a sealant round the electrode ( eg Dow Corning RTV Sealant 734 ).    
The top straight electrode would be at the surface of the water, and the bent electrode would be fully immersed as the water level rises.   
   
[[/images/EC_electrodeWithCord.jpg]]

The EC sensor uses the Mayfly's analog port to measure a very crude Electrical Conductivity, and indicate when there is sharp decrease in conductivity as the dropping water level separates from the sensor plates.

[[/images/EC_assembled A.jpg]]


The Mayfly Wingboard "EC Interface" Sensor is used to interface to the electrodes    
See   ec_interface at [https://github.com/neilh10/ms_hardware](https://github.com/neilh10/ms_hardware)  ->[https://github.com/neilh10/ms_hardware/tree/master/ec_analog](https://github.com/neilh10/ms_hardware/tree/master/ec_analog)      

[[/images/EC_Interface_B032r2ann.jpg]]    
see the hardware directory (build, schematic etc tbd)  



The powering is provided by replaceable battery, and to keep the space requirements simple a 3.6V 'D' LiSOCL2 is used. These have good constant voltage across their discharge life. (Its conceivable that three standard 'D' cells could be used. The voltage would vary from 4.8V to about 3.2V)

[[/images/BudNbb15240Battery.jpg|Bud-NBB14240 with battery ]]



A power cable with an inline electrolytic capacitor provides connection from D cell to Mayfly. The Mayfly resets with out extra capacitance, reducing the effective battery impedance.   

[[/images/PowerCable3V6LiSOCL2ann.jpg]]

The Mayfly 0.5b is modified per   
[Mayfly-ECO-R04](/neilh10/ModularSensors/wiki/Hw-Mayfly-ECO-R04) to provide a reduction of 11.  By measurement a 1M/100K better matched the ADS1115 input impedance and gave better accuracy than 1M/1M.    

This enables the accurate measurement of the external replaceable battery. See [Mayfly standard battery measurement accuracy](https://www.envirodiy.org/topic/battery-measurement-accuracy/)









