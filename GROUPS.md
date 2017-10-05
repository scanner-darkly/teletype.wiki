One of the most common tasks when programming a grid interface is updating a group of controls at once. In some cases this could be done with a loop, but loops are not always efficient or even possible. This is where groups can be very helpful. Every grid control belongs to one of the 8 groups. Whenever you initiate a control it will be assigned to the current group. We haven't used groups so far, but that simply means all our controls where assigned to group 0 - this is the default group for each new scene. To change the current group we use `G.GRP` op:

`G.BTN 0 1 1 1 1 1 0 0`  
`G.GRP 1`  
`G.BTN 1 2 1 1 1 1 0 0`  

In this example button 0 will be assigned to group 0, and button 1 will be assigned to group 1.

To demonstrate how groups can be useful let's create a group of radio buttons. Whenever one button is pressed whichever button was "on" before should be switch to "off" so that only one button is "on" at any given time. We could program it like this:

I:  
`G.BTX 0 0 0 1 1 1 4 1`  

1:  
`L 0 7: G.BTN.V I 0`  
`G.BTNV 1`

We define 8 buttons and assign them to script 1. In the script we first set the value for each button to 0 (so that it's "off") and then we set it to 1 for the last pressed button. Not too bad, but instead we could simply do:

1:  
`G.BTN.SW G.BTNI`  

`G.BTN.SW` is a convenient op that sets the value to 0 for all buttons in the group except the specified button (in our case, the last pressed button) which gets its value set to 1. This works if we have no other buttons, but if we do we can't use this op, as it would affect every button. To avoid that we could simply put our radio buttons into their own group.

Let's look at another example. In the [[trigger sequencer]] study we changed the background level for the buttons on the current step to a higher one, to highlight the step we're on. We also need to reset it back to normal level for the previous step. We could calculate what the previous step was, or use a variable to store it, but it's just easier to reset the background level for all buttons, and then set it to higher level for the current step. `G.GBTN.L` op lets us set the level for all buttons in the group. Since we didn't change the current group in the previous study all our buttons were in group 0, including the start/stop buttons and the track mutes. This means we couldn't use a different background level for the start/stop button, for instance, it would just get reset by `G.GBTN.L` op anyway. If we placed sequencer buttons in their own group, we could safely use `G.GBTN.L` without affecting other buttons.

Groups are also useful for creating paged interfaces, but before we try that we should talk about enabling and disabling controls. All controls can be enabled and disabled. When a control is disabled it's not shown and it can't receive input, but it keeps its properties. You can enable or disable a control by using `G.BTN.EN` and `G.FDR.EN` ops (when a control is defined with `G.BTN` or `G.FDR` it's automatically enabled). Groups also have a similar op `G.GRP.EN`. When a group is disabled, all the controls assigned to the group are disabled as well, same for enabling. This is a great way to create different pages as you can combine multiple controls and then show/hide them at once.

_to be continued with example_

***

### FADERS

### X/Y PAD

### GAME OF LIFE

### VISUALIZER

### SCENE MANAGEMENT

### TIPS AND TRICKS
control brightness with param knob  
radio buttons