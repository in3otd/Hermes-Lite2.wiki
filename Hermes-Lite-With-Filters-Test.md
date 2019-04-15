# Hermes-Lite 2.0 With Filters Test and Programming 

This page covers initial test and programming of an assembled Hermes-Lite 2.0 with N2ADR filter board. An Ohm meter and Raspberry Pi are required.


# Program and Test with Raspberry Pi

## Install Raspberry Pi Image

 1. Download and unzip the custom Raspberry Pi Image from NEW IMAGE TO BE POSTED.
 1. Copy the Raspberry Pi Image to an SD card, size 4GB or larger. [BalenaEtcher](https://www.balena.io/etcher/) works well. See the [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/installation/installing-images/) for more details.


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

 * Connect Ethernet and Power to Hermes-Lite 2.0 as shown below. The Hermes-Lite 2.0 can use a [barrel connector 12V power supply](https://www.elecrow.com/12v2a-acdc-power-adapter-with-cable-p-683.html) supplying at least 2A.

 ![](pictures/rpi/rpiconnect7.jpg)

## Connect Hermes-Lite 2.0 to N2ADR Filter Board

Connect the Hermes-Lite 2.0 to a N2ADR filter board using the small jumper card with 20x2 connector as seen in the picture below.

![](pictures/rpi/loopback.jpg)

Connect the attenuator with loopback cable as seen in the picture above. The attenuator is a common 2W 50Ohm DC-6GHz 30dB inline SMA coaxial attenuator. The one I used is marked as SMA-JK6G-30dB. Two sources for acceptable attenuators are [here](https://www.aliexpress.com/item/2W-SMA-DC-6GHz-Coaxial-Fixed-Attenuators-Frequency-6GHz-SMA-Fixed-Connectors/32956090844.html) and [here](https://www.aliexpress.com/item/2W-SMA-JK-Coaxial-RF-Attenuator-DC-to-6-0GHz-50ohm-1db-2db-3db-5db-6db/32889027071.html). It is important to use a *30dB* attenuator. 

The cable is a [common 10 to 20 cm SMA male to SMA male RG316 jumper pigtail](https://www.aliexpress.com/item/ALLiSHOP-SMA-Male-To-SMA-male-RG316-cable-assembly-Jumper-Pigtail-5cm-10-15-30-50cm/32948634584.html).

Shown below is a close up picture of the cable and attenuator.

![](pictures/rpi/attenuator.jpg)

## Execute Program and Test on Raspberry Pi

[YouTube Video](https://www.youtube.com/watch?v=ZKLnnlEtApE) of test execution.

 1. Double-click on the desktop icon named Program and Test.
 1. After about 2 minutes, you will see "SUCCESS" printed in the terminal and in the GUI program. 
 1. Close the program and terminal window by clicking on the top-right X.
 1. Remove this Hermes-Lite 2.0 and make connections to a new Hermes-Lite 2.0 with N2ADR filters and rerun the test program for the next unit.

 **IMPORTANT: If programming and test do not complete, remove power from Hermes-Lite 2.0 unit quickly. Do not leave powered up for a long time (>5 minutes) without proper programming.**

Below is the a successful run of the test program. Any failures will be reported in the GUI.

![](pictures/rpi/hl2setup.png)

More detailed test output is seen in the terminal window. An example is shown below.

![](pictures/rpi/hl2setupv.png)


# Retest with Raspberry Pi

If your unit has been programmed but needs to be retested, please follow this procedure.

For retest, you do not need to connect the wires from the Raspberry Pi to the Hermes-Lite 2.0. Only power and ethernet cable must be connected.

 1. Double-click on the desktop icon named Retest.
 1. After about 90 seconds, you will see "SUCCESS" printed in the terminal. 
 1. Close the program and terminal window by clicking on the top-right X.
 1. Remove this Hermes-Lite 2.0 and power, connect the next Hermes-Lite 2.0 with N2ADR filter board, apply power and run Retest


