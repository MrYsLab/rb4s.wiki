#Install Python 3.5.x
###**Windows and Mac Users**

To install Python 3.5 or later, go to the [Python home page](https://www.python.org/), and download the 3.5.1 distribution for your operating system.

If you have Python 2.7 installed, you do not need to remove it. 

During the installation process, if there is a checkbox to add Python 3.5 to your path, make sure it is checked before proceeding with the installation.

![](https://github.com/MrYsLab/s2aio/blob/master/images/pythonInstall.png)

###**Linux Users:**
If you are using linux, here are the build and installation instructions

1. sudo apt-get update
1. sudo apt-get upgrade
1. sudo apt-get dist-upgrade
1. sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus
1. sudo apt-get install build-essential libncursesw5-dev libgdbm-dev libc6-dev
1. sudo apt-get install zlib1g-dev libsqlite3-dev tk-dev
1. sudo apt-get install libssl-dev openssl
1. cd ~
1. mkdir build
1. cd build
1. wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz
1. tar -zxvf Python-3.5.1.tgz
1. cd Python-3.5.1
1. ./configure
1. make
1. sudo make install

### **After Installation Verify The Python Version**

After installation, open a command window and type: **python -V**. You should see **Python 3.5.1** or something similar.
#Install the Arduino Integrated Development Environment
* [Click this link to go to the download page] (https://www.arduino.cc/en/Main/Software). 
![](https://github.com/MrYsLab/xideco/blob/master/documentation/images/arduino_dl1.png)

* For Windows users, click on "Windows Installer"
  * You may donate if you wish, but if not, click "Just Download".
![](https://github.com/MrYsLab/xideco/blob/master/documentation/images/arduino_dl2.png)

# Install pymata-aio. 
Installation instruction for pymata_aio can be found [here](https://github.com/MrYsLab/pymata-aio/wiki/Installation).

# Install txaio and autobahn libraries
In a command window (Linux users may need to use sudo pip3) type:

pip install txaio==2.1.0

pip install autobahn[asyncio]==0.10.4
