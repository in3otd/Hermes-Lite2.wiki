# Build Notes 2.0beta3

These are notes to help with Hermes-Lite 2beta3 board bring-up and final assembly.

## Schematics

You can find the latest Hermes-Lite 2.0 schematics on [www.hermeslite.com](http://www.hermeslite.com). For a Hermes-Lite 2.0beta3 build, please be sure you are using a schematic that says "Rev: 2.0beta3" and is dated July 4, 2017 or later in the lower right corner.

The schematic component prefix "DB" is used for any connector intended for a daughter board. These should only be stuffed as needed.

The schematic component prefix "B" is used for 0.1uF capacitors.


## Visual Inspection

Visually inspect your board under magnification. Look for any obvious solder shorts or bridges, misaligned components, or poorly soldered components. 

## Power Shorts

Use an Ohm meter to verify that no short exists between any of the power supply measurement points shown below. Also verify that no short exist between any power supply measurement point and ground.

![](development/psshorts.png)

## Power Regulator Resistor

To screen for regulators which might produce a wrong output voltage, use an Ohm meter to measure the resistance across all the labeled resistors below. Use the positive probe on end of the resistor that is pointed to by the red arrow. Confirm that your measurements are similar to the measurements in the table below.

| Resistor   | Measured Resistance | 
| ------------- |-------------:|
| R14 | 6.7K |
| R15 | 6.9K |
| R11 | 9.4K |
| R12 | 8.7K |
| R19 | 15.8K |
| R46 | 1.8K |
| R91 | 2.6K |
| R102 | 1.4K |

![](development/psresistor.png)


## Modifications

For proper operation, there are several modifications necessary for the Hermes-lite 2beta3 boards.

### Reduce Gain of RF Preamp

To provide proper power input levels to the PA, R55 should be changed to a 120 Ohm resistor. This is a change made in beta2 that did not make it into the beta3 BOM. Future versions of the Hermes-Lite2 will use a 120 Ohm resistor for R55. For any builder not using the onboard PA and desiring 20 dBm low power out, a 75 Ohm resistor can be used for R55.

![](development/mod1.jpg)



### Add Resistors for Proper PE4259 Switching

According to [this application note](http://www.psemi.com/pdf/app_notes/an27.pdf), the PE4259 RF switches may require a discharge path to ground when blocking capacitors are used. Add 5K to 10K resistors from the PE4259 side of B70 and B77 to GND as shown in the picture below. The picture shows 10K resistors but 5K resistors will be used in later versions of the Hermes-Lite2. Use larger 0805 or 1210 size resistors to make this modification easier. Keep connections to the added resistors short as they are now part of the TX RF path.

![](development/mod2.jpg)


### Remove OpAmp from Current and Temperature Sense Paths

This is to be added. This modification is not required for correct operation or bias setting.





