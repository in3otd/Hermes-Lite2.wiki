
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








