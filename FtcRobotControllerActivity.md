Module: `FtcRobotController` <br/>
Package: `org.firstinspires.ftc.robotcontroller.internal`<br/>
Class: `FtcRobotControllerActivity`

Original
--------
The `FtcRobotControllerActivity` is the main activity for the app. Typically, it only contains the screen for the robot controller.

Modified
--------
The modified `FtcRobotControllerActivity` not only contains the screen for the Robot Controller, but it also contains elements borrowed
from the Driver Station main screen. Namely, it borrows the OpMode selection dropdown and the control panel.

The class now contains the necessary instance variables and methods to interact with the new DriverStation UI elements.

The `createUpdateUI()` method now invokes the `setExtraTextViews` method of the [`UpdateUI`](UpdateUI).

The `readNetworkType()` method now sets the [`NetworkType`](NetworkType) to either `EMULATION_LOOPBACK` or `EXTERNALAP`.
This preference is then stored in a different app preference than in the original FTC app, to avoid conflict between the two apps.

The `Dimmer` functionality is disabled since this app is intended to function as a Driver Station.



