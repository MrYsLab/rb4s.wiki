**Make sure that your program starts with a _Connect to rb4s server_ block, and that it is only called once, at the beginning of your program. **

After this block is called, the connection indicator should go from yellow to green. If it does not, make sure that the rb4s server is still running and that your computer is connected properly to RedBot.

Also, make sure, that the FirmataPlusRB sketch is loaded onto the RedBot main board as detailed [here](https://github.com/MrYsLab/rb4s/wiki/Uploading-FirmataPlusRB-to-the-RedBot-Controller-Board)

ScratchX programs do not send a signal to the extension when the Red Stop button in the editor is pressed. As a result, if you have a motor running when you press the stop button, it will continue to run. It is up to you, the programmer, to stop all motors if you wish to turn them off when the red button is pressed.

If a motor is running and you close the browser or tab that is running the ScratchX editor, a message is sent to the rb4s server, and it will shut any running motors off.

