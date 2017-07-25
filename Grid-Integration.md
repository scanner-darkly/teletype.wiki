[[grid operators]]

With grid/teletype integration you can use grid to visualize, control and execute teletype scripts. It's not a fixed UI with predefined functions, instead you can define your own UI using scripts. Special grid operators are provided for creating typical controls such as faders and buttons.

Since everything is scriptable, many different user interfaces are possible, adjusted for each scene's specific needs. Make your own sequencers. Switch between different pages with the param knob, or monome walk. You could even create a UI that would react to changes in the patch as it unfolds - how about controlling brightness with a random voltage?

**Important warning**: teletype is not able to provide sufficient power to even smaller grids, so if you want to try this you **must** use a [monome switch](http://monome.org/docs/modular/switch/) or some other way to power your grid externally (such as ext5v or the [offworld usb power](https://llllllll.co/t/offworld-2-usb-power-utility)).

## BASIC VISUALIZATIONS

Let's start with some basic drawing. Open the Metro script and enter the following command:

`G.REC 3 3 4 4 0 RRAND 1 15`

Make sure Metro is enabled (execute `M.ACT 1`) and reconnect the grid. You should see a 4x4 rectangle which is empty inside and whose border changes brightness on each metro tick.

Let's reconnect the keyboard (at this point you are realizing you'll be doing this a lot - don't worry, the grid visualization page which we'll cover in a bit will help to minimize the amount of switching). Edit the line and change it to the following:

`G.REC 1 1 4 4 0 RRAND 1 15`

If you plug the grid again you should now have another 4x4 rectangle partially covering the previous one. And even though we edited the first command the first rectangle is still there. That's because using `G.REC` is like painting on grid canvas - whatever was previously painted will remain until something is painted over, or until we clear the canvas.

Let's examine all the parameters of `G.REC`:

`G.REC x y w h fill border`

`x` and `y` are the coordinates for the rectangle's top left corner. `x` is the horizontal coordinate, starting with the leftmost column, and `y` is the vertical coordinate, starting with the top row. `w` and `h` mean width and height. `fill` and `border` specify the brightness levels. As you can tell by the range we used for `RRAND` the possible range for brightness starts with 1 (the dimmest) and extends to 15 (the brightest). 0 will turn the corresponding LED completely off. 

So how can we erase the first rectangle now? We could paint a couple of rectangles with the brightness level of 0 over the parts that are still visible, but sometimes it's just easier to clear everything and draw what you need again. To clear the canvas use `G.CLR` op. Please note that what you draw will not be saved with the scene - whenever a scene is loaded it starts with a blank canvas.

You can also draw individual LEDs:

`G.LED x y level`

There is no separate operator for lines - just use a rectangle with width or height of 1 (fill level is not used in this case).

Just by using these 3 operators you can now visualize your scene with the grid. For instance, you could make an LED blink whenever a script is executed, or draw rectangles with the size reflecting the value of a variable (`SCALE` op will be useful here to make sure it's scaled to the appropriate range).

Or you could do something more interesting - how about drawing rectangles with random coordinates and random size where each script uses a different brightness level?

## BUTTONS

Now, visualizing things is great, but we want to use grid to control things too. This is easy to do by using operators for grid controls. Grid controls are typical user interface elements such as buttons and faders.

The simplest way to understand how a control is to try it. But first let's clear the Metro script and 
clear everything we painted in the previous study by executing `G.CLR`. 