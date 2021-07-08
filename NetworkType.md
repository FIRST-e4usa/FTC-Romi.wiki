Module: `RobotCore` <br/>
Package: `com.qualcomm.robotcore.wifi`<br/>
Enum: `NetworkType`

Original
--------
The `NetworkType` enumerates the different types of networks the app can be contained to.

Modified
--------
The enum adds the values `EXTERNALAP` and `EMULATION_LOOPBACK`.
`EXTERNALAP` is intended for when the phone connects to an access point running on an external device (such as the Romi robot).
`EMULATION_LOOPBACK` is intended for use when running the app in an emulator (namely [BlueStacks 4](https://www.bluestacks.com/download.html)).
