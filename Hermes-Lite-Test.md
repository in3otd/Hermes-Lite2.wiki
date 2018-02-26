# Hermes-Lite 2.0 Test and Programming 

This page covers initial test and programming of an assembled Hermes-Lite 2.0. An Ohm meter and Raspberry Pi are required.

# Before Applying Power

## Visual Inspection

Look for any obvious solder shorts or bridges, misaligned components, or poorly soldered components. In particular, check for tiny balls of solder near or in between the fine pitched leads of U2, U4, U6 and U7.

## Power Supply Shorts

With an Ohm meter, please check that there are no shorts (>500 Ohm) between the following points labeled in the photograph.

 * +3V3 and GND
 * +2V5 and GND
 * +1V2 and GND
 * Vbias and GND
 * Vsupply and GND
 * Vop and GND
 * Vpa and GND
 * +3V3 and +2V5
 * +3V3 and +1V2
 * +2V5 and +1V2

![](pictures/rpi/hl2b5topwithpwr.jpg)

# Program and Test with Raspberry Pi

## Install Raspberry Pi Image

 1. Download and unzip the custom Raspberry Pi Image from [Google Drive](https://drive.google.com/open?id=1Z3Q8rhqF2H5BDtb_nST1jLiF-YQICKX4).
 1. Copy the Raspberry Pi Image to an SD card, size 4GB or larger. [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) works well. See the [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/installation/installing-images/) for more details.


## Setup Raspberry Pi

 1. Insert the SD card with custom Raspberry Pi Image into your [Raspberry Pi 3 Model B](https://www.elecrow.com/raspberry-pi-3-model-b-p-1647.html).
 1. Connect keyboard, mouse, monitor, power supply and ethernet cable to your Raspberry Pi. Leave the other end of the ethernet cable free. It will connect directly to the Hermes-Lite 2.0. No router or switch is necessary.

 ![](pictures/rpi/rpi1.jpg)

## Connect Raspberry Pi to Hermes-Lite 2.0

[YouTube Video](https://www.youtube.com/watch?v=iOxb9QwSIJU) of the connection process.

 1. Use two [5 or 6 pin jumper cables](https://www.elecrow.com/6pin-dualfemale-jumper-wire-200mm-p-463.html) to connect the Raspberry Pi to the Hermes-Lite 2.0.
 * First row:

| Raspberry Pi Header Pin | Hermes-Lite 2.0 CN1 Pin | 
| -------------:| -----:|
| 40 | 1 |
| 38 | 3 |
| 36 | 5 |
| 34 | 7 |
| 32 | 9 |
| 30 | NC (hangs over) | 

 ![](pictures/rpi/rpiconnect1.jpg)
 ![](pictures/rpi/rpiconnect3.jpg)
 ![](pictures/rpi/rpiconnect2.jpg)

 * Second row:

| Raspberry Pi Header Pin | Hermes-Lite 2.0 CN1 Pin | 
| -------------:| -----:|
| 39 | 2 |
| 37 | 4 |
| 35 | 6 |
| 33 | 8 |
| 31 | 10 |
| 29 | NC (hangs over) |

 ![](pictures/rpi/rpiconnect4.jpg)
 ![](pictures/rpi/rpiconnect6.jpg)
 ![](pictures/rpi/rpiconnect5.jpg)

 * Connect Ethernet and Power to Hermes-Lite 2.0 as shown below. The Hermes-Lite 2.0 can use a [barrel connector 12V power supply](https://www.elecrow.com/12v2a-acdc-power-adapter-with-cable-p-683.html).

 ![](pictures/rpi/rpiconnect7.jpg)

## Execute Test Program on Raspberry Pi

[YouTube Video](https://www.youtube.com/watch?v=ZKLnnlEtApE) of test execution.

 1. Double-click on the desktop icon named Test.
 1. After about 1 minute, you will see "SUCCESS" printed in the terminal. 
 1. Close the terminal window by clicking on the top-right X.
 1. Remove this Hermes-Lite 2.0 and make connections to a new Hermes-Lite 2.0 unit and rerun the test program.

 **IMPORTANT: If programming and test do not complete, remove power from Hermes-Lite 2.0 unit quickly. Do not leave powered up for a long time (>5 minutes) without proper programming.**

