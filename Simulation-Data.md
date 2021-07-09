Module: `Simulation`<br/>
Package: `com.dekaresearch.simulation.data`<br/>
Class: various

The simulation data packages contain data classes for each of the different simulated device types. These currently include:

- `AccelerometerData.java`
- `AIData.java`
- `DIOData.java`
- `DriverStationData.java`
- `EncoderData.java`
- `GyroData.java`
- `PWMData.java`
- `RoboRIOData.java`

Each data class contains static instances of its own type, exposed through a static method (either `getInstance()` or `getInstances()`).

A data class contains `public` instance variables of `SimDataValue<T>` objects, each constructed with initial values.
For example, the `PWMData` class contains:

```java
public SimDataValue<Boolean> init = new SimDataValue<>(false);
public SimDataValue<Double> speed = new SimDataValue<>(0.0);
public SimDataValue<Double> position = new SimDataValue<>(0.0);
```

### Todo
Currently, the amount of each device type is hardcoded in a `MAX_DEVICES` static variable for use with the Romi.
If this project is to be expanded for use with other simulation applications, this variable should be changeable.

