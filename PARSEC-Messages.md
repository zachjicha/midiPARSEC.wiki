The structure of PARSEC messages is as follows:

|Byte|Name|Description|
|---|---|---|
|0|Message Header|This marks the start of a PARSEC message. It is always 0xAE|
|1|Address|This is the device type and device address. The first 4 bits are the device type e.g. 0x0 is stepper motors. The last 4 bits are the device address within the device type. As of now, the only acceptable device type is 0x0.|
|2|Length|Length of the data portion after the command byte|
|3|Event Code|The command to send (or not send) to the Arduino. Event Codes are listed on the [Event Code page](https://github.com/zachjicha13/midiPARSEC/wiki/Event-Codes).|
|4...|Data|Data that goes along with the command. The amount of bytes is the length value. This portion is not necessary to all commands|