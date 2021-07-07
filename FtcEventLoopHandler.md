Module: `FtcCommon` <br/>
Package: `com.qualcomm.ftccommon`<br/>
Class: `FtcEventLoopHandler`

Original
--------
The `FtcEventLoopHandler` contains helper methods for the `FtcEventLoop`.

Modified
--------
The `getHardwareMap()` method creates the hardware map from the static method `createHardwareMap` in `RomiHardwareFactory` rather
than from the `HardwareFactory` instance.

In the `refreshUserTelemetry()` method, rather than sending telemetry data over the network, it simply invokes
`callback.receiveTelemetry(telemetry)` to update the UI with the telemetry data.