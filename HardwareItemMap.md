Module: `Blocks` <br/>
Package: `com.google.blocks.ftcrobotcontroller.hardware`<br/>
Class: `HardwareItemMap`

Original
--------
The `HardwareItemMap` contains a list of all of the available hardware devices,
which allows the block editor to automatically populate with these devices.
It reads devices from a `HardwareMap`.

Modified
--------
The functionality of `newHardwareItemMap()` is changed to simply return a `HardwareItemMap` generated from the `RomiHardwareFactory`.

