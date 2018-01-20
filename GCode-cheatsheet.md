This is a list of the most useful commands to fine-tune and troubleshoot of your 3D printer. Refer to Marlin web page for the full list of the GCodes supported by the firmware.  

## Autocalibration of delta printer, [G33](http://marlinfw.org/docs/gcode/G033.html)
Send the command to probe the exact tower height, the end-stop offset, and the tower's angle.

`G33`  

## Automatic bed leveling, [G29](http://marlinfw.org/docs/gcode/G029-abl.html)
Send the command with no arguments to run the bed autoleveling routine.   

## PID tuning, M303
Run the PID autotuning routine on the nozzle E at temperature S performing C cycles. Use a temperature setting close to the one of the filaments in use.

`M303 E0 S200 C8` 
  
## Cold extrusion, M302
Disable cold extrusion checking to calibrate the extruder without the need to heat up the hotend.  
    
`M302         ; report current cold extrusion state`  
`M302 P0      ; enable cold extrusion checking`  
`M302 P1      ; disable cold extrusion checking`  

## Fan control, M106
Turn on/off and set the speed of one of the fan.
  
`M106 [P<index>] [S<speed>] ; set fan speed (0-255)`  
`M107 ; turn off fan`

## Get current position, M114
Send the command with no arguments to obtain the current position of the axes.

## Bed probe position, M851
Set the position of the bed probe with respect to the nozzle.

`M851 Z0.65    ; set the Z of the probe`
