It might seem it would be difficult to create anything more complex than just a few buttons or faders controlling a few things. Let's try something significantly more complex to both prove that it's possible and show that it can be done with just a few lines. Let's build a 6 track 16 step trigger sequencer!

We'll start with the foundation. We'll use the top 6 rows as 6 tracks with 16 steps each. Each step is a separate button. We already know the op to create multiple buttons at once - `G.BTX`. Open the Init script and add the following:

I:  
`G.BTX 0 0 0 1 1 1 4 0 16 6`

As a reminder, the parameters are `id x y w h latch level script columns rows`. We are creating a 16x6 block of 1x1 latching buttons starting with the top left corner (coordinates 0,0), the background level of 4 and no script assigned to them. Execute the Init script (by pressing `F10`) and give it a try with the grid - you should see the top 6 rows dimly lit, and you can press anywhere to turn that step on. The buttons don't do anything yet - we didn't even assign a script to them. That's because for sequencer functionality we don't actually need to trigger any actions when steps are changed, we just need to know their state (if they're "on" or "off") for the current sequencer step. Let's store the current step in variable `Z` and use the Metro script to update the step and update the outputs accordingly:

M:  
`Z WRAP + Z 1 0 15`  
`G.GBTN.L 1 4 4`  
`L 0 5: Y I; SCRIPT 8`

We increment `Z` and use `WRAP` so that it goes back to step 0 after step 15. We will cover `G.GBTN.L` later when we talk about groups, for now let's just say it will change the background level on all the buttons to 4. The last line doesn't do anything yet but it will when we make script 8 update the output for a row indicated by variable `Y`, and then our loop will do it for each of the 6 rows:

8:  
`D + Z * 16 Y`  
`TR + Y 1 G.BTN.V D`  
`G.BTN.L D 8`

Here we update a trigger output for row `Y` (row 0 corresponds to trigger 1 etc, so we add 1) based on the corresponding button state. To do so we need to find the button id for a given row (`Y`) and a given step (`Z`). As you recall we used `G.BTX` to create 6 rows of 16 buttons. We used id 0 for the first button. `G.BTX` increments ids sequentially, row by row. So in the first row we have buttons 0..15, in the 2nd row we have buttons 16..31 and so on. To find our button we need to add the current step (`Z`) and 16 for each row after the first one. That's exactly what the formula in the first line does.

Once we have the id we can update the corresponding output based on the button state. This will work as a gate sequencer as the output will stay on for the whole step duration, if you prefer triggers replace the 2nd line with `IF G.BTN.V D: TR.P + Y 1`. 

The last line contains a new op - `G.BTN.L`, which sets the background level to 8 for the specified button, so that we can see which step we are on at the moment. We don't have to change the level of the previous step back to 4 - we already did it in the Metro script (by setting it to 4 for all the buttons).

Try it now - at this point it's already a fully working 6 track sequencer done in only 7 lines! We could easily make it into an 8 track sequencer by changing the loops above to `L 0 7`, but we're saving the last 2 rows for extra functionality. Let's use row 6 to jump to any step.

But first we need to find ids that haven't been used yet. Since we used 0-95 for the sequencer itself the next available id is 96. Open the Init script and add the following:

`G.BTX 96 0 6 1 1 0 4 1 16 1`  

This creates a row of momentary buttons assigned to script 1, which we edit to contain the following:

////////////

1:  
`Z - G.BTNI 96`  
`G.GBTN.L 1 4 4`  

The last 2 lines are responsible for updating the outputs - they are exactly the same as in the Metro script. The first 2 lines reset the Metro timer and set `Z` to the position determined by the id of the last pressed button (since the row 7 button ids are 97 - 112 we need to subtract 96). The jump will happen on the next step, if you want it to be immediate add these 2 lines:

`M.RESET`  
`L 0 5: SCRIPT 7`  

You can try it now but to save on replugging let's just add the rest, starting with track mutes. We'll use 6 left buttons in row 8 for that. We already used buttons 1-112 so the next available id is 113. Add one more line to the Init script:

`G.BTX 113 1 8 1 1 1 4 0 6 1`  

change lines 2&3 in script 7 to:

`A G.BTN.V + 112 I`  
`TR I * A G.BTN.V D`  
`IF A: G.BTN.L D 8`  

`A` will have the mute button state for track `I` (button id for track 1 mute is 112, for track 2 - 113 and so on), so if the button is pressed the output will get updated, otherwise it'll be muted (if you're doing the trigger version replace the 2nd line above with `IF A: TR.P I G.BTN.V D`).

Finally, let's add a start/stop button. We'll use the rightmost button in row 8 for that. The next available id is 119 but let's use 128 instead. You are free to choose whichever ids work best but it helps having a consistent convention - in our case we've been using sequential ids where ids increment horizontally left to right, row by row:

1..16  
17..32  
...  
113..128  

We're not using ids 113-127 yet but if we want to use them later having this consistent identification will help us remember where each button is located and what each button does.

Initialize the start/stop button in the Init script by adding the following:

`G.BTN 128 16 8 1 1 1 4 2`

It's assigned to script 2 which simply updates `M.ACT` based on the button state:

2:  
`M.ACT G.BTN.V 128`

That's it - a 6 track 16 step trigger/gate sequencer with a start/stop button, jump to step and individual track mutes, initialized in 4 lines and functionality taking another 12 lines. That leaves enough room to add more features - as an exercise, try using a trigger input as a reset, add a button to switch direction, another to quantize jumps, control the rate with the `PARAM` knob or clock it externally. 

Another improvement that could be made is having a different background level for different sections. This is what groups allow us to do.

_see the trigger sequencer in action: https://www.instagram.com/p/BXCbE1sgS-D_  
_download the full scene here: https://raw.githubusercontent.com/scanner-darkly/teletype_lib/master/grid/tt00.txt_

**next: [[GROUPS]]**