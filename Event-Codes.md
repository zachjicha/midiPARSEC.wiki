PARSEC event codes are split into several ranges:

|Code Range|Description|
|---|---|
|0xA0-0xAF|Device events, e.g. note on or off.|
|0xC0-0xCF|Conductor events. These are events that need to happen at a specific time in the track, but the Arduino does not need to know about them, e.g. tempo events. No PARSEC message is sent for these events. These events are all brought together into a single track called the conductor track, in which only conductor events occur, with the exception of end of track events, which can occur in any track.|

Here is every PARSEC message that comes out of the box:

|Code|Name|Data|Description|
|---|---|---|---|
|0xA1|Note Off|No data portion sent.|Tells the device at the address to stop playing.|
|0xA2|Note On|1 byte of data used to send midi note number|Tells the device at the address to play a specific note.|
|0xC0|Null Event|No message sent|An event that makes the conductor track wait and do nothing.|
|0xC1|Tempo Change|No message sent|Changes the tick to microsecond conversion, which changes the tempo of the playback|
|0xCF|End of Track|No message sent|Denotes the end of a track|

If the device address of the PARSEC message is 0xFF, the it is a broadcast event. All broadcast events are listed below.

|Code|Name|Data|Description|
|---|---|---|---|
|0xA1|All Devices Idle|No data portion sent|Tells all devices to be able to move freely. Does not allow devices to play notes.|
|0xA2|All Devices Standby|No data portion sent|Tells all devices to stop idling so they can play notes.|
|0xB0|Sequence Begin|No data portion sent|Tells the arduino to prepare for sequence playback.|
|0xE0|Sequence End|No data portion sent|Tells the arduino to stop playback and idle all devices.|

Notes on specific Event Codes:
* Broadcast Events 0xA1 and 0xA2 are intended for use only before the sequence starts, to allow someone to rotate shafts to a starting position for a video.