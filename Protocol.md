
# Hermes-Lite2 Protocol

This protocol is based on the [original openHPSDR protocol](http://svn.tapr.org/filedetails.php?repname=OpenHPSDR+Main&path=%2Ftrunk%2FDocumentation%2FUSB_protocol_V1.58.doc). It is intended to remain compatible with a core subset of the openHPSDR protocol such that the Hermes-Lite2 may operate in basic mode with standard openHPSDR software.

## Writes from PC to Hermes-Lite2

### Interpretation of Original Protocol Command & Control

| Command & Control | Bits | Description |
| ------------- | ------------- | ----- |
| C0 | [7:1] | ADDR[6:0] |
|    | [0] | MOX (1 = active, 0 = inactive) |
| C1 | [7:0] | DATA[31:24] |
| C2 | [7:0] | DATA[23:16] |
| C3 | [7:0] | DATA[15:8]  |
| C4 | [7:0] | DATA[7:0]   |

### New ADDR and DATA

ADDR[22:0] is a 23-bit write address and is formed by concatenating a 16-bit bank value, BANK[15:0] with 7 bits from the original protocol. ADDR[22:0] = {BANK[15:0],C0[7:1]}. It is specified so that when BANK = 0, the default, all addresses map to original openHPSDR command and control locations. The higher order address bits of BANK must be set by writing a memory mapped location as described in the memory map table. 

DATA[31:0] is a 32-bit data word that is written to ADDR. It is specified so that when ADDR maps to an original openHPSDR location, the data word is the original C1,C2,C3,C4 bytes concatenated. 

Writes are "fire and forget", as in the original protocol.

Addresses 0x000000 through 0x000017 may be written at any time. This is to support the "round robin" nature of the original protocol. Data need not be written in round robin fashion for the Hermes-Lite2. It is recommended that software only write address 0x000000 when no other writes are pending.

Addresses 0x000018 through 0x7fffff result in a firmware write when written to. They must only be written to by software when a value at that addresses must be changed. 

### Write Memory Map

This table will be filled in with all write locations active in the Hermes-Lite2. For now, locations mapping to original protocol locations are described as "Original" or "Reserved." 


| ADDR     | DATA    | Description |
| -------- | ------- | ----------- |
| 0x000000 | [31:0]  | Original |
| 0x000001 | [31:0]  | Original |
| 0x000002 | [31:0]  | Original |
| 0x000003 | [31:0]  | Original |
| 0x000004 | [31:0]  | Original |
| 0x000005 | [31:0]  | Original |
| 0x000006 | [31:0]  | Original |
| 0x000007 | [31:0]  | Original |
| 0x000008 | [31:0]  | Original |
| 0x000009 | [31:0]  | Reserved |
| 0x00000a | [31:0]  | Reserved |
| 0x00000b | [31:0]  | Reserved |
| 0x00000e | [31:0]  | Reserved |
| 0x00000f | [31:0]  | Reserved |
| 0x000010 | [31:0]  | Reserved |
| 0x000011 | [31:0]  | Reserved |
| 0x000018 |         | Seldom touched protected bits |
|          | [1]     | I2C2 1=unlock **0**=lock |
|          | [0]     | I2C1 1=unlock **0**=lock |
| 0x000019 | [1]     | TR 1=disable **0**=enable |
|          | [0]     | PA 1=enable **00**=disable |
| 0x000020 | [31:0]  | I2C1 |
| 0x000021 | [31:0]  | I2C2 |
| 0x00007f | [16]    | BANK 1=sticky **0**=apply for next write only |
|          | [15:0]  | BANK |


### I2C

To save FPGA resources but provide general write access to I2C, lowlevel commands are created in software for the I2C. These will be described in more detail later, but the format for setting bias voltages is given.


#### Bias

Bias voltages are set via I2C2. First, you must unlock I2C2. Then you write the following words to the I2C2 address to program a specific bias voltage. when done, lock I2C2.

Bias[7:0] is an 8-bit value. A value of 0xff is the lowest bias voltage in the range. A value of 0x00 is the highest. There are 256 linear steps. The actual bias range depends on the PA implemented.

During experimentation or initial current measurement, set the volatile value. Once a user picks a final bias value, set the nonvolatile value. The nonvolatile value is only loaded at the next power cycle.

##### Set Bias0 Volatile Value
I2C2 = 0x06a800vv where vv is bias0[7:0]

##### Set Bias0 Nonvolatile Value
I2C2 = 0x06a820vv where vv is bias0[7:0]

##### Set Bias1 Volatile Value
I2C2 = 0x06a810vv where vv is bias1[7:0]

##### Set Bias1 Nonvolatile Value
I2C2 = 0x06a830vv where vv is bias1[7:0]