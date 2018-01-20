# Hand-Installed Components and Add-Ons

Hermes-Lite 2 components not installed by the assembly house are marked DNI (Do Not Install) on the schematic. Some of these components must be hand installed to complete the Hermes-Lite 2. Some may be installed to enable optional functionality. This page documents these hand installed components. 

## TX Transmit Balun

T3 must be hand installed to complete the onboard PA. Two cores have been tested:

 * [B62152A4X30](https://octopart.com/search?q=B62152A4X30)
 * [BN43-202](http://www.kitsandparts.com/toroids.php)

The B62152A4X30 core conducts and there have been problems when using enamel wire with this core. Use wire with high temperature insulation (PFTE/FEP) with this core. Some options are:

 * FEP wire Junkosha AF04B050 (SA)
 * [7*0.2 ptfe wire](https://www.wires.co.uk/acatalog/cu_sp_ptfe.html)
 * [Solid silver wire 22AWG FPE](https://www.ebay.com/p/solid-silver-wire-22-awg-fpe-insulation-teflon-dielectric-500-feet/1740729388?_trksid=p2047675.l2644)

Transformer pin-out

![Transformer pin-out](https://16866925358202169909.googlegroups.com/attach/1f88eb60d259e/HL2_T3_Pinout.png?part=0.1&view=1&vt=ANaJVrFwHcHf8wDTA-xdOmmv181VZXEIM-VjgffyhN9AmVC1zaCby-qLDoPVcDLcWnSPzR5CX3w6wI_KaBxgTURHSFh4B1XSEu6jv6WbhwtH2PxI1gWw7OM)

## RF and Clock Connectors

There are various RF and clock connectors which may be installed depending on which (if any) external clock options are desired and which companion filter card is used. These are prefixed on the schematic with RF or CL. The expectation is that most builders will use edge mount SMA connectors.

[CONSMA003.062](https://octopart.com/search?q=CONSMA003.062&start=0) has a round base and may be used when a chassis end plate with a round hole.

[CON-SMA-EDGE-S](https://octopart.com/search?q=CON-SMA-EDGE-S&start=0) is a less expensive option but has a square base.

For the least expensive option, standard vertical SMA connectors, such as [these](https://www.aliexpress.com/item/100-Pcs-Gold-copper-SMA-female-jack-Panel-Mount-PCB-Solder-Connector/32607809145.html) from AliExpress, may be used in edge mount configuration. This is my preferred choice. Search AliExpress and Ebay have a wide variety of SMA connectors that can work, including round base and those designed specifically for edge mount.

Standard vertical SMA connectors may also be used in vertical orientation with some overhang by inserting 3 of the pins in the RF1,RF2,RF3,CL1 or CL2 footprints.

The edge mount footprints are also wide enough to accommodate BNC edge mount connectors like the [031-6009](https://octopart.com/search?q=031-6009&start=0). If these are used, it is expected that only RF1 and RF2 (no RF3) and only CL1 or CL2 use this part as the BNC connectors are larger and there is not enough room for the connecting BNC cables.

The optional uFL connectors on the Hermes-Lite2 are designed to use part [73412-0112](https://www.adafruit.com/product/1661). Although a surface mount part, it may be hand soldered.

## Transmit/Receive Relay

The relay K2 may be installed to use the Hermes-Lite 2 with inline lowpass filters for transmit or to support some companion filter cards. Compatible relays are:

 * [EC2-ENU](https://octopart.com/search?q=EC2-3NU)
 * [NA-3W-K](https://octopart.com/search?q=NA-3W-K)

There may be other compatible relays on AliExpress or Ebay with a common footprint. Note that a lower 3.3V is used for K2 on the Hermes-Lite 2.

## 0.1 Inch Daughter Board Connectors

Throughout the Hermes-Lite 2 schematic, there are connectors prefixed with DB. Common 0.1 inch connectors may be used as needed in these locations. For DB1, DB12 and DB13, there is enough room allocated for a ribbon cable connector to be used. In many places, Arduino stackable headers may be used. Besides AliExpress and Ebay, a good variety of 0.1 inch connectors may be found at [Pololu](https://www.pololu.com/category/19/connectors).

## Power Connector and Supply

A 2.1mm center pin 5.5mm outer diameter barrel connector is included by default at the front of the Hermes-Lite 2. A similar footprint at the rear is available for an alternate power connector. Both power supply connector footprints support these components:

 * [PJ-102AH](https://octopart.com/search?q=PJ-102AH) or from [AdaFruit](https://www.adafruit.com/product/373)
 * [PJ-102BH](https://octopart.com/search?q=pj-102bh) for 2.5mm center pin
 * [OSTTC020162](https://octopart.com/search?q=osttc020162) for terminal block, installed sideways

TODO: Add power supply options

## Enclosure

The recommended and tested enclosure for the Hermes-Lite 2 is brand SZOMK model number AK-C-C12. A raw finish (no powder coating) is recommended for best thermal dissipation. These enclosures are available from AliExpress, Ebay and Amazon. Equivalent enclosures can be found by searching for "55*105*150 aluminum" or "55*106*150 aluminum" on Google. Different permutations of 55*105*150 and substituting x for * will lead to more hits. Note that some makers specify this enclosure at 106mm width and others at 105mm width. Some sources are:

 * [Amazon](https://www.amazon.com/15010555mm-5-94-12-16inch-Electronic-Enclousure-Amplifier/dp/B00ZOM3BUK) raw aluminum
 * [Ebay](https://www.ebay.com/itm/Aluminium-Enclosure-Box-for-Electronic-Instrument-DIY-Project-150-106-55mm-/172974561580?var=&hash=item284616592c) unknown finish
 * [AliExpress](https://www.aliexpress.com/store/product/10-pieces-silver-color-hot-selling-aluminum-industrial-case-for-electronics-pcb-size-55-106-150/505449_32589228296.html)

## Programmer

Early adopters of the Hermes-Lite 2 will need an [Altera USB Blaster](https://www.ebay.com/itm/altera-Mini-Usb-Blaster-Cable-For-CPLD-FPGA-NIOS-JTAG-Altera-Programmer/200943750380?hash=item2ec92e4cec:g:YyMAAOSw0fhXieqQ) programming cable to update the FPGA firmware. These are available from many sources found if one searches for [Altera USB Blaster](http://lmgtfy.com/?q=altera+usb+blaster). 

## Hardware

There are 5 larger mounting holes on the Hermes-Lite 2 PCB. The four near each corner are for optional mounting in custom enclosures. The one near the PA is to provide some mechanical pressure between the PCB and the enclosure slot to improve thermal dissipation. All five holes are drilled 3.3mm diameter for standard fit of M3 size hardware. Only M3 screws with smaller heads, such as [cheesehead](http://www.metrication.com/engineering/fastener.html), should be used at the four corners as there is limited clearance. Other similar hardware, including M2.5, M2 or imperial, may be used. 

A [countersunk](http://www.metrication.com/engineering/fastener.html) M3 screw is recommended to provide the mechanical pressure for thermal dissipation. This requires drilling a countersunk hole in your enclosure, but can be done in a way that keeps the bottom of the enclosure flat and smooth. Apply some thermal grease on the bottom edge of the PCB near the PA that contacts with the enclosure to further improve thermal dissipation. 





