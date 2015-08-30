Let's try a quick test program to make sure that everything is working.

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/quickTest.png)

The blocks on the left, connect ScratchX to the rb4s server, that [we started previously](https://github.com/MrYsLab/rb4s/wiki/Starting-rb4s).

After clicking on the Green Flag, the connection indicator should go from Yellow to Green, showing that the connection was successful. No motors should be turning at this point. 

Press the user button (_not the reset button!_) on the RedBot Controller Board. Both motors should briefly run and then stop. The center set of blocks monitors for the button press.

The right set of blocks monitors the wheel encoders for 30 ticks, and when that is detected, both motors are stopped, and the encoder counts are reset to zero.

If you press the button again, the entire sequence is repeated.

Now it is time for you to create your own Redbot Control program. For a detailed descriptions of the rb4s blocks, [click here](https://github.com/MrYsLab/rb4s/wiki) and visit the _**Scratch Block Reference**_ pages.