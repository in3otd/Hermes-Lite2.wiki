
# Hermes-Lite2 Protocol

This protocol is based on the [original openHPSDR protocol](http://svn.tapr.org/filedetails.php?repname=OpenHPSDR+Main&path=%2Ftrunk%2FDocumentation%2FUSB_protocol_V1.58.doc). It is intended to remain compatible with a core subset of the openHPSDR protocol such that the Hermes-Lite2 may operate in basic mode with standard openHPSDR software.

## Data from PC to Hermes-Lite2

### Interpretation of Original Protocol Command & Control

| Command & Control | Bits | Description |
| ------------- | ------------- | ----- |
| C0 | [7:1] | ADDR[6:0] |
|    | [0] | MOX (1 = active, 0 = inactive) |
| C1 | [7:0] | DATA[31:24] |
| C2 | [7:0] | DATA[23:16] |
| C3 | [7:0] | DATA[15:8]  |
| C4 | [7:0] | DATA[7:0]   |


### Base Memory Map

This table shows the Hermes-Lite2 memory map for the 128 words of original openHPSDR configuration space. For added memory locations ADDR>=0x18, Hermes-Lite2 requires that values only be written by software on change. Software may use the write acknowledge described later to confirm that the write occurred. For locations ADDR<0x18, writes of the same value can be sent repeatedly as in the original openHPSDR protocol.

Please refer to the [original openHPSDR protocol](http://svn.tapr.org/filedetails.php?repname=OpenHPSDR+Main&path=%2Ftrunk%2FDocumentation%2FUSB_protocol_V1.58.doc) when adding or repurposing locations. As of version 1.58, openHPSDR defines uses for addresses from 0x00 up to and including 0x11. 

| ADDR | DATA    | Description |
| ---- | ------- | ----------- |
| 0x00 | [25:24] | Speed (00=48kHz, 01=96kHz, 10=192kHz, 11=384kHz) |
| 0x00 | [23:17] | Open Collector Outputs on Penelope or Hermes |
| 0x00 | [12] | Hardware AGC (0=off, 1=on) |
| 0x00 | [11] | LNA Gain MSB, to be changed |
| 0x00 | [10] | VNA fixed RX Gain (0=-6dB, 1=+6dB) |
| 0x00 | [6:3] | Number of Receivers (0000=1 to max 1011=12) |
| 0x00 | [2] | Duplex (0=off, 1=on) |
| 0x01 | [31:0] | TX1 NCO Frequency in Hz |
| 0x02 | [31:0] | RX1 NCO Frequency in Hz |
| 0x03 | [31:0] | If present, RX2 NCO Frequency in Hz |
| 0x04 | [31:0] | If present, RX3 NCO Frequency in Hz |
| 0x05 | [31:0] | If present, RX4 NCO Frequency in Hz |
| 0x06 | [31:0] | If present, RX5 NCO Frequency in Hz |
| 0x07 | [31:0] | If present, RX6 NCO Frequency in Hz |
| 0x08 | [31:0] | If present, RX7 NCO Frequency in Hz |
| 0x09 | [31:24] | Hermes TX Drive Level
| 0x09 | [23] | VNA mode (0=off, 1=on) |
| 0x09 | [19] | Onboard PA (0=off, 1=on) |
| 0x09 | [18] | Q5 switch external PTT in low power mode |
| 0x09 | [15:0] | VNA reserved |
| 0x0a | [22] | PureSignal (0=disable, 1=enable) |
| 0x0a | [4:0] | LNA[4:0] |
| 0x12 | [31:0] | If present, RX8 NCO Frequency in Hz |
| 0x13 | [31:0] | If present, RX9 NCO Frequency in Hz |
| 0x14 | [31:0] | If present, RX10 NCO Frequency in Hz |
| 0x15 | [31:0] | If present, RX11 NCO Frequency in Hz |
| 0x16 | [31:0] | If present, RX12 NCO Frequency in Hz |
| 0x20 | [31:24] | I2C1 cookie, must be 0x06 to write |
| 0x20 | [23] | I2C1 stop at end (0=continue, 1=stop) |
| 0x20 | [22:16] | I2C1 target chip address |
| 0x20 | [15:8] | I2C1 control |
| 0x20 | [7:0] | I2C1 data |
| 0x21 | [31:24] | I2C2 cookie, must be 0x06 to write |
| 0x21 | [23] | I2C2 stop at end (0=continue, 1=stop) |
| 0x21 | [22:16] | I2C2 target chip address |
| 0x21 | [15:8] | I2C2 control |
| 0x21 | [7:0] | I2C2 data |
| 0x2b | [31:24] | Predistortion subindex |
| 0x2b | [19:16] | Predistortion |
| 0x7f | [31:0] | Extended Write Data |


### Additional Command and Control

Since the Hermes-Lite2 does not include an audio codec, there is no use for the audio data sent to the Hermes-Lite2. The first stereo audio sample pair, <L1><L0><R1><R0>, as described in the openHPSDR specification, occurs immediately after the 32-bit DATA word in a frame. This 32-bit word is repurposed for Hermes-Lite2 use as follows:

 * [31:24] WTAG
 * [23:0] EADDR 

The write tag, WTAG, is a tag assigned by software to identify this write. It is returned to the PC if the write occurs as described later.

The extended address, EADDR, is the location to which the extended write data, base address 0x7f, will be written. This reserves space for possible future expansion. The extended address space does not overalp with the base address space. The extended memory map will be added as needed.


### I2C

To save FPGA resources but provide general write access to I2C, low-level commands are created in software for the I2C as specified in the memory map.


#### Bias

Bias voltages are set via I2C2. Bias[7:0] is an 8-bit value. A value of 0xff is the lowest bias voltage in the range. A value of 0x00 is the highest. There are 256 linear steps. The actual bias range depends on the PA implemented.

During experimentation or initial current measurement, set the volatile value. Once a user picks a final bias value, set the nonvolatile value. The nonvolatile value is only loaded at the next power cycle.

##### Set Bias0 Volatile Value
I2C2 = 0x06a800vv where vv is bias0[7:0]

##### Set Bias0 Nonvolatile Value
I2C2 = 0x06a820vv where vv is bias0[7:0]

##### Set Bias1 Volatile Value
I2C2 = 0x06a810vv where vv is bias1[7:0]

##### Set Bias1 Nonvolatile Value
I2C2 = 0x06a830vv where vv is bias1[7:0]


## Data from Hermes-Lite2 to PC

### Interpretation of Original Protocol Command & Control

| Command & Control | Bits | Description |
| ------------- | ------------- | ----- |
| C0 | [7:3] | RADDR[4:0] |
|    | [2] | Dot |
|    | [1] | Dash |
|    | [0] | PTT |
| C1 | [7:0] | RDATA[31:24] |
| C2 | [7:0] | RDATA[23:16] |
| C3 | [7:0] | RDATA[15:8]  |
| C4 | [7:0] | RDATA[7:0]   |

### Base Memory Map

| RADDR | RDATA    | Description |
| ---- | ------- | ----------- |
| 0x00 | [24]  | RF ADC Overload |
| 0x00 | [7:0] | Firmware Version |
| 0x01 | [31:16] | Temperature |
| 0x01 | [15:0] | Forward Power |
| 0x02 | [31:16] | Reverse Power |
| 0x02 | [15:0] | Current |

### Write Acknowledge

The Hermes-Lite2 returns WTAG in first Mic/Line sample M1 position. This tag identifies the last write seen by the Hermes-Lite2. Software confirms a write succeeded by assigning a tag to a write and then seeing that that tag was returned by the Hermes-Lite2. If the Hermes-Lite2 needs to send more return packets before a new write is received, it will repeat the last tag. An alternate behavior could be to only return a tag once, and then use the null tag 0. Software would not use 0 as a real tag.
