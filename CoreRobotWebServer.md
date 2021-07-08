Module: `RobotServer` <br/>
Package: `org.firstinspires.ftc.robotserver.internal.webserver`<br/>
Class: `CoreRobotWebServer`

Original
--------
The `CoreRobotWebServer` is the main web server running on the app.

Modified
--------
The `start()` method typically only sets the `networkName` from the `NetworkConnection` if the [`NetworkType`](NetworkType) is `WIFIDIRECT`.
Now it will also set the `networkName` if the [`NetworkType`](NetworkType) is `EXTERNALAP` (the `networkType` will end up just being the WiFi name).
