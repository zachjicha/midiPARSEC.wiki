midiPARSEC works by first parsing a midi file using a custom parsing method. It stores the midi sequence as a list of tracks, each track being a queue. By traversing the sequence, midi sequences are played on the stepper motors.

During the playback of a midi sequence, there are two separate entities doing two different jobs:
* The computer which essentially decides when to play when not to play notes.
* The arduino which essentially decides how to play notes.

The computer decides when to play a note by keeping track of how much time has passed since the last note or event that occurred. If enough time has passed for the next event to occur, it sends a serial [PARSEC message](https://github.com/zachjicha13/midiPARSEC/wiki/PARSEC-Messages) telling the arduino what note to play and what motor to play it on, or to tell it what motor to stop playing. Then the arduino uses this information to play the note. Playing a note just means pulsing the motor at the right frequency of the note. Thus, the time between pulses is the period of the note.