### USAGE

Controls are referenced by ids. Buttons can use ids from `1` to `128`, faders can use ids from `1` to `64`. Controls can overlap, and presses are processed by all controls that include that grid button. `G.LED` and `G.REC` will be applied on top of everything else. 

Defining a control enables it. Disabling a control will hide it. Disabling a group disables all controls within that group. `G.LED` and `G.REC` cannot be disabled, instead they have to be cleared.

`x` and `y` specify the top left corner, `x` is the horizontal coordinate between `1` (left) and `16` (right),`y` is the vertical coordinate between `1` (top) and `16` (bottom). `w` and `h` are width and height. `level` is the brightness level between `0` (completely off) and `15` (the brightest). There are two special brightness levels: `-1` (dim) and `-2` (brighten).

A control can only belong to one group at a time. Operators that don't take groups as a parameter will use the currently selected group set with `G.GRP`.

For script parameter possible values can be `1-10`, where `9` is Metro and `10` is Init. Same script can be shared by multiple controls, in which case take advantage of the ops that give you the value or the id of the last control pressed.

***

### GENERAL

`G.RST`  
full reset (reset all controls to defaults, clear all LEDs, reset dim level)

`G.CLR`  
clear all LEDs

`G.DIM level`  
set dim level `0..14` (higher values dim more). to remove set to `0`

`G.ROTATE 1/0`  
rotate grid `180` degrees

***

### GROUPS

`G.GRP id`  
set the current group

`G.GRP.EN id 1/0`  
enable/disable a group

`G.GRP.RST id`  
reset all controls within a group to defaults

`G.GRP.SW id`  
switch a group (enable specified group, disable all others)

`G.GRP.SC id script`  
assign a script to a group

`G.GRPI`  
get the last group that received input

***

### LEDS / RECTANGLES

_to dim set level to -1_  
_to brighten set level to -2_  
_to clear set level to -3_  

`G.LED x y level`  
set LED to level

`G.LED.C x y`  
clear LED (same as using `G.LED` with level `-3`)

`G.REC x y w h fill border`  
draw a rectangle (use width or height of `1` for lines)

***

### BUTTONS

`G.BTN id x y w h latch level script`  
initialize a button in the current group and assign a script (`0` for no script)  
set `latch` to `0` for momentary, any other value for latching

`G.GBTN group id x y w h latch level script`  
same as above but with group parameter

`G.BTNX count x_inc y_inc even_level script_inc`  
create multiple buttons using the latest initialized button parameters  
script assignments incremented if `script_inc` is not `0`  (use `0` to use the same script)

`G.BTN.EN id 1/0`  
enable/disable

`G.BTN.V id value`  
get or set value. `1` means the button is pressed, `0` not pressed

`G.BTN.L id level`  
set level

`G.BTNI`  
get id of the last pressed

`G.BTNV`  
get value of the last pressed

`G.BTNL level`  
set level of the last pressed

`G.BTN.SW id`  
set value for specified button to `1`, set it to `0` for all others within the same group

`G.GBTN.V group value`  
set value for all buttons in the group

`G.GBTN.L group odd_level even_level`  
set level for all buttons in the group

***

### FADERS

`G.FDR id x y w h dir level script`  
initialize fader in the current group and assign a script (`0` for no script)  
set dir to `0` for horizontal, `1` for vertical

`G.GFDR group id x y w h dir level script`  
same as above but with group parameter

`G.FDRX count x_inc y_inc even_level script_inc`  
create multiple faders using the latest initialized fader parameters  
script assignment incremented if `script_inc` is not `0`  (use `0` to use the same script)

`G.FDR.EN id 1/0`  
enable/disable

`G.FDR.V id value`  
get/set value scaled to fader min max (set range with `G.GFDR.RN`)

`G.FDR.N id value`  
get/set value in grid units

`G.FDR.L id level`  
set background level

`G.FDRI`  
get id of last pressed

`G.FDRV`  
get value of last pressed scaled to fader min max

`G.FDRN`  
get value of last pressed

`G.FDRL level`  
set level of last pressed

`G.GFDR.V group value`  
set value for all faders in group

`G.GFDR.N group value`  
set value for all faders in group

`G.GFDR.L group odd_level even_level`  
set level for all faders in group

`G.GFDR.RN group min max`  
set range for fader values (by default `0..16383`)  
applies to all faders within that group

***

### X/Y PAD (work in progress)

`G.XYP`  
`G.GXYP`  
`G.XYPX`  
  
`G.XYP.EN`  
`G.XYP.LAT`  
`G.XYP.L`  
  
`G.XYP.X id index`  
`G.XYP.Y id index`  
  
`G.XYPI`  
`G.XYPN`  
`G.XYPX`  
`G.XYPY`  
`G.XYPL`  
  
***
 
### GAME OF LIFE (work in progress)

`G.GOL`  
`G.GGOL`  
`G.GOLX`  
  
`G.GOL.EN`  
`G.GOL.L`  
`G.GOL.V`  
`G.GOL.DENS`  
  
`G.GOL.CLK`  
`G.GOL.RND`  
`G.GOL.NEW`  
`G.GOL.RULES`  
`G.GOL.SHF`  