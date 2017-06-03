* Buzzer(present on Firebird V) Interfacing with Tiva C Series:   
We Interfaced buzzer present on firebird with TIVA GPIO Pin PC3. We also learnt to generate fairly accurate delay using inbuilt functions. the function for delay is given below:  
void delay_ms(uint64_t delay){  
    SysCtlDelay(delay*(SysCtlClockGet()/3000));  
} 
* Motor Interfacing With Tiva C Series:   
We interfaced motor present on the firebird with the Tiva board by makin connection with the motor driving L293D. We used in all 6 pins, 4 for controlling the direction of motion of the motor and 2 for enabling and disabling the channel of L293D. The velocity of the robot can be controlled by using PWM pins to enable and disable the the channel which was covered in the next experiment with the firebird. The speed for motors were varied from 0 to maximum possible using PWM.
* Available Functionality on TM4C123GH6PM:   
Datasheet of the controller was referred to check the number of available UARTs,ADCs,PWMs,GPIOs,Interrupts,Timers etc and were noted in excel worksheet so that they could be easily referred to in the future.
* An Eagle library was also created for the footprint for daughter board of the firebird. Measuring exact dimensions were very important for perfect fitting of the daughter board with firebird robot.   
* Problem Faced:  
1. For PWM in TM4C123GH6PM 0 and Maximum value provides same pulse width which not the case in avr micro-controllers so to switch off the motor we are suppose to give 1.
2.  Another problem was calculating exact delay using SysCltDelay() function which is doesn't give delay in ms/s but gives according to clock count. SysCltClockGet() gives the exact clock frequency at which micre-controller is working. Dividing the frequency by 3000 gives a delay of 1ms. 