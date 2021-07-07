Module: `FtcCommon` <br/>
Package: `com.qualcomm.ftccommon.configuration`<br/>
Class: `RobotConfigFileManager`

Original
--------
The `RobotConfigFileManager` manages robot configuration files and handles the ids of these configurations.

Modified
--------
The only change is a UI change.
The `updateActiveConfigHeader(final String fileNameIn, final boolean dirty)` method is changed to
simply set the active configuration name to `"Romi (built in)"` on the main activity.
