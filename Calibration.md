This section describes the procedures to calibrate and fine tune all the active parts of the printer. Before moving on, make sure to have completed the configuration steps of the control board described in the [Electronics](https://github.com/cooked/3d-cooker/wiki/Electronics) section.
Complete the tuning steps in the order below 

## Extruder calibration
TODO  
common drive-gears: http://reprap.org/wiki/Drive-gear

## Autocalibration of the printer geometry
From Pronterface, or similar software, launch the autocalibration procedure with the G33 code.
The iterative process will try to identify the real position of the towers (angle errors), of the end-switches (heigh errors), and the total printer height. 
Once the calibration is completed, follow the instruction in the command line and store the parameters in memory, or update them in the firmware and flash it again.

Verify the home position moving the nozzle 5mm above the bed
G1 X0 Y0 Z5 F6000  
then lower it gradually to Z0 in 1mm or .1mm manual steps.

Use a piece of paper to gauge the distance between the nozzle and the bed. If the nozzle is too high or too low on the bed, follow the steps in the next section to correct it.

## Calibration of the bed probe position
The bed probe offset can be changed in the firmware to fine tune the zero of the nozzle (Z0 position, above the bed, in particular).  
In general, the value of the bed probe offset depends on the particular hardware used as a probe. The 3D cooker uses a microswitch that is activated pushing the nozzle tip down onto the bed surface.  
The Z probe offset ideally corresponds to the stroke of the microswitch and it's a positive number (typically few 1/10mm). Because of this, the bed probe is in fact installed "above" the nozzle (see [probe above/below nozzle definition](https://github.com/MarlinFirmware/Marlin/issues/6734))


1. check the current Z_PROBE_OFFSET: `M851` (e.g. 0.75)
2. move the nozzle to zero: `G1 X0 Y0 Z0 F6000` 
3. check the clearance between the tip and the bed with a piece of paper
* reduce the Z_PROBE_OFFSET with: `M851 Z0.xx` (e.g. 0.65) if the nozzle is far above the bed
* increase the Z_PROBE_OFFSET with: `M851 Z0.xx` (e.g. 0.85) if the nozzle crushes down into the bed
4. move the nozzle to home: 
`G28`
5. repeat from point 2 till the clearance is right and the paper is scraping just a bit when sliding between the nozzle and the bed. 
6. store the value in the EEPROM: 
`M500` (and read to confirm `M501`)

## Auto bed leveling
The automatic bed leveling is the procedure used to compensate for uneven build surface. It works probing several points on the bed and calculating the Z delta with respect to the Z0 calibrated in the previous section.

This functionality must be enabled in firmware, configuring one of the available [automatic bed leveling algorithms](http://marlinfw.org/docs/features/auto_bed_leveling.html)  

The AUTO_BED_LEVELING_LINEAR with 7x7 probing grid works best for delta printers with tilted bed. In case of bumps on the build plate select AUTO_BED_LEVELING_BILINEAR
 
1. If you have a heated bed, heat it up to your average printing temperature
2. run auto bed leveling with G29 V4 (verbose output provides useful information during the process)
3. store with M500

Add the following line to the slicer pre-process code, after the G28 homing command to enable the levelling matrix:  
M420 S1  

NOTE 1: repeat the auto leveling every time you change the Z_PROBE_OFFSET  
NOTE 2: you can view the levelling matrix together with the enable/disabled flag with the command M420 V  
NOTE 3: The levelling matrix gets disabled after homing (no longer for Marling versions above 1.1.6)  
 
## Nozzle heater PID tuning

## Bed heater PID tuning
