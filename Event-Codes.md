PARSEC event codes are split into several ranges:

|Code Range|Description|
|---|---|
|0xA0-0xAF|Normal device events, e.g. note on or off|
|0xB0-0xBF|Multi-device events. Same as normal device events, but the event is intended for multiple devices in the same device type|
|0xC0-0xCF|Silent events. These are events that need to happen at a specific time in the track, but the Arduino does not need to know about them, e.g. tempo events. No PARSEC message is sent for these events|

Here is every PARSEC message that comes out of the box:

|Code|Name|Data|Description|
|---|---|---|---|
|0xA1|Note Off|No data portion sent.|Tells the device at the address to stop playing.|
|0xA2|Note On|1 byte of data used to send midi note number|Tells the device at the address to play a specific note.|
|0xA3|Device Idle|No data portion sent.|Tells the device at the address to idle, allowing the shaft to be rotated freely, but not allowing notes to be played|
|0xA4|Device Standby|No data portion sent|Tells the device at the address to standby, disallowing free rotation of the shaft, but allowing notes to be played|
|0xB1|Multi-Device Note Off|1 byte of data used to send how many extra devices to affect|Tells the device at the address as well as subsequent devices to stop playing. The amount of subsequent devices told to stop playing depends on the data. If the data byte is 0x02 and the Address is 0x01, then devices at addresses 0x01, 0x02, and 0x03 will stop playing|
|0xB2|Multi-Device Note On|1 byte of data for the original note number. 1 byte of data for each additional device to command. Each byte contains an offset.|Tells the device at the address and subsequent devices to play a note. Each additional byte in the data portion controls an additional device. Each byte of the data portion contains an offset. The note the subsequent devices play is (the original note + offset) % 256.|
|0xC1|Tempo Change|No message sent|Changes the tick to microsecond conversion, which changes the tempo of the playback|

Notes on specific Event Codes:
* Event Codes 0xA3 and 0xA4 are intended for use only before the sequence starts, to allow someone to rate shafts to a starting position for a video.
* Event Codes 0xA3, 0xA4, 0xB1, and 0xB2 are yet to be implemented, but are coming soon!