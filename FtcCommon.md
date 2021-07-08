Module: `FtcCommon` <br/>
Package: `com.qualcomm.ftccommon`<br/>
Class: `FtcRobotControllerService`

Original
--------
The `FtcRobotControllerService` is the main app service.

Modified
--------
The `onStateChange()` callback method also invokes a simulation callback via:
```java
SimulationWebSocketClient.getInstance().updateRobotState(state);
```

The `RobotSetupRunnable` skips the `awaitUSB` step (another possible way to do this could be to set `USB_WAIT` to 0).

The class has a new method `setSimulationCallback()` which creates a new `SimulationWebSocketClient.Listener` that
updates the `UpdateUI.Callback` from WebSocket connection events. This method is invoked in `setCallback()`.



