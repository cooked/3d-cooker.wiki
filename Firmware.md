The printer runs on Marlin 1.1.4 firmware. The list of the 3D Cooker main configuration parameters is provided below. See [Configuring Marlin](http://marlinfw.org/docs/development/configuration.html) for the full list of available options.  

### Select MKS control board   
  
`#define BOARD_MKS_13`

### Select ATC Semitec 104GT-2 hotend thermistor (used by e3d-v6 and e3d-lite)   
  
`#define TEMP_SENSOR_0 5` 

### Set printer geometry
This section contains some geometrical specifications of the printer. The single most important value is the resulting length of the diagonal arm, from center to center of the spherical joints. The value to fill in for DELTA_DIAGONAL_ROD parameter is:
* 253 mm, for the model T with 245mm-long carbon tubes
* 258 mm, for the model T with 250mm-long carbon tubes
* 338 mm, for the model B with 330mm-long carbon tubes
  
`#define DELTA_AUTO_CALIBRATION`  
`#define DELTA_CALIBRATION_RADIUS 108.625`  
  
`#define DELTA_PRINTABLE_RADIUS 125.0`  
`#define DELTA_DIAGONAL_ROD 338.0`  
`#define DELTA_RADIUS 181.253`  
`#define DELTA_HEIGHT 300.00`  

### Configure endstop  
  
`#define USE_ZMIN_PLUG`  
`#define USE_XMAX_PLUG`  
`#define USE_YMAX_PLUG`  
`#define USE_ZMAX_PLUG`  

`#define ENDSTOPPULLUPS`  
  
`#define Z_MIN_ENDSTOP_INVERTING true`  
`#define X_MAX_ENDSTOP_INVERTING false`  
`#define Y_MAX_ENDSTOP_INVERTING false`  
`#define Z_MAX_ENDSTOP_INVERTING false`  
  
### Configure motion and extrusion. 
Use the [Prusa calculator](http://www.prusaprinters.org/calculator/) with:  
32 microsteps, 20 teeth, 1.8deg/step stepper motor
  
`#define DEFAULT_AXIS_STEPS_PER_UNIT   { 160, 160, 160, 760*1.1 }`  

Refer to the [Electronics section](https://github.com/cooked/3d-cooker/wiki/Electronics#stepper-drivers) for the configuration parameters of many common stepper drivers.

### Movement settings
Below are default values for a delta printer. Refer to <<calibration setting>> to see how to adjust these numbers for improved print quality or print speed.  
  
`#define DEFAULT_ACCELERATION          2000    // X, Y, Z and E acceleration for printing moves`  
`#define DEFAULT_RETRACT_ACCELERATION  2000    // E acceleration for retracts`  
`#define DEFAULT_TRAVEL_ACCELERATION   2000    // X, Y, Z acceleration for travel (non printing) moves`  

`#define DEFAULT_XJERK                 18.0`  
`#define DEFAULT_YJERK                 18.0`  
`#define DEFAULT_ZJERK                 18.0 // Must be same as XY for delta`  
`#define DEFAULT_EJERK                  5.0`  

### Configure Z probe  
  
`#define Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN`  
`// #define Z_MIN_PROBE_ENDSTOP`  
  
`#define FIX_MOUNTED_PROBE`  
  
`#define PROBING_HEATERS_OFF`  
`#define PROBING_FANS_OFF`  
  
`#define X_PROBE_OFFSET_FROM_EXTRUDER 0`  
`#define Y_PROBE_OFFSET_FROM_EXTRUDER 0`  
`#define Z_PROBE_OFFSET_FROM_EXTRUDER 0.5`  
`#define PROBE_DOUBLE_TOUCH`
  
`#define Z_MIN_PROBE_REPEATABILITY_TEST`  
  
### Configure inversions  
  
`#define INVERT_X_DIR true`  
`#define INVERT_Y_DIR true`  
`#define INVERT_Z_DIR true`  
  
`#define INVERT_E0_DIR true`  
  
### Configure homing  
  
`#define Z_HOMING_HEIGHT 4  // (in mm) Minimal z height before homing (G28) for Z clearance above the bed`  
  
`#define X_HOME_DIR 1`  
`#define Y_HOME_DIR 1`  
`#define Z_HOME_DIR 1`  

Set a relatively slow homing speed to prevent shocks when the carriages approach the tower top

`#define HOMING_FEEDRATE_Z  2000`

### Disable software end-stop (necessary during calibration to move to negative values, below 0.0) 
`//#define MIN_SOFTWARE_ENDSTOPS`
  
### Enable unlimited extrusion length
Comment out the following line  
`// #define PREVENT_LENGTHY_EXTRUDE`  

### Configure auto leveling  
  
`#define AUTO_BED_LEVELING_LINEAR`  
`#define GRID_MAX_POINTS_X 3`  
  
### Configure LCD
The 3DC has got no LCD.

### Configure host keep alive
Set the default interval of the keep-alive messages sent to the host to 10s 

`#define DEFAULT_KEEPALIVE_INTERVAL 10` 

If the host keep-alive functionality is enabled interval can be also adjusted at runtime with code M113  

`M113 [S<seconds>]`