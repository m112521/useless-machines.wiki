1. Download grbl and add to Arduino/libraries
2. Open config.h and change homing order for axis:

By default Z-axis homes first, and then X and Y at the same time. (You can free one of the homing pins by using only  one pin for both X and Y, but homing in 2 cycles one after another)

```c++
// this is default setup
#define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.
#define HOMING_CYCLE_1 ((1<<X_AXIS)|(1<<Y_AXIS)) 

// cahnge this way for 2-axis machine
#define HOMING_CYCLE_0 ((1<<X_AXIS)|(1<<Y_AXIS))    // REQUIRED: First move Z to clear workspace.
//#define HOMING_CYCLE_1 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time.
```
4. Set origin as (0,0) and positive axis values:

uncomment this line in config.h: 

```c++
HOMING_FORCE_SET_ORIGIN 
```

4. Open in Arduino IDE and upload: Examples/grbl/grbl_upload

5. Open Serial Monitor and home:

To launch homing enter $X for unlock and then $H for homing:
```bash
$X
$H
```
6. [ not sure ]Set axis directions and values direction (positive/negative) for axis, and also soft limints and travel distances and so on:

https://github.com/gnea/grbl/blob/master/doc/markdown/settings.md

```bash
$2=1
$3=0
```

6. Calculate steps per mm for each axis using formula:
```bash
steps_per_mm = (steps_per_revolution*microsteps)/mm_per_rev
```
**steps_per_revolution** is a charactiristic of stepper motor - usually equal to 200
microsteps - look at CNC shield jumpers (it is either 1, 2, 4, 8, 16) Tip: Using high microstep values (e.g., 16) can reduce your stepper motor torque, so use the lowest that gives you the desired axis resolution and comfortable running properties.

**mm_per_rev** - measure traveled distance

Actually it is: 

steps_per_mm = steps_per_rev * microstepping / PI*D_of_pullye 
for my X =~71, for Y = 71


Then test axis move:

```bash
G
```

[img here]

7. Set GRBL params:

- steps per mm for X: 71
- for Y: 71
- max X:
- max Y:

8. Enter ? (add image here):

WCO -?, Ov-?, MPos-?
X0 is actually +2mm from Home, and Y0 is 1mm from Home

8. Add micro servo. Connect servo's S to Z+ on CNC Shield
use modified spindle_control.h/spindle_control.c (useless-machines/src/grbl_replace)

use this values to control min and max angle:

```c++
#define PEN_SERVO_DOWN     16      
#define PEN_SERVO_UP       31  
```



To lift servo or down use:

```bash
M3 S200
M5 S200
```

9. Add relay:
To turn on or off relay use:

```bash
M3 S1200
M5 S200
```


10. Add Spindle(DC-motor/Dremel) + Z-stepper + relay?:


11. Big servo: 

with separate power it kinda works with M3S200 once, but that's all


12. 