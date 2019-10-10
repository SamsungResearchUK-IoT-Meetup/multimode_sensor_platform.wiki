# Welcome to the Multimode Sensor Platform
This WiKi will get you up and running with the Multimode Sensor Platform. This is based on IoT sensors connected to the [Pyboard D](https://pybd.io/), running a [Micro Web Server](https://github.com/jczic/MicroWebSrv) to communicate with the devices on the board. The project will also expose an [Augmented Reality](https://en.wikipedia.org/wiki/Augmented_reality) (AR) User Interface (UI) to the device. So if your mobile device supports Web XR then you should be able to follow along.

## Python Virtual Environment
First things first. Before cloning the repo you should setup a python virtual environment so that nothing used in this project will inter-fear with anything else you are working on. If you are new to setting up python virtual environments go to our [Python Setup Wiki](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/wiki/Python-Setup) page and follow the instructions.

## Tools – Terminal
To use MicroPython you don't have to install any IDE. There is also a guide to getting some tools installed and setup with your pyboard. The pyboard setup guide takes you through running the **repl**, installing RSHELL, copying python files and running code directly from the repl. Here is the [Micropython Setup](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/wiki/Micropython-Setup) guide. You can also use minicom or picocom, if you are more familiar with these tools.

## Hardware
The hardware needed for the Multimode Sensor Platform is as follows:

  1. MicroPython pyboardD [PYBD-SF2-W4F2](https://store.micropython.org/product/PYBD-SF2-W4F2) (will work with SF3 and SF6 as well)
  2. MicroPython adapter [WBUS-DIP68](https://store.micropython.org/product/WBUS-DIP68) for connecting external sensors 
  3. MicroPython SensorTile [TILE-SENSA](https://store.micropython.org/product/TILE-SENSA) with temperature, humidity, light and RGB-LED 
  4. Micro-USB to USB cable for connecting your pyboard to your machine
  5. To add more sensors to the platform a PIR-Sensor can be added to the hardware setup
**need a pic here**

## Software
Before you start setting up the microwebserver environment make sure your pyboard runs at least firmware version v1.10.
To find out which version is on your pyboard you can follow these steps:

### 1. Using firmware with threading
First make sure which firmware version runs on your pyboard D. To do this, you can type this command into the REPL:
 
    import os
    os.uname()

You should see an output like this

    (sysname='pyboard', nodename='pyboard', release='1.10.0', version='v1.10-182-gd43a2d351 on 2019-01-)

The release will tell you which firmware is currently running on the pyboard.
Check that your firmware supports threading. To do this try and import _thread on the REPL prompt:

```bash
   >>> import _thread
```
If you get an error with **ImportError: no module named '_thread'** continue with the section on updating your firmware.

#### Updating Firmware
If the firmware which runs on the pybaord doesn't support threating yet, you can download this [firmware image](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/tree/master/firmware) and install it onto your pyboard following these instructions: [Firmware-upgrade](https://github.com/micropython/micropython/wiki/Pyboard-Firmware-Update)
    
The MicroPython pyboard D doesn't need to be put manually into the dfu mode for upgrading the firmware.
Simply type **pyb.bootloader()** into the comand line of your console and follow the steps mentioned bellow.

    pyb.bootloader()

Your pyboard D is in dfu-mode, when you see the RGB-LED flashing red every second.

### 2. Installing the MicroWebserver on pyboardD
To get you up and running with the Mulitmode sensor platform, firstly you need to setup the [MicroWebserver](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/tree/master/microserver/web)
You can put the software onto your pyboard D with simply copying the files to your **PYBFLASH**

Now you have to make sure to start the MicroWebserver by typing into the REPL:

    import microWebSrv
    import start

The software for the microwebserver that goes on the pyboard D can be found [here]()



