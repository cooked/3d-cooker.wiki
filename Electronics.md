## Control Boards
### MKS Gen
The MKS Gen offers the hardware of the Arduino Mega and the RAMPS shield on a single control board. The Gen allows for the installation of any [driver stick](#stepper-drivers) compatible with the pinout of the [original Pololu driver carriers](https://www.pololu.com/category/120/stepper-motor-drivers)

![wiring_mks_gen][wiring_mks_gen]

#### Microstepping jumpers
The jumpers are S1, S2, S3 from left to right

![alt](http://reprap.org/mediawiki/images/5/55/MKS_GEN-F.jpg)

### MKS Base
The MKS Base offers the hardware of the Arduino Mega and the RAMPS shield on a single control board more compact than the Gen. The A498x stepper drivers are integrated on the board and cannot be replaced. They are also hardwired to 1/16 micro-stepping.  

![wiring_mks_base][wiring_mks_base]

### MKS Mini

![wiring_mks_mini][wiring_mks_mini]

[wiring_mks_base]: http://osoyoo.com/wp-content/uploads/2016/07/DBGD100200-10.jpg "wiring_mks_base"
[wiring_mks_gen]: http://reprap.org/mediawiki/images/0/07/MKS_GEN-1.jpg "wiring_mks_gen"
[wiring_mks_mini]: http://osoyoo.com/wp-content/uploads/2016/09/mks_mini_interface1.png "wiring_mks_mini"



## Stepper drivers
see http://reprap.org/wiki/A4988_vs_DRV8825_Chinese_Stepper_Driver_Boards

### A4982 / A4988

#### Microstepping

|S1|S2|S3|Step Mode|
| --- | --- | --- | --- |
|0|0|0|Full step|
|1|0|0|1/2 step|
|0|1|0|1/4 step|
|1|1|0|8 microsteps / step|
|1|1|1|16 microsteps / step|

#### Current limit
The max current is defined by 

ITripMAX = VREF /( 8×RS)

The sensing resistors is Rs=0.05 ohm on the Pololu, so a Vref of 0.4 should produce a maximum current of 0.4/(8*0.05)=1A  

### DRV8825
Micro stepping jumper configuration  
  
|S1|S2|S3|Step Mode|
| --- | --- | --- | --- |
|0|0|0|Full step (2-phase excitation) with 71% current|
|1|0|0|1/2 step (1-2 phase excitation)|
|0|1|0|1/4 step (W1-2 phase excitation)|
|1|1|0|8 microsteps / step|
|0|0|1|16 microsteps / step|
|1|0|1|32 microsteps / step|
|0|1|1|32 microsteps / step|
|1|1|1|32 microsteps / step|

#### current limit
Current Limit = VREF × 2


### TMC2100
See reference page [RepRap TMC2100](http://reprap.org/wiki/TMC2100)  
 
#### Hardware configuration
Remove ALL the jumpers under the location where we are going to install each of the SilentStepSticks. This is 1/16 microstepping in case of a normal stick, then the SilentStepSticks will interpolate this to achieve up to 1/256 microstepping.  
  
Set the Vref at 0.8V, measuring with a multimeter between the trimmer cursor and ground. Increase the value if the motor doesn't move smoothly or decrease it to reduce the hissing noise.   
  
#### Firmware configuration  
The original SilentStepSticks, and their clones, based on the Trinamics TMC2100 chip might require inverted motor direction compared to the A498x and the DRV8825. In case of the axis move in the wrong direction modify the following lines accordingly  

`#define INVERT_X_DIR true // DELTA does not invert`  
`#define INVERT_Y_DIR true`  
`#define INVERT_Z_DIR true`  
  
Update the steps/mm to use 1/16 micro-stepping (1/256 is achieved by the driver via interpolation). Something along the following line
  
`#define DEFAULT_AXIS_STEPS_PER_UNIT   { 16*200.0/(20*2), 16*200.0/(20*2), 16*200.0/(20*2), 16*200.0 * 25/11 /(5.9*3.14159) }`



 




