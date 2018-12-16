## Frame
The printer is composed of [3D printed parts](https://github.com/cooked/3d-cooker/tree/master/printed-parts) and off-the-shelf components. The complete list of the off-the-shelf elements is provided in the [BOM](http://www.wrecklab.com/tyrion/)     

### Motor mount
| Q.ty | Part |
|-|-| 
| 1 | [3D printed motor mount](https://github.com/cooked/3d-cooker/blob/master/printed-parts/frame_corner_motor.stl) | 
| 1 | NEMA 17 stepper motor |
| 1 | GT2 20 teeth pulley |
| 4 | M3x10 DIN 912 screws |
| 12 | M5x8 low-profile screw |
| 12 | M5 hammer nut |
| 1 | KW11-B switch |

NOTE - The bill of material is for a single motor mount. You need to build 3 of them.  

<img src="https://github.com/cooked/3d-cooker/wiki/img/corner_motor.png" width="500px">

Mount the pulley on the stepper motor shaft, making sure one of the set screws of the pulley presses against the flat side of the motor shaft. Also be sure that the pulley is flush to the end of the shaft.  
Fix the stepper motor to the support with M3 screws (use an allen key through the holes on the back of the motor support).  
Place the M5 screws and nuts as shown in the video, but do not tight them, so that the alluminum extrusions can slide in place.  
  
### Motor base  
| Q.ty | Part |
|-|-| 
| 3 | motor mount fully assembled | 
| 6 | 20x20 330mm OpenVSlot extrusion |

<img src="https://github.com/cooked/3d-cooker/wiki/img/motor_base.png" width="500px">

Join extrusions and corners together to form a triangular shape. Tighten all the screws making sure they "turn and lock" in place inside the slot.  

### Idler mount  
| Q.ty | Part |
|-|-| 
| 1 | [3D printed idler mount](https://github.com/cooked/3d-cooker/blob/master/printed-parts/frame_corner_idler.stl) | 
| 1 | GT2 idler pulley |
| 1 | M5x25 DIN 912 screw |
| 1 | M5 nut |
| 12 | M5x8 low-profile screw |
| 12 | M5 hammer nut |

<img src="https://github.com/cooked/3d-cooker/wiki/img/corner_idler.png" width="500px">


### Idler base 
| Q.ty | Part |
|-|-| 
| 3 | idler mount fully assembled | 
| 6 | 20x40 330mm OpenVSlot extrusion |

<img src="https://github.com/cooked/3d-cooker/wiki/img/idler_base.png" width="500px">

Join extrusions and corners together to form a triangular shape. Tighten all the screws making sure they "turn and lock" in place inside the slot.

### Towers  
| Q.ty | Part |
|-|-| 
| 1 | motor base assembled | 
| 1 | idler base assembled | 
| 3 | 20x40 750mm OpenVSlot extrusion |

<img src="https://github.com/cooked/3d-cooker/wiki/img/frame.png" width="500px">

Place the idler base on a flat surface. Insert the 20x40 towers into the corner pockets. Make sure the towers slide in completely and touch the bottom of the pockets.  
Place the motor base on the top of the towers and push it down evenly so that the towers slide into the pocket completely.  
Tighten all the corner screws paying attention that the frame remains as straight as possible.  
  
The main body of the printer is now complete.   

## Motion

### Carriage
| Q.ty | Part |
|-|-| 
| 1 | [3D printed carriage body](https://github.com/cooked/3d-cooker/blob/master/printed-parts/carriage_body.stl) | 
| 3 | VSlot mini wheel |
| 3 | M5x16 DIN 912 screw |
| 3 | M4x10 DIN 912 screw |
| 3 | 10mm M4 steel ball |

<table style="width:100%">
  <tr>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/carriage_front.png"></td>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/carriage_back.png"></td> 
  </tr>
</table>

The towers of the printer frame are a structural element as well as the rails for the printer motion system. The carriage is designed such that it grabs the sides of the tower with the wheels precisely fitting into the V-slot. This guarantees a very smooth motion with the minimum amount of components.
First snap fit the M3 nut on the back of the carriage, this is needed to fix the belt lock (next section). 
Mount the 2 threaded steel balls fixing them with the M4 screws (put Loctite on the thread to prevent the screw to come off in case of vibrations).
Using the M5 screws mount 2 wheels on one side of the carriage, then snap the carriage on the tower, and mount the remaining wheel. Make sure the wheel is well inside the groove before tightening it.  

### Timing belt lock  
| Q.ty | Part |
|-|-| 
| 1 | [3D printed carriage belt lock](https://github.com/cooked/3d-cooker/blob/master/printed-parts/carriage_lock.stl) | 
| 1 | M3x12 DIN 912 screw |
| 1 | M3x10 DIN 912 screw |
| 1 | M3 nut |

<table style="width:100%">
  <tr>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/carriage_belt_lock_side.png"></td>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/carriage_belt_lock_back.png"></td> 
  </tr>
</table>

With the carriage in place cut the timing belt to length and mount it going around the motor pulley and the idler pulley. The free ends of the timing belt are secured inside inside the belt lock as shown in the pictures above. The teeth of the timing belt face each other preventing the belt to slip off the lock.

<table style="width:100%">
  <tr>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/carriage_assembled_front.png"></td>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/carriage_assembled_side.png"></td> 
  </tr>
</table>
 
### Arm  
| Q.ty | Part |
|-|-| 
| 1 | 8x6 245mm carbon fiber tube |
| 2 | 6x13 magnet rod |

<table style="width:100%">
  <tr>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/arm_detail.png"></td>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/arm_section.png"></td> 
  </tr>
</table>

The arm assembly is very simple. Wet with Loctite the inside of the tube and slide one magnet in. To make sure the magnet is at the right depth use the 10mm sphere attached to the magnet when you slide it in, and let glue cure (rotate the sphere to prevent it to stick).
Repeat for the other end of the carbon fiber tube. 

## Effector
| Q.ty | Part |
|-|-| 
| 1 | [3D printed effector base](https://github.com/cooked/3d-cooker/blob/master/printed-parts/effector_base.stl) |
| 1 | [3D printed effector tower](https://github.com/cooked/3d-cooker/blob/master/printed-parts/effector_tower.stl) |
| 1 | [3D printed effector collar](https://github.com/cooked/3d-cooker/blob/master/printed-parts/effector_collar.stl) | 
| 6 | 10mm steel balls |
| 6 | M4x10 DIN 912 screw |
| 1 | M3x40 DIN 912 screw |
| 2 | M3x30 DIN 912 screw |
| 1 | M3x20 DIN 912 screw |
| 3 | M3 nut |

<table style="width:100%">
  <tr>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/effector_base.png"></td>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/effector_tower.png"></td> 
  </tr>
</table>

Mount the 6 spheres on the effector base using M4x10 screws (use Loctite on the threads to prevent the screw to come off in case of vibrations).  
Mount the effector tower pivoting around the M3x40 screw and nut, then take the metal part of the hotend (assemble them according to E3D-online instructions) and slide it in place into the tower making sure the cables are facing the correct side (notch on the tower) and the hotend collar is even with the tower top. 

<table style="width:100%">
  <tr>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/effector_hotend.png"></td>
    <td><img src="https://github.com/cooked/3d-cooker/wiki/img/effector_fan.png"></td> 
  </tr>
</table>

Lock the hotend collar using the M3x30 screws and nuts, and check that the hotend is straight inside the tower.  
Mount the hotend cooling fan using the self tapping screws provided with the fan (no need for the fan duct).   
Mount the bed-probing microswitch using M2x15 self-tapping screws.  
Mount the 2 print cooling fans using M2x15 self-tapping screws.  
Mount the tower retaining spring using the M3x20 screw and nut.  