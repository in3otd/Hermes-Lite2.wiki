# Build Notes 2.0beta2

These are notes to help those building the Hermes-Lite 2.0beta2 printed circuit board by hand.

## Schematics

You can find the latest Hermes-Lite 2.0 schematics on [www.hermeslite.com](http://www.hermeslite.com). For a Hermes-Lite 2.0beta build, please be sure you are using a schematic that says "Rev: 2.0beta2" in the lower right corner.

The schematic component prefix "DB" is used for any connector intended for a daughter board. These should only be stuffed as needed.

The schematic component prefix "B" is used for 0.1uF capacitors.

Sometimes it can be confusing finding schematic component's footprint on the PCB. The best way to do this is to use KiCAD. The KiCAD files can be found [here](https://github.com/softerhardware/Hermes-Lite2/tree/master/hardware/hl). It is easiest to just clone or create a zip file of the Hermes-Lite2 project directly from github. Also, enlarged PDFs of the [front silkscreen](https://github.com/softerhardware/Hermes-Lite2/raw/master/hardware/hl/frontsilk.pdf) and [back silkscreen](https://github.com/softerhardware/Hermes-Lite2/raw/master/hardware/hl/backsilk.pdf) are also available.

## BOM

Hermes-Lite 2.0beta2 builders must procure all required parts on their own. There are two build options:
 * Standard which includes QRP PA, digital bias, TR relay, low power RF/PA switch, high current 9V supply and instrumentation slow ADC
 * No PA which only includes low power RF output

You can find both BOMs [here](https://github.com/softerhardware/Hermes-Lite2/tree/master/hardware/hl/bom). Please be sure that the BOM says 2.0beta2 at the top of the first page.

The BOMs include links to Mouser or Digi-Key sources for the part line items. There also may be group members who have created sharable shopping carts. Please check the [Hermes-Lite Google Group](https://groups.google.com/forum/#!forum/hermes-lite) for the latest details.

At the end of the BOM is a list of all components that should be omitted in your build. It may be helpful to go over this list and cross out these components on your printout of the schematics.

It can be helpful to build a Hermes-Lite 2.0 by blocks where each block is tested as it is completed. The schematic pages are grouped into such blocks.

## Power Supply

The power supply schematic page contains the title "Power" in the lower right corner. The components on this page can be assembled first.

### Option: Low or High Current 9V Supply for Driver

In standard builds using the onboard AFT05MS003 QRP PA, the PA shares a high current 9V power with the driver. This is U8 and the surrounding components. For this option, J6 must remain open but J20 must be shorted.

In no PA builds or PA builds that use a final LDMOS device using 12V or higher, a lower current 10V supply is provided for the driver. This is U12 and the surrounding components. For this option, J6 must be shorted and J20 must be open.

### Option: LVDS and Ethernet Bank Voltages

The ethernet interface or LVDS IO pins may be set to 2.5 or 3.3 V logic. This is done by selecting FB27 or FB28 and FB29 or FB30 for installation. To reduce current consumption and noise, please select 2.5V for all builds. This is what has been tested so far. Be very careful not to install both ferrite beads as that will short your 3.3V and 2.5V supplies together!

### Option: Switching Power Supply Synchronied by FPGA

There is an option for the FPGA to generate the switching power supply clocks. This is to provide a mechanism to move any spurs possibly created by the power supply. For now, the firmware is not using this option. J2, J11 and J19 must be shorted. R13, R16 and R47 may be left open.

### Issues and Required Modifications

The connector CN2 has a dual purpose footprint to support a terminal block connector or power pole connector. The power pole connector holes are too small on the 2.0 beta2 boards so only the terminal block connector is supported. You may also solder wires directly to the power input connections.

Some early versions of the schematics have the values of R14 and R15 swapped. R14, the resistor in parallel with C19, must be 10K. R15 must be 20K.

Some early version of the BOM specify a part for U1 with the wrong width. This EEPROM must be 3.9mm or 150 mils wide. For example, manufacturer part number S25FL116K0XMFI041 should work.

VPA+ is currently set to 9.44V. This may be slighly high for SWR ruggedness of the AFT05MS003 transistors in the PA. I have recently lowered this to just below 9V by replacing R46 with 1.5K and 75 Ohm resistors in series for 1.575K total. Other standard values of R19 and R46 that should produce near 9V are 16.2K/1580Ohm, 16.9K/1650Ohm, 17.8K/1740Ohm, 15.8K/1540Ohm and 15.4K/1500Ohm.

### Testing

Before powering up, check that there are no shorts between the 1.2V, 2.5V, 3.3V, VPA+ and external power input with an Ohm meter. Also use an Ohm meter to check that there is continuity to the proper power supply through all installed ferrite beads.

Connect a 11 to 15V power supply and measure that the voltages produced are correct. DB9, DB12 and DB14 may be used to measure 3.3, 1.2 and 9V respectively. Measure 2.5V at the terminal of C25.


## FPGA

There is no single schematic sheet for the FPGA, but once the power supply is verified working, the FPGA may be installed. Also, please install FPGA LEDs D2,D3,D4,D5 and R74,R73,R72,R71 found on the schematic "Hermes-Lite Input Ouput" to use as test indicators.

### Options

There are currently no options for the FPGA build.

### Issues and Required Modifications

There are no issues or required modifications for the FPGA build.

The FPGA LEDs are very bright. The resistance of R71-R74 may be increased.

### Testing

Download the .jic LED test bitfile found [here](https://github.com/softerhardware/Hermes-Lite2/tree/master/firmware/tests/leds/bitfiles) to test initial life of the FPGA. First connect your Altera Blaster to CN1. Align the key on the Altera blaster plug with the silkscreen for CN1 on the PCB. The firmware download procedure is as described on the [Hermes-Lite 1.22 Firmware Wiki](https://github.com/softerhardware/Hermes-Lite/wiki/Firmware).

This test is successful if the programming process completes and 2 of the 4 LEDs are lit.

## Ethernet

Proceed to install all components on the schematic sheet titled "Ethernet." It helps to install the MagJack, CN3, last as it can block access to some of the other smaller components. CN3 also prevents the PCB from laying flat. I installed standoffs in the four mounting holes so that I could lay the PCB flat on either side. 

### Options

In the future, J1 may be omitted to provide an extra free FPGA IO pin. For now, please install J1 as the current firmware senses when the ethernet PHY is out of reset.

### Issues and Required Modifications

The LEDs on the jack are dim. The values of R30 and R31 are set for 3.3V Veth but we are running at 2.5V. 220 or 250 Ohm resistors may be substituted. Care must be taken as we have a limited current budget for the 2.5V supply. More experimentation is required.  

Only gigabit ethernet is currently supported. Future plans are to be able to switch fromm 1000Mb/s to 100Mb/s ethernet.  

### Testing

Using the same leds.jic bitfile as used for the FPGA test, you should see the 4 LEDs (D2,D3,D4,D5) count in binary. This confirms that the clock generated by the Ethernet PHY is reaching the FPGA.

Once the Ethernet PHY clock is confirmed, connect the HL2 to gigabit ethernet and download the [ethernet test firmware](https://github.com/softerhardware/Hermes-Lite2/blob/master/firmware/tests/ethernet/bitfiles/top.sof) to the FPGA. The HL2 should receive an IP address via DHCP and you should be able to ping your HL2.  


## Clock

Install all the required components in the BOM for the schematic sheet titled "Clock." The oscillator specified in the BOM is tricky to solder. Make sure the two center pads of the oscillator are not connected to one of the four outside pins. I used hot air to solder this.


### Option: No Versa Clock

Future builds may leave the entire clock circuitry off and instead populate X3 on the RF Frontend schematic. This will require changes to the firmware as the AD9866 must now double the clock frequency. Also, use of the AD9866 PLL may result in higher clock phase noise as discussed [here](https://github.com/softerhardware/Hermes-Lite/wiki/Clock-Phase-Noise). This option is not recommended for early builds.

### Option: Crystal for X2

There is an option to use a crystal for X2 instead of an oscillator. This can reduce costs. The Versa5 chip also has digitally programmable capacitors for a crystal so the frequency can be shifted without VCO. This option is not recommended for early builds.

### Option: VCO for X2

An alternate oscillator for X2 is a VCO. This requires the MCP4716 DAC to set the VCO voltage. This option is not yet supported in the firmware.

### Option: Bypass Versa5

Wires may be run from the oscillator directly to the RFFE_CLK to bypass the Versa5. This is not recommended for early builds.

### Option: External Clock

CL1 may be populated to support using an external synchronized clock. CL2 may be populated to drive and become another unit's external clock. This is for experiments with multiple synchronous transceivers. Firmware does not yet support this.

### Option: Recovered Clock

For LVDS communication, a recovered clock from the datastream may be used as a synchronous reference clock. This requires including J23 and J5. Firmware does not yet support this.

### Option: External I2C

DB1 may be populated to support attaching additional I2C devices.

### Issues and Required Modifications

None.

### Testing 

The test bitfile found [here](https://github.com/softerhardware/Hermes-Lite2/tree/master/firmware/tests/clock/bitfiles) should be downloaded to the FPGA. This will enable the Versa5 and set the proper PLL multiply and divide values. With a scope, you should see a 76.8 MHz digital clock on one pad of J22.  


## RF Frontend RX

## RF Frontend Low Power TX

## QRP Power Amplifier

## Input Output
