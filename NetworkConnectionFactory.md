Module: `RobotCore` <br/>
Package: `com.qualcomm.robotcore.wifi`<br/>
Enum: `NetworkConnectionFactory`

Original
--------
The `NetworkConnectionFactory` creates a `NetworkConnection` object based on the [`NetworkType`](NetworkType).

Modified
--------
The `getNetworkConnection` method gets the `NetworkConnection` from [`ExternalApAssistant`](ExternalApAssistant) when the type is `EXTERNALAP`,
and from [`EmulationLoopbackAssistant`](EmulationLoopbackAssistant) when the type is `EMULATION_LOOPBACK`.