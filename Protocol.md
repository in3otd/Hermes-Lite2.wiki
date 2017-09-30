
# Hermes-Lite2 Protocol

This protocol is based on the [original openHPSDR protocol](http://svn.tapr.org/filedetails.php?repname=OpenHPSDR+Main&path=%2Ftrunk%2FDocumentation%2FUSB_protocol_V1.58.doc). It is intended to remain compatible with a core subset of the openHPSDR protocol such that the Hermes-Lite2 may operate in basic mode with standard openHPSDR software.

The Hermes-Lite2 will use Board_ID 0x07. 

## Data from PC to Hermes-Lite2

### Interpretation of Original Protocol Command & Control

| Command & Control | Bits | Description |
| ------------- | ------------- | ----- |
| C0 | [7] | | RQST |
|    | [6:1] | ADDR[5:0] |
|    | [0] | MOX (1 = active, 0 = inactive) |
| C1 | [7:0] | DATA[31:24] |
| C2 | [7:0] | DATA[23:16] |
| C3 | [7:0] | DATA[15:8]  |
| C4 | [7:0] | DATA[7:0]   |


### Base Memory Map

This table shows the Hermes-Lite2 64 word memory map. These 64 addresses correspond to the first 64 addresses of the original openHPSDR's 128 address space. Since only 17 addresses are currently in use by the original openHPSDR protocol, no existing funtionality is left uncovered. Instead of the full address space, Hermes-Lite2 repurposes C0[7] to serve as a request bit, RQST. If this bit is set, the Hermes-Lite2 will respond as described later. If this bit is not set, the Hermes-Lite2 will cycle through the standard openHPSDR responses as specified in the original protocol.

Please refer to the [original openHPSDR protocol](http://svn.tapr.org/filedetails.php?repname=OpenHPSDR+Main&path=%2Ftrunk%2FDocumentation%2FUSB_protocol_V1.58.doc) when adding or repurposing locations. As of version 1.58, openHPSDR defines uses for addresses from 0x00 up to and including 0x11. 

| ADDR | DATA    | Description |
| ---- | ------- | ----------- |
| 0x00 | [25:24] | Speed (00=48kHz, 01=96kHz, 10=192kHz, 11=384kHz) |
| 0x00 | [23:17] | Open Collector Outputs on Penelope or Hermes |
| 0x00 | [12] | Hardware AGC (0=off, 1=on) |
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
| 0x0a | [6] | See LNA gain section below |
| 0x0a | [5:0] | LNA[5:0] gain |
| 0x12 | [31:0] | If present, RX8 NCO Frequency in Hz |
| 0x13 | [31:0] | If present, RX9 NCO Frequency in Hz |
| 0x14 | [31:0] | If present, RX10 NCO Frequency in Hz |
| 0x15 | [31:0] | If present, RX11 NCO Frequency in Hz |
| 0x16 | [31:0] | If present, RX12 NCO Frequency in Hz |
| 0x2b | [31:24] | Predistortion subindex |
| 0x2b | [19:16] | Predistortion |
| 0x3b | [31:24] | AD9866 SPI cookie, must be 0x06 to write |
| 0x3b | [20:16] | AD9866 SPI address |
| 0x3b | [7:0] | AD9866 SPI data |
| 0x3c | [31:24] | I2C1 cookie, must be 0x06 to write |
| 0x3c | [23] | I2C1 stop at end (0=continue, 1=stop) |
| 0x3c | [22:16] | I2C1 target chip address |
| 0x3c | [15:8] | I2C1 control |
| 0x3c | [7:0] | I2C1 data |
| 0x3d | [31:24] | I2C2 cookie, must be 0x06 to write |
| 0x3d | [23] | I2C2 stop at end (0=continue, 1=stop) |
| 0x3d | [22:16] | I2C2 target chip address |
| 0x3d | [15:8] | I2C2 control |
| 0x3d | [7:0] | I2C2 data |
| 0x3f | [31:0] | Extended Write Data |


### LNA Gain

When bit 6 at address 0x0a is set, then LNA LNA[5:0] is passed directly to the AD9866 for full -12dB (0) to +48dB (60) gain range. When bit 6 is not set, Hermes backwards compatibility is selected. Only gain levels from -12dB to +20dB are available. The value LNA[4:0] is 32 bits of attenuation to match the Hermes, where 0 is no attenuation (+19dB) and 32 is maximum attenuation (-12dB). The Hermes has +20dB of gain by default which is attenuated by the step attenuator. Address 0x0a bit 5 selects whether the step attenuator is on (1) or off (0). If the step attenuator is off, the Hermes-Lite will default to +20dB of LNA gain. 

### Additional Command and Control

Since the Hermes-Lite2 does not include an audio codec, there is no use for the audio data sent to the Hermes-Lite2. The first stereo audio sample pair, <L1><L0><R1><R0>, as described in the openHPSDR specification, occurs immediately after the 32-bit DATA word in a frame. This 32-bit word is reserved for Hermes-Lite2 use as follows:

 * [31:24] Reserved
 * [15:0] EADDR 

The extended address, EADDR, is the location to which the extended write data, base address 0x3f, will be written. This reserves space for possible future expansion. The extended address space does not overlap with the base address space. The extended memory map will be added as needed.


### I2C
Command & Control 	Bits 	Description
C0 	[7] 	
	[6:1] 	ADDR[5:0]
	[0] 	MOX (1 = active, 0 = inactive)
C1 	[7:0] 	DATA[31:24]
C2 	[7:0] 	DATA[23:16]
C3 	[7:0] 	DATA[15:8]
C4 	[7:0] 	DATA[7:0]

To save FPGA resources but provide general write access to I2C, low-level commands are created in software for the I2C as specified in the memory map.

Hermes-lite looks for any change in band or mox and sends the change as an 8 bit byte. The change can occur from ptt, CW input, Band change or frequency excursion beyond a band edge. Hermes-lite will send an 8 bit byte to reflect the event. The user should program the PC radio software to send the appropriate information. Bit 7 is reserved to indicate the MOX and is set from ptt or CW keying. As an example if the filters are bandpass and used for both TX and RX, the data set in the PC Radio could be as follows.

| Transmit filters |  | Receive filters |
| ---------------- | - | -------------- |
|76543210   | Bits|     76543210       |  
|10000001 (160M) |     |00000001 (160M)|  

A change to 160M band would result in 0b00000001 being sent from HL on I2C to the filter set. Pressing ptt will send 0b10000001 i.e. the same filter but with MOX set and releasing ptt will send 0b00000001.

In the case of A low pass TX filter being cascaded with an high pass RX filter to form a bandpass both the TX and RX filter info need to be sent and can be coded into the the 8 bit word as follows.

| Transmit filters |  | Receive filters |
| ---------------- | - | -------------- |
| 76543210         |   | 76543210 |
| 10010001 (160M)  |   | 00010001 (160M) |
|  __TX _RX        |   | __TX _RX |

Bit7 = MOX, Bits 6,5,4 = Tx LPF, Bit 3 = User info, Bits 2,1,0 = Rx HPF.

In this case the filter set will decode the data  to extract bits 2..0 to extract an HPF receive filter ranging from 0 to 7 decimal and similarly the Tx LPF is selected from bits 6..4 again giving a possible 8 filters (0 to 7). The MOX state is selected from bit 7 and an additional user bit can be set on bit 3 which can be changed from Rx to Tx or perhaps by band by setting the appropriate bit on the Transmit and receive filters information on the PC radio filter settings screen as presented by powerSDR or pihpsdr or soon on Quisk.

The I2C address used by Hermes-Lite to transmit these commands is 0x20 and are the only data sent from Hermes-Lite to this address so any received I2C signal will be a valid ptt or filter.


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

C0[7] is the ACK flag. It is set if this response from the Hermes-Lite2 is due to receiving a RQST from the PC. The remaining bits of C0 are decoded differently depending on the state of C0[7].

### Classic Response when ACK==0

| Command & Control | Bits | Description |
| ------------- | ------------- | ----- |
| C0 | [7]   | ACK==0 |
|    | [6:3] | RADDR[3:0] |
|    | [2] | Dot |
|    | [1] | Dash |
|    | [0] | PTT |
| C1 | [7:0] | RDATA[31:24] |
| C2 | [7:0] | RDATA[23:16] |
| C3 | [7:0] | RDATA[15:8]  |
| C4 | [7:0] | RDATA[7:0]   |


### Base Memory Map when ACK==0

Only the first 3 addresses are in use and correspond to response in the original protocol.

| RADDR | RDATA    | Description |
| ---- | ------- | ----------- |
| 0x00 | [24]  | RF ADC Overload |
| 0x00 | [7:0] | Firmware Version |
| 0x01 | [31:16] | Temperature |
| 0x01 | [15:0] | Forward Power |
| 0x02 | [31:16] | Reverse Power |
| 0x02 | [15:0] | Current |


### Request Response when ACK==1

| Command & Control | Bits | Description |
| ------------- | ------------- | ----- |
| C0 | [7]   | ACK==1 |
|    | [6:1] | RADDR[5:0] |
|    | [0] | PTT |
| C1 | [7:0] | RDATA[31:24] |
| C2 | [7:0] | RDATA[23:16] |
| C3 | [7:0] | RDATA[15:8]  |
| C4 | [7:0] | RDATA[7:0]   |

### Base Memory Map when ACK==1

By default, firmware will echo the request address and data, RADDR=ADDR and RDATA=DATA, once per each request received. Future requests may respond with specific data and will be defined here when needed. Note that historic commands such as set RX frequency are forced to respond if RQST was set.

To prevent starvation of the classic responses, software should only send a command with RQST set periodically. For example, every other sent command may be one that is a request. 

