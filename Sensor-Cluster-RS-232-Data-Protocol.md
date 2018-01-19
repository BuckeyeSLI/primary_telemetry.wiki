#### Table of Contents
- [Data Protocol Overview](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#data-protocol-overview)
  - [Hardware](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#hardware)
  - [Packet Structure](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#packet-structure)
- [Message Directory](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#message-directory)
  - [Common Messages](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#common-messages)
  - [GW5220 Messages](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#gw5220-messages)
  - [Sensor Cluster Messages](https://github.com/BuckeyeSLI/primary_telemetry/wiki/Sensor-Cluster-RS-232-Data-Protocol#sensor-cluster-messages)

# Data Protocol Overview
Communications between the sensor cluster microcontrollers and the GW5220 takes place on a "two wire" RS-232 interface. This means the full RS-232 interface is not present and only the TxD and RxD lines are used. While sending data via human-readable ASCII would be the easiest protocol to implement, it is extremely inefficient. Because sample rate is critical, data will be encoded directly in binary to take maximum advantage of the available bandwidth. For example if the number `45323` was encoded in ASCII it would be sent as `00110100 00110101 00110011 00110010 00110011`, but if it is directly encoded in binary as `10110001 00001011` it can be sent in only two bytes!

## Hardware
The sensor cluster microcontroller sends and receives data using one of its USARTs. The 3.3 V CMOS signals are translated to RS-232 voltage levels by a MAX3227E RS-232 transceiver which is connected to the wire harness between the sensor cluster and the main telemetry bay. At the GW5220, RS-232 signals are lowered back to 3.3 V CMOS levels by a MAX561 4-channel RS-232 transceiver and are interpreted by a FT4232 4-Channel USB USART.

The wire harness going from the telemetry bay to each sensor cluster has 4 wires (28 AWG):
1. Battery Raw
2. RS-232 TxD
3. RS-232 RxD
4. GND

## Packet Structure
All packets sent by either the GW5220 or the microcontroller will consist of four major components:

[start flag] [message id] [message] [end flag]

The start flag is `0x7E` and the end flag is `0x81`, with `0x99` being used as an escape flag. Different start and end flags are used because this allows the system to recognize if the current packet is ending or another packet is beginning prematurely. In the latter case, the current packet will be dropped and the new packet will be parsed normally.

The message id is a single byte identifier that tells the receiving system what the contents of the message mean. All message ids and corresponding message formats are detailed on this wiki page. There are a total of 256 possible message ids ranging from `0x00` to `0xFF`.

The message itself will vary greatly depending on the message id. The packet decoder on either side of the line will be responsible for stripping the start flag, escape flags, and end flag from the message and presenting the complete packet to the system. The packet encoder will be responsible for doing the reverse - taking a message id and a message and adding the appropriate flags.

The packet decoder must discard the current packet if a start flag is reached before the expected stop flag. While the message length can, in most cases, be determined by the message id, the packet encoder may only consider a packet complete if a stop flag is received. A packet must be discarded if the time since the last byte received exceeds 1 second.

# Message Directory
This section will list all valid message ids and the corresponding message formats. The receiving system will be responsible for decoding the message into a usable format.

## Common Messages

## GW5220 Messages

## Sensor Cluster Messages
#### 0x00 : Sensor Startup Test Results
Length: 1 byte

<table>
  <tr align=Center>
    <th align=Right>Bit</th>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 1</th>
    <td colspan="4">-</td>
    <td>M_ALIVE</td>
    <td>G_ALIVE</td>
    <td>A_ALIVE</td>
    <td>P_ALIVE</td>
  </tr>
</table>

Byte 1:
* Bit 7-4 - Unused
* Bit 3 - `M_ALIVE`
  - If this bit is set the BMX055 magnetometer passed the initial startup test.
* Bit 2 - `G_ALIVE`
  - If this bit is set the BMX055 gyroscope passed the initial startup test.
* Bit 1 - `A_ALIVE`
  - If this bit is set the BMX055 accelerometer passed the initial startup test.
* Bit 0 - `P_ALIVE`
  - If this bit is set the BMP280 passed the initial startup test.

#### 0x01 : BMP280 Pressure Data
Length: 6 bytes

<table>
  <tr align=Center>
    <th align=Right>Bit</th>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 1</th>
    <td colspan="8">PRESS_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 2</th>
    <td colspan="8">PRESS_LSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 3</th>
    <td colspan="4">PRESS_XLSB</td>
    <td colspan="4">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 4</th>
    <td colspan="8">TEMP_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 5</th>
    <td colspan="8">TEMP_LSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 6</th>
    <td colspan="4">TEMP_XLSB</td>
    <td colspan="4">-</td>
  </tr>
</table>

Byte 1:
* Bit 7-0 - `PRESS_MSB`
  - Contains the most significant part (bits 19-12) of the raw pressure data.

Byte 2:
* Bit 7-0 - `PRESS_LSB`
  - Contains the first half of the least significant part (bits 11-4) of the raw pressure data.

Byte 3:
* Bit 7-4 - `PRESS_XLSB`
  - Contains the second half of the least significant part (bits 3-0) of the raw pressure data.
* Bit 3-0 - Unused

Byte 4:
* Bit 7-0 - `TEMP_MSB`
  - Contains the most significant part (bits 19-12) of the raw temperature data.

Byte 5:
* Bit 7-0 - `TEMP_LSB`
  - Contains the first half of the least significant part (bits 11-4) of the raw temperature data.

Byte 6:
* Bit 7-4 - `TEMP_XLSB`
  - Contains the second half of the least significant part (bits 3-0) of the raw temperature data.
* Bit 3-0 - Unused

#### 0x02 : BMX055 Accelerometer Data
Length: 7 bytes

<table>
  <tr align=Center>
    <th align=Right>Bit</th>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 1</th>
    <td colspan="4">ACCEL_X_LSB</td>
    <td colspan="4">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 2</th>
    <td colspan="8">ACCEL_X_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 3</th>
    <td colspan="4">ACCEL_Y_LSB</td>
    <td colspan="4">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 4</th>
    <td colspan="8">ACCEL_Y_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 5</th>
    <td colspan="4">ACCEL_Z_LSB</td>
    <td colspan="4">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 6</th>
    <td colspan="8">ACCEL_Z_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 7</th>
    <td colspan="8">ACCEL_TEMP</td>
  </tr>
</table>

Byte 1:
* Bit 7-4 - `ACCEL_X_LSB`
  - Contains the least significant part (bits 3-0) of the x-axis accelerometer data in two’s complement format.
* Bit 3-0 - Unused

Byte 2:
* Bit 7-0 - `ACCEL_X_MSB`
  - Contains the most significant part (bits 11-4) of the x-axis accelerometer data in two’s complement format.

Byte 3:
* Bit 7-4 - `ACCEL_Y_LSB`
  - Contains the least significant part (bits 3-0) of the y-axis accelerometer data in two’s complement format.
* Bit 3-0 - Unused

Byte 4:
* Bit 7-0 - `ACCEL_Y_MSB`
  - Contains the most significant part (bits 11-4) of the y-axis accelerometer data in two’s complement format.

Byte 5:
* Bit 7-4 - `ACCEL_Z_LSB`
  - Contains the least significant part (bits 3-0) of the z-axis accelerometer data in two’s complement format.
* Bit 3-0 - Unused

Byte 6:
* Bit 7-0 - `ACCEL_Z_MSB`
  - Contains the most significant part (bits 11-4) of the z-axis accelerometer data in two’s complement format.

Byte 7:
* Bit 7-0 - `ACCEL_TEMP`
  - Contains the temperature of the accelerometer in two’s complement format. A value of 0x00 represnts a temperature of 23ºC.

#### 0x03 : BMX055 Gyroscope Data
Length: 6 bytes

<table>
  <tr align=Center>
    <th align=Right>Bit</th>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 1</th>
    <td colspan="8">RATE_X_LSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 2</th>
    <td colspan="8">RATE_X_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 3</th>
    <td colspan="8">RATE_Y_LSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 4</th>
    <td colspan="8">RATE_Y_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 5</th>
    <td colspan="8">RATE_Z_LSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 6</th>
    <td colspan="8">RATE_Z_MSB</td>
  </tr>
</table>

Byte 1:
* Bit 7-0 - `RATE_X_LSB`
  - Contains the least significant part (bits 7-0) of the x-axis gyroscope data in two’s complement format.

Byte 2:
* Bit 7-0 - `RATE_X_MSB`
  - Contains the most significant part (bits 15-8) of the x-axis gyroscope data in two’s complement format.

Byte 3:
* Bit 7-0 - `RATE_Y_LSB`
  - Contains the least significant part (bits 7-0) of the y-axis gyroscope data in two’s complement format.

Byte 4:
* Bit 7-0 - `RATE_Y_MSB`
  - Contains the most significant part (bits 15-8) of the y-axis gyroscope data in two’s complement format.

Byte 5:
* Bit 7-0 - `RATE_Z_LSB`
  - Contains the least significant part (bits 7-0) of the z-axis gyroscope data in two’s complement format.

Byte 6:
* Bit 7-0 - `RATE_Z_MSB`
  - Contains the most significant part (bits 15-8) of the z-axis gyroscope data in two’s complement format.

#### 0x04 : BMX055 Magnetometer Data
Length: 8 bytes

<table>
  <tr align=Center>
    <th align=Right>Bit</th>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 1</th>
    <td colspan="5">MAG_X_LSB</td>
    <td colspan="3">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 2</th>
    <td colspan="8">MAG_X_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 3</th>
    <td colspan="5">MAG_Y_LSB</td>
    <td colspan="3">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 4</th>
    <td colspan="8">MAG_Y_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 5</th>
    <td colspan="7">MAG_Z_LSB</td>
    <td>-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 6</th>
    <td colspan="8">MAG_Z_MSB</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 7</th>
    <td colspan="7">RHALL_LSB</td>
    <td colspan="2">-</td>
  </tr>
  <tr align=Center>
    <th align=Right>Byte 8</th>
    <td colspan="8">RHALL_MSB</td>
  </tr>
</table>

Byte 1:
* Bit 7-3 - `MAG_X_LSB`
  - Contains the least significant part (bits 4-0) of the x-axis magnetometer data in two’s complement format.
* Bit 2-0 - Unused

Byte 2:
* Bit 7-0 - `MAG_X_MSB`
  - Contains the most significant part (bits 12-5) of the x-axis magnetometer data in two’s complement format.

Byte 3:
* Bit 7-3 - `MAG_Y_LSB`
  - Contains the least significant part (bits 4-0) of the y-axis magnetometer data in two’s complement format.
* Bit 2-0 - Unused

Byte 4:
* Bit 7-0 - `MAG_Y_MSB`
  - Contains the most significant part (bits 12-5) of the y-axis magnetometer data in two’s complement format.

Byte 5:
* Bit 7-3 - `MAG_Z_LSB`
  - Contains the least significant part (bits 4-0) of the z-axis magnetometer data in two’s complement format.
* Bit 2-0 - Unused

Byte 6:
* Bit 7-0 - `MAG_Z_MSB`
  - Contains the most significant part (bits 12-5) of the z-axis magnetometer data in two’s complement format.

Byte 5:
* Bit 7-2 - `RHALL_LSB`
  - Contains the least significant part (bits 5-0) of the magnetometer hall effect sensor resistance data.
* Bit 1-0 - Unused

Byte 6:
* Bit 7-0 - `RHALL_MSB`
  - Contains the most significant part (bits 13-6) of the magnetometer hall effect sensor resistance data.