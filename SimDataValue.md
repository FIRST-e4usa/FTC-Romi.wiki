Module: `Simulation` <br/>
Package: `com.dekaresearch.simulation.data`<br/>
Class: `SimDataValue`

A `SimDataValue<T>` is intended to manage the reading and writing of a simulated piece of data of type `T`.
The class exposes `T get()` and `set(T value)` methods which allow reading and writing of the data.

A callback can also be registered to the data through `registerCallback(Consumer<T> callback)`.
Whenever the data value changes via `set(T value)`, all of the registered `Consumer<T>` objects will accept the new data.

Registering a callback will also immediately send the current data value to it.
To avoid this, register with `registerCallback(Consumer<T> callback, boolean sendInitial)` with `sendInital = false`.

The method `unregisterAllCallbacks()` will unregister all of the callbacks on the data value.