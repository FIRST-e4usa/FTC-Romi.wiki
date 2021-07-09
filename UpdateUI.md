Module: `FtcCommon` <br/>
Package: `com.qualcomm.ftccommon`<br/>
Class: `UpdateUI`

Original
--------
The `UpdateUI` handles updating the main app activity's UI based on callback events.

Modified
--------
The `Callback` subclass now contains a `setWebSocketStatus(String status)` method which updates the WebSocket status on the UI.

The `Callback` subclass now contains a `receiveTelemetry(TelemetryMessage telemetryMessage)` method which updates the telemetry on the UI.
It also contains the appropriate telemetry helper methods.

The `Callback` subclass method `refreshNetworkStatus()` now always sets the `peerStatus` to empty.

The class now has a `setExtraTextViews(TextView textTelemetry, TextView textWebSocketStatus)` method which sets the text views that
are unique to the FTC Romi app (telemetry and WebSocket status).



