Module: `FtcCommon` <br/>
Package: `com.qualcomm.ftccommon`<br/>
Class: `FtcEventLoop`

Original
--------
The `FtcEventLoop` is the main control loop for the robot.

Modified
--------
The `init(EventLoopManager eventLoopManager)` method now initializes the simulation OpMode listener via:
```java
SimulationOpModeListener.getInstance().init(opModeManager);
```

The class now has the methods `updateLocalGamepad(KeyEvent keyEvent)` and `updateLocalGamepad(MotionEvent motionEvent)` which update the
instance variable `localGamepad`. This is because since there is no DriverStation app, the RobotController needs to receive and store
gamepad information. These methods are called in`FtcRobotControllerActivity`.

The `loop()` method now reads gamepads from the instance variable `localGamepad` rather than from the `FtcEventLoopHandler`.