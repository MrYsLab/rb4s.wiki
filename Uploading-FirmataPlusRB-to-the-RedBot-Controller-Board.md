**_FirmataPlusRB_** is a custom enhanced version of StandardFirmata that is included with this distribution.
It provides support for:

1. Wheel Encoder Support
1. Accelerometer Support
1. Piezo tone generation.
1. Motor Control.
1. Mechanical bumper monitoring.
1. Line Follower monitoring.


It is distributed as a zip file. If you downloaded the pyamta_aio distribution from Github and extracted the files, you will find a libraries.zip file in the FirmataPlus directory. You can also directly download it [here](https://github.com/MrYsLab/pymata-aio/blob/master/FirmataPlus/libraries.zip). Click on the "view raw" button to download.

Open the Arduino IDE and select File/Preferences to determine your _sketchbook_ location. 

Close the Arduino IDE and extract the libraries.zip file into the sketchbook location directory.

Plug the RedBot Controller board into your computer using the USB cable.

Re-open the Arduino IDE. Select "Arduino Uno" from the Tools/Boards/Board Manager.

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/uno_ide.png)

From the Tools/Port menu, select the port for the RedBot Controller.

Select File/Examples/FirmataPlusRB/FiramataPlusRB and upload to your RedBot Controller Board.

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/firmataPlusRB.png)

Next, download and install rb4s.

