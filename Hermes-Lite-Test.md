# Hermes-Lite 2.0 Test and Programming 

This page covers initial test and programming of an assembled Hermes-Lite 2.0. An Ohm meter and Raspberry Pi are required.

# Before Applying Power

## Visual Inspection

Look for any obvious solder shorts or bridges, misaligned components, or poorly soldered components. In particular, check for tiny balls of solder near or in between the fine pitched leads of U2, U4, U6 and U7.

## Power Supply Shorts

With an Ohm meter, please check that there are no shorts (should measure >500 Ohm) between the following points labeled in the photograph.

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

 1. Download and unzip the custom Raspberry Pi Image from [Google Drive](https://drive.google.com/open?id=15pXUk9ipJmGmpdBDUlmyRJd_6WA-EqvG).
 1. Copy the Raspberry Pi Image to an SD card, size 4GB or larger. [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) or [Etcher](https://www.balena.io/etcher/) work well. See the [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/installation/installing-images/) for more details.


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

## Execute Program and Test on Raspberry Pi

Since the YouTube video was created, an additional 10cm wire has been added to the test to act as an antenna. See the next section for details on this antenna. Please also add this antenna during this Program and Test step. 

[YouTube Video](https://www.youtube.com/watch?v=ZKLnnlEtApE) of test execution.

 1. Double-click on the desktop icon named Program and Test.
 1. After about 1 minute, you will see "SUCCESS" printed in the terminal. 
 1. Close the terminal window by clicking on the top-right X.
 1. Remove this Hermes-Lite 2.0 and make connections to a new Hermes-Lite 2.0 unit and rerun the test program.

 **IMPORTANT: If programming and test do not complete, remove power from Hermes-Lite 2.0 unit quickly. Do not leave powered up for a long time (>5 minutes) without proper programming.**



# Retest with Raspberry Pi

If your unit has been programmed but needs to be retested, please follow this procedure.

To make the test more consistent, please connect a temporary receive antenna to the Hermes-Lite 2.0 unit during the test. This antenna is a 10cm single conductor copper wire with 3mm of insulation removed. For the test, insert the end with insulation removed into the PCB as shown below. 

![](pictures/rpi/rpiconnect8.jpg)
![](pictures/rpi/rpiconnect9.jpg)

For retest, you do not need to connect the wires from the Raspberry Pi to the Hermes-Lite 2.0. Only power and ethernet cable must be connected.

 1. Double-click on the desktop icon named Retest.
 1. After about 30 seconds, you will see "SUCCESS" printed in the terminal. 
 1. Close the terminal window by clicking on the top-right X.
 1. Remove this Hermes-Lite 2.0 and power, connect the next Hermes-Lite 2.0, apply power and run Retest


