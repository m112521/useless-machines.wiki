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

To activate Z limit swiths commet this line (line 339 in config.h), because by default it is enabled:

```c++
// #define VARIABLE_SPINDLE // Default enabled. Comment to disable.
```
If Z, X&Y homing activated: S->+Z, V->GND
Sometimes this works: S -> SpnEn, V -> GND 

Also if Z is too mush micro it may requiere to increase homing pull-off:

```bash
$27=10
``` 
 
4. Set origin as (0,0) and positive axis values:

uncomment this line in config.h: 

```c++
HOMING_FORCE_SET_ORIGIN 
```

4. Open in Arduino IDE and upload: Examples/grbl/grbl_upload

5. Open Serial Monitor and home:

To launch homing enter `$X` for unlock and then `$H` for homing:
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
microsteps - look at CNC shield jumpers (it is either 1, 1/2, 1/4, 1/8, 1/16) Tip: Using high microstep values (e.g., 1?) can reduce your stepper motor torque, so use the lowest that gives you the desired axis resolution and comfortable running properties. Default MLA config works ok with 1/16 and 1/8 at max speeds, but higher microstepping values give noticible jitter and step skip(?). 

![microstepping](https://github.com/m112521/useless-machines/assets/85460283/d09e1468-595e-4bd9-841f-9ea365019792)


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

to print current settings enter `$$`:
```bash
# https://github.com/gnea/grbl/blob/master/doc/markdown/settings.md
```

to print hiddent settings (tool length, offsets etc) enter $#:
```bash
[G54:2.000,1.000,0.000] - X and Y offsets (WCO)
[G55:0.000,0.000,0.000]
[G56:0.000,0.000,0.000]
[G57:0.000,0.000,0.000]
[G58:0.000,0.000,0.000]
[G59:0.000,0.000,0.000]
[G28:0.000,0.000,0.000]
[G30:0.000,0.000,0.000]
[G92:0.000,0.000,0.000]
[TLO:0.000] - tool length offset
[PRB:0.000,0.000,0.000:0]
```

8. Enter ? to printcurrent machine status (position etc)

Depending on $10 status report mask settings, position may be sent as either:

- MPos:0.000,-10.000,5.000 - machine position or
- WPos:-2.500,0.000,11.000 work position

Set $10=1 to use MPos and $10=0 to use WPos

(add image here):

WCO (work coord offset) - is simply the sum of the work coordinate system, G92 offsets, and G43.1 tool length offsets.
WCO values don't change often during a job once set and only require intermittent refreshing 

**WPos  = MPos - WCO**  or  **MPos  = WPos + WCO**

![wcopmos](https://github.com/m112521/useless-machines/assets/85460283/b7d1daf5-ab98-434e-b168-b124d58e04b0)

Ov: N,M,L - Organized as feed, rapid, and spindle speed overrides in percent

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


10. Add Spindle(Dremel) + Z-stepper + relay:

Enable Z-homing:

```bash
#define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.
#define HOMING_CYCLE_1 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time.
```

To activate Z limit swiths commet this line (line 339 in config.h), because by default it is enabled:

```c++

// #define VARIABLE_SPINDLE // Default enabled. Comment to disable.
```
Calculate steps per mm: https://zalophusdokdo.github.io/StepperMotorsCalculator/en/index.html

Set Z step per mm:

```bash
$102=1600
```


11. Big servo: 

with separate power it kinda works with M3S200 once, but that's all


12. 