[[grid operators]]

With grid/teletype integration you can use grid to visualize, control and execute teletype scripts. It's not a fixed UI with predefined functions, instead you can define your own UI using scripts. Special grid operators are provided for creating typical controls such as faders and buttons.

Since everything is scriptable, many different user interfaces are possible, adjusted for each scene's specific needs. Make your own sequencers. Switch between different pages with the param knob, or monome walk. You could even create a UI that reacts to changes in the patch as it unfolds - how about controlling brightness with an LFO?

**Important warning**: teletype is not able to provide sufficient power (even to smaller grids), so if you want to use this functionality you **must** use a [monome switch](http://monome.org/docs/modular/switch/) or some other way to power your grid externally (such as ext5v or the [offworld USB power](https://llllllll.co/t/offworld-2-usb-power-utility)).

## BASIC VISUALIZATIONS

Let's start with some basic drawing. Open the Metro script and enter the following command:

`G.REC 3 3 4 4 0 RRAND 1 15`

Make sure Metro is enabled (execute `M.ACT 1`), unplug the keyboard and connect the grid. You should see a 4x4 rectangle with a border that changes brightness on each metro tick.

Let's reconnect the keyboard (at this point you are realizing you'll be doing this a lot - not to worry, the grid visualization page which we'll cover in a bit will help to minimize the amount of switching). Edit the line and change it to the following:

`G.REC 1 1 4 4 0 RRAND 1 15`

If you plug in the grid again you should see another 4x4 rectangle partially covering the previous one. Even though we edited the first command the first rectangle is still there. That's because using `G.REC` is like painting on grid canvas - whatever was previously painted will remain until something is painted over, or until we clear the canvas.

Let's examine all the parameters of `G.REC`:

`G.REC x y w h fill border`

`x` and `y` are the coordinates for the rectangle's top left corner. `x` is the horizontal coordinate, starting with the leftmost column, and `y` is the vertical coordinate, starting with the top row. `w` and `h` are width and height. `fill` and `border` specify the brightness levels. As you can tell by the range we used for `RRAND` the possible range for brightness starts with 1 (the dimmest) and extends to 15 (the brightest). 0 will turn the corresponding LED completely off. 

How can we erase the first rectangle now? We could paint a couple of rectangles with the brightness level of 0 over the parts that are still visible, but sometimes it's just easier to clear everything and draw what you need again. To clear the canvas use `G.CLR` op. Please note that what you draw will not be saved with the scene - whenever a scene is loaded it starts with a blank canvas.

You can also draw individual LEDs:

`G.LED x y level`

There is no separate operator for lines - just use a rectangle with width or height of 1 (fill level is not used in this case).

Just by using these 3 operators you can now visualize your scene with the grid. For instance, you could make an LED blink whenever a script is executed, or draw rectangles with the size reflecting the value of a variable (`SCALE` op will be useful here to make sure it's scaled to the appropriate range).

Or you could do something more interesting - how about drawing rectangles with random coordinates and random size where each script uses a different brightness level?

## BUTTONS

Visualizing things is great, but we want to use grid to control things too. This is easy to do by using operators for grid controls. Grid controls are typical user interface elements such as buttons and faders.

The simplest way to understand how a control works is to try it. But first let's clear the Metro script and 
clear everything we painted in the previous study by executing `G.CLR`. Open the live edit page and execute the following:

`G.BTN 1 1 1 2 2 1 5 0`

That's a lot of parameters! Let's plug in the grid and see what this op does. You should see a dimly lit 2x2 square in the top left corner. Press on any buttons within that square - it will light up and stay lit until you press it again. You now have a button!

The button reacts to presses, but other than that it doesn't do anything. Let's change that. Execute the previous command but change the last parameter to 1:

`G.BTN 1 1 1 2 2 1 5 1`

Open script 1 and enter the following:

`TR 1 G.BTN.V 1`

Plug in the grid again and press on the button. Now when the button is on the trigger output 1 should go high, and when it's off it should go low. You can now generate gates from grid!

Let's examine the command:

`G.BTN id x y w h latch level script`

Some of these should look familiar, `x` and `y` are the coordinates and `w` and `h` are width and height. There is only one parameter for level - this is the level that will be used when the button is not pressed (for pressed it will always use the brightest level, 15). `latch` parameter controls the button behavior - when set to 0 it'll create a momentary button, any other value will make it a latching one.

But the most interesting parameter is `script` - this is the script that will get called whenever the button is pressed. This is how we can make scripts react to grid presses.

There is also `id` parameter - this is the button identifier. You have 128 buttons in total, numbered from 1 to 128. You will need this number if you want to change the button's parameters or if you need to get the button's current state. Let's take a look at the script again:

`TR 1 G.BTN.V 1`

We are setting the trigger output 1 to the current value of button 1. For buttons value is 1 when they're pressed and 0 when they are not pressed.

What if we want to add more buttons so that we can control all 4 trigger outputs? We could create 3 more buttons and assign them to scripts 2-4, which is not very efficient. Instead, let's assign them all to the same script. First, let's add the buttons:

`G.BTN 2 5 1 2 2 1 5 1`  
`G.BTN 3 9 1 2 2 1 5 1`  
`G.BTN 4 13 1 2 2 1 5 1`

Now change script 1 to this:

`TR G.BTNI G.BTNV`

If you try it with the grid now you should have 4 buttons controlling 4 outputs with one script. This is possible due to special shortcut ops: `G.BTNI` gives you the id of the last pressed button, and `G.BTNV` gives you its value (you could also use `G.BTN.V G.BTNI` for the latter but `G.BTNV` is shorter and easier to remember).

This is great, but we still had to use 4 commands to create 4 buttons. Since this is something we'd want to put in the Init script we want this to be as short as possible as well. This is where `G.BTNX` op will be handy - it creates multiple copies of the last created button. So we can replace this:

`G.BTN 1 1 1 2 2 1 5 1`  
`G.BTN 2 5 1 2 2 1 5 1`  
`G.BTN 3 9 1 2 2 1 5 1`  
`G.BTN 4 13 1 2 2 1 5 1`

with this:

`G.BTN 1 1 1 2 2 1 5 1`  
`G.BTNX 3 4 0 5 0`

With `G.BTNX` we're telling teletype to create 3 more buttons, each one shifted by 4 horizontally and 0 vertically. We also have a parameter for level (5) - this allows you to use different background levels for odd and even buttons. The last parameter is the script increment - here it's 0, which means buttons 2-4 will use the same script as button 1. If we wanted them to be assigned to scripts 2-4 instead we would set the script increment to 1.