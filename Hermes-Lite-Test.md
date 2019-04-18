# Hermes-Lite 2.0 Test and Programming 

This page covers initial test and programming of an assembled Hermes-Lite 2.0 with N2ADR filter board.


# Visual Inspection

Look for any obvious solder shorts or bridges, misaligned components, or poorly soldered components. In particular, check for tiny balls of solder near or in between the fine pitched leads of U2, U4, U6 and U7.

# Power Supply Shorts

With an Ohm meter, it is recommended to check that there are no shorts (should measure >500 Ohm) between the following points labeled in the photograph.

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

![](pictures/rpi/hl2b5topwithpwr,jpg)


# Program and Test with Raspberry Pi

## Install Raspberry Pi Image

 1. Download and unzip the [custom Raspberry Pi Image](https://drive.google.com/open?id=1ioBrAwMwL298I_pp6uMTGAmEzrTg4u-v).
 1. Copy the Raspberry Pi Image to an SD card, size 4GB or larger. [BalenaEtcher](https://www.balena.io/etcher/) works well. See the [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/installation/installing-images/) for more details.


## Setup Raspberry Pi

 1. Insert the SD card with the custom Raspberry Pi Image into your [Raspberry Pi 3 Model B](https://www.makerfabs.com/Raspberry-Pi-3-Model-B-ARMv8-with-1G-RAM.html ).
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

## Program

[YouTube Video](https://www.youtube.com/watch?v=ZKLnnlEtApE) of similar program and test execution.

 1.	Make sure the Hermes-Lite is connected to the Raspberry Pi as described previuosly.
 1. Turn power on to the Raspberry Pi.
 1. Once the Raspberry Pi has booted, turn power on to the Hermes-Lite 2.0.
 1. Double-click on the desktop icon labeled Program.
 1. After 20 to 30 seconds, you should see the message below in the terminal window.
    ```
    Exit code = 0... Success
    [RPi] closed JTAG
    SUCCESS: Final configure
    ```
 1. Close the terminal window by clicking on the top-right X.

 **IMPORTANT: If programming does not complete within 1 minute, remove power from Hermes-Lite 2.0 unit quickly. Do not leave powered up for a long time (>5 minutes) without proper programming.**


## Test

 1. If programming has completed successfully, double-click on the desktop icon labeled Test.
 1. Once the GUI opens, click Connect.
 1. Check to see that an IP address of 192.168.xxx.xxx was assigned.
 1. Click Test.
 1. The test will take approximately 90 seconds to execute. The longest part of the test is setting the bias. During that time, you will see messages in the text window just to the right of the Connect button.
 1. At the end of the test, any failing tests will be reported in the GUI as well as the terminal window. The final GUI for a successful passing unit is shown below.


![](pictures/rpi/hl2setup.png)

More detailed test output is seen in the terminal window. An example is shown below.

![](pictures/rpi/hl2setupv.png)

Once programmed, you may rerun the test step multiple times without reprogramming if you need to debug any failing tests.

When done programming and testing the Hermes-Lite 2.0, power off the Hermes-Lite and remove all connections. Connect the next Hermes-Lite to test and power it on. The Raspberry Pi can remain on the entire time.

