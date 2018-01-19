# Data Protocol Overview
Communications between the sensor cluster microcontrollers and the GW5220 takes place on a "two wire" RS-232 interface. This means the full RS-232 interface is not present and only the TxD and RxD lines are used. While sending data via human-readable ASCII would be the easiest protocol to implement, it is extremely inefficient. Because sample rate is critical, data will be encoded directly in binary to take maximum advantage of the available bandwidth. This can have massive improvements in throughput: for example if the number `45323` was encoded in ASCII it would be sent as `00110100 00110101 00110011 00110010 00110011`, but if it is directly encoded in binary as `10110001 00001011` it can be sent in only two bytes!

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