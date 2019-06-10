Downloading and running midiPARSEC is simple.

1. Go to the [releases page](https://github.com/zachjicha13/midiPARSEC/releases)
2. Download the latest midiPARSEC_binaries.zip and source code zip and unzip the source code.
3. Inside the unzipped source code directory are 2 directories: ArduinoParsec and midiPARSEC. For now, we only care about ArduinoParsec, but if you want to see how midiPARSEC works, you can look at the midiPARSEC directory.
4. Open ArduinoParsec.ino in the ArduinoParsec folder in the arduino IDE.
5. Change any pins you need to based on your motor setup in the StepperMotor.c file.
6. Upload the arduino code to your arduino.
7. Unzip midiPARSEC_binaries and keep all of the files inside together.
8. That's it! You're ready to run the code.

To run the code:
1. Open the arduino IDE and note which COM port your arduino is connected to.
2. Open the commandline, and `cd` to the directory where you unzipped the binaries to.
3. To run midiPARSEC, type `midiPARSEC <COMport> <midi file>`

Example usage:

`midiPARSEC COM3 megalovania.mid`

\<midi file\> can also be a path so `midiPARSEC COM3 ..\Desktop\music\megalovania.mid` is also acceptable usage.

