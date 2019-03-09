PARSEC event codes are split into several ranges:

|Code Range|Description|
|---|---|
|0xA0-0xAF|Device events, e.g. note on or off.|
|0xB0-0xBF|Multi-device events. Same as normal device events, but the event is intended for multiple devices in the same device type.|
|0xC0-0xCF|Silent events. These are events that need to happen at a specific time in the track, but the Arduino does not need to know about them, e.g. tempo events. No PARSEC message is sent for these events.|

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

If the device address of the PARSEC message is 0xFF, the it is a broadcast event. All broadcast events are listed below.

|Code|Name|Data|Description|
|---|---|---|---|
|0xA1|All Devices Idle|No data portion sent|Tells all devices to be able to be freely. Does not allow devices to play notes.|
|0xA2|All Devices Standby|No data portion sent|Tells all devices to stop idling so they can play notes.|
|0xB0|Sequence Begin|No data portion sent|Tells the arduino to prepare for sequence playback.|
|0xE0|Sequence End|No data portion sent|Tells the arduino to stop playback and idle all devices.|

Notes on specific Event Codes:
* Broadcast Events 0xA1 and 0xA2 are intended for use only before the sequence starts, to allow someone to rate shafts to a starting position for a video.
* Event Codes 0xB1, and 0xB2 are yet to be implemented, and I am re-evaluating their inclusion in the project. The problem they were meant to solve is much less of a problem now and they may not be worth the increase in complexity.