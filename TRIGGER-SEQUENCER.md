While `G.BTN` is useful it seems it would be difficult to create anything more complex than just a few buttons controlling a few things. Let's try something significantly more complex to both prove that it's possible and show that it can be done with just a few lines. Let's build a 6 track 16 step trigger sequencer!

We'll start with the foundation. We need to create 6*16 = 96 buttons. We have to make sure each button has a different id - if you execute `G.BTN` with an id that you already used for a different button you will lose that previous button. It's also a good idea to use ids that will allow us to find a button for a specific track and specific step, which we'll need later. Let's arrange ids by rows. First row (or track) will use buttons 1-16, second row - buttons 17-32 etc.

We already know how to create multiple buttons at once, but we can't use that op to create a grid of buttons, so we'll have to create it row by row. To do so we can take advantage of calling a script from a loop. Enter the following:

I:  
`L 1 6: SCRIPT 8`

8:  
`D + 1 * 16 - I 1`  
`G.BTN D 1 I 1 1 1 4 0`  
`G.BTNX 15 1 0 4 0`

Script 8 creates a row of buttons where `I` is used as the row number (and also our `y` coordinate), and `D` is set to the id of the first button in each row - 1, 17, 33 etc. Execute the Init script (by pressing F10) and try this with the grid - you should see the top 6 rows dimly lit, and you can press anywhere to turn that step on.

Now we need to make it move and update the outputs. We will use Metro script:

M:  
`Z WRAP + Z 1 1 16`  
`G.GBTN.L 1 4 4`  
`L 1 6: SCRIPT 7`

`Z` is the current step incremented on each Metro tick (`WRAP` makes sure it stays within the 1..16 range). We will cover `G.GBTN.L` later when we talk about groups, for now let's just say it will change the background level on all buttons to 4. We are using our trick with a loop calling another script again - the actual work is done in script 7, which is executed for each row:

7:  
`D + Z * 16 - I 1`  
`TR I G.BTN.V D`  
`G.BTN.L D 8`

We are using our formula again to calculate the button id based on row number, but this time we will also add `Z` to find the button that corresponds to the current step. We update the corresponding trigger output based on the button state - this will work as a gate sequencer, if you prefer triggers replace the 2nd line with `IF G.BTN.V D: TR.P I`. The last line contains a new op - `G.BTN.L`, which sets the background level for the specified button, so that we can see which step we are on at the moment. 

Try it now - at this point it's already a fully working 6 track sequencer done in only 10 lines! We could easily make it into 8 track sequencer by changing the loops above to `L 1 8`, but we're saving the last 2 rows for extra functionality. Let's use row 7 to jump to any step.

But first we need to find ids that haven't been used yet. Since we used 1-96 for the sequencer itself the next available id is 97. For certain things (sequencers being a good example) it helps following a simple scheme - in our case let's just count buttons row by row, starting from the left. So the first row will be buttons 1-16, the next row 17-32 etc. For the leftmost column the first buttons will have ids of 1, 17, 33, 49, 65, 81, 97, 113. You certainly don't have to follow this scheme for other scenarios - do what makes scripts easier.

Back to row 7 - open the Init script and add the following:

`G.BTN 97 1 7 1 1 0 4 1`  
`G.BTNX 15 1 0 0 0`

This creates a row of momentary buttons assigned to script 1, which we edit to contain the following:

`M.RESET`  
`Z - G.BTNI 96`  
`G.GBTN.L 1 4 4`  
`L 1 6: SCRIPT 7`  

The last 2 lines are responsible for updating the outputs - they are exactly the same the Metro script uses. The first 2 lines reset the Metro timer and set Z to the position determined by the id of the last pressed button (since row 7 button ids are 97 - 112 we need to subtract 96).

You can try it now but to save on replugging let's just add the rest, starting with track mutes. We'll use 6 left buttons in row 8 for that. Add 2 more lines to the Init script:

`G.BTN 113 1 8 1 1 1 4 0`  
`G.BTNX 5 1 0 4 0`  

change 7 to:

`D + Z * 16 - I 1`  
`A G.BTN.V + 112 Z`  
`IF A: TR.P I G.BTN.V D`  
`IF A: G.BTN.L D 8`  

--

I:  
`G.BTN 128 16 8 1 1 1 4 2`

2:  
`M.ACT G.BTN.V 128`

One improvement that could be made is having a different background level for different sections. This is what groups allow us to do.

**next: [[GROUPS]]**