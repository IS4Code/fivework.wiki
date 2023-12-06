In order for the server to know if a particular information changed, the `OnPlayerUpdate` callback can be used. However, since there are countless properties a player may update, it is necessary to register those that are important to the script.

##### `FW_RegisterUpdate(fname, ...)`

Registers a specific function with the name `fname` to be called on every frame, possibly with additional arguments. If the result of the function changes from the previous value, the `OnPlayerUpdate(playerid, updates)` event is triggered. `updates` is a table with table keys and table values; each key contains prior arguments to `FW_RegisterUpdate` (beginning with the function name), while the value contains the new result and the old result of the function, in this order. 

By default, the monitored function is called every frame, but it is possible to change this interval via `FW_SetUpdateInterval` in case the function is more time-consuming.

##### `FW_UnregisterUpdate(fname, ...)`

Unregisters a previously registered function from `FW_RegisterUpdate`. This behaves similarly to if the function started returning `nil`, i.e. `OnPlayerUpdate` is called with the new value becoming `nil`.

##### `FW_IsUpdateRegistered(fname, ...)`

Returns `true` if a particular update function is currently registered.

##### `FW_SetUpdateInterval(newinterval, fname, ...)`

Sets the update interval for a particular previously registered function to `newinterval` (in milliseconds). The default interval is 0, making the function called on every frame.

##### `FW_GetUpdateInterval(fname, ...)`

Retrieves the monitor interval for a function update.

### Default values

By default, `nil` is considered the initial value for every monitored function, but there are also additional functions that allow specifying the default value of the monitored function.

##### `FW_RegisterUpdateDefault(fname, value, ...)`

Like `FW_RegisterUpdate`, but `value` is considered the initial value and a change will not be reported if the current value is same.

##### `FW_UnregisterUpdateDefault(fname, value, ...)`

Like `FW_UnregisterUpdate`, but `OnPlayerUpdate` will not be called if the current value is `value`.