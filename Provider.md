Module: `Simulation` <br/>
Package: `com.dekaresearch.simulation.websockets`<br/>
Class: `Provider`

#### `public abstract class Provider`

An `abstract` class that defines the behavior of a class that provides the interactions between a simulated data device and the <b>WebSocket client</b>

#### `public Provider(String type, String device)`

Creates a Provider with the `type` and `device` of the WebSocket message. More information <a href="https://github.com/wpilibsuite/allwpilib/blob/main/simulation/halsim_ws_core/doc/hardware_ws_api.md#text-data-frames">here</a>

 * **Parameters:**
   * `type` — The type of the device/message
   * `device` — The device index or name (<code>""</code> for none)

#### `public String getType()`

 * **Returns:** The <code>type</code> used in the WebSocket messages

#### `public String getDevice()`

 * **Returns:** The <code>device</code> used in the WebSocket messages

#### `public abstract void registerCallbacks()`

Should register all `Consumer` callbacks to the [`SimDataValue`](SimDataValue) objects of the simulated data device this provider is attached to.

For example:
```java
data.speed.registerCallback(new BasicCallback<Double>("<speed"));
```

#### `public abstract void unregisterCallbacks()`

Should unregister all callbacks from the [`SimDataValue`](SimDataValue) objects of the simulated data device this provider is attached to.

For example:
```java
data.speed.unregisterAllCallbacks();
```

#### `public abstract void onNetValueChanged(String key, JsonElement value)`

Should update the appropriate [`SimDataValue`](SimDataValue) object of the simulated data device this provider is attached to.

For example:
```java
if(key.equals(">vin_voltage")) {
    data.vinVoltage.set(value.getAsDouble());
}
```

 * **Parameters:**
   * `key` — The property name of the new JSON value from the WebSocket message.

     Typically these will start with `">"` because they are destined for the robot code.

     For example `">count"`.
   * `value` — The new JSON value from the WebSocket message.

#### `public class BasicCallback<T> implements Consumer<T>`

A basic type of callback that sends a simulated data value over WebSockets using the `SimulationWebSocketHandler.send` utility method. Most if not all callbacks registered in `registerCallbacks()` can use `BasicCallback` for convenience.

 * **Parameters:** `<T>` — The type of the [`SimDataValue`](SimDataValue).