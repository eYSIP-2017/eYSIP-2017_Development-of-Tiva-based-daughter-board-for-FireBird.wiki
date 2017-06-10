* Discussion with Mentor:  
1. Choice of external ADC:  
The Firebird V has around 22 sensors, but tm4c123gh6pm has only 12 inbuilt ADCs. So it was decided to interface external ADCs. There is a variety of ADCs with different modes of communication. After a thorough discussion, "adc128d818 " was chosen. This has a 12-bit precision with 8 channels and can be interfaced using I2C communication, hence requires only 2 pins to be interfaced.  
There are totally 20 ADCs but the Firebird has 22 sensors, so current sensor and battery management will not be included.  
2. Voltage divider:   
The sharp sensors present on the Firebird operate on 5 volts i.e their output varies from 0-5v depending on the position of the obstacle. So there is a need for voltage divider, but the traditional voltage works on the assumption that there is no current drawn from the dividing node. Hence a buffer is used to stop the current. Again there are two choices, BJT in common collector mode and opamp.  
Simulating the above two circuit in Proteus, Common collector BJT has a gain of around 0.8 and opamp had a gain of around 1. Hence opamp is used in this board.  
3. Heat Sink:  
In the board, there is provision to interface 3 servo motors. The servo motors can operate upto 6v but need a high current. So there is a separate power line for servo motors to which a voltage regulator is connected. Since the current consumption is high there is a need for a heat sink for the regulator. 
4. Unavailability of firmwares for tm4c123gh6pm:
The tiva launchpad has two arm Cortex M4 microcontrollers. One of the controllers is specifically used for programming the general purpose controller. The firmwares for this is not easily available. So it was decided to build two boards, one with inbuilt controller and separate bootloader and one with plugable TIVA board.  
* Schematic:  
Based on the above discussions the components to added were finalized. The connections of the external circuits was studied and the schematic was designed accordingly.



  