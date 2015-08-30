Open a command window and G\go to the directory where you created and installed the rb4s files in [this step](https://github.com/MrYsLab/rb4s/wiki/Installing-rb4s).

To start the program type:

`./rb4s.py`

or

`python3 rb4s.py`

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/commandWindow.png)

The program will announce the version of pymata_aio that is being used, the com port being used, and the number of pins found. In a short period of time, a web page will open in your default web browser to aScratchX warning dialog. 

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/warning.png)

Select "I understand" and the ScratchX editor should open.

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/blocks_not_connected.png)

The editor is not yet connected to rb4s, and to indicate that, the connection indicator, the circle  above the _Connect to rb4s_ block, is yellow.

rb4s works best with either Google Chrome or FireFox.

**Please note:** _If you are using Google Chrome, you may see warnings and error messages from the Browser. There is a bug in Chrome when interfacing to the Python webbrowser package. These messages can safely be ignored._

Now let's try out a [quick test program!](https://github.com/MrYsLab/rb4s/wiki/A-Quick-Test-Program)