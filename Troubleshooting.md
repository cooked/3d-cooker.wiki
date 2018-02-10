### Thermal Runaway error  
The Thermal Runaway error is caused by a drop in the hot-end temperature and triggers a disconnection of the OctoPi software from the printer. A possible cause of the temperature drop might be the excessive cooling in the firsts layers of the print (in particular when printing with cold bed).  

see https://github.com/MarlinFirmware/Marlin/issues/5341 

**Solution 1**  
Adjust the slicer cooling configuration to start the print with none or little cooling and to reach full speed around layer 5.  

**Solution 2**  
If solution 1 doesn't work it is possible to relax the Thermal Runaway parameters in Marlin Configuration_adv.h file, increasing the period or the hysteresis a larger averaging time
```c
#if ENABLED(THERMAL_PROTECTION_HOTENDS)
  #define THERMAL_PROTECTION_PERIOD 40        // Seconds
  #define THERMAL_PROTECTION_HYSTERESIS 4     // Degrees Celsius
```
see https://github.com/MarlinFirmware/Marlin/issues/2857#issuecomment-164911597

**Solution 3**  
As a last resort disable Thermal Runaway Protection entirely.
