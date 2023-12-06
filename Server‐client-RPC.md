A powerful way to control the clients is by using the RPC facilities in this framework to call remote functions defined on the client. This is done by invoking functions with names matching specific patterns on the server, which are in turn translated to additional messages to the client and client-side calls.

All these methods work with actual functions exported by the game to the scripting environment. Thus it is possible to call virtually any function (with serializable arguments) in this manner. If the game defines a function `SetWeatherTypeNow`, the server can very easily call this function for a specific player:
```lua
SetWeatherTypeNowForPlayer(playerid, "sunny")
```
Or it can be called for all players:
```lua
SetWeatherTypeNowForAll("sunny")
```
There are specific metamethods on `_ENV` that check if a function matches a specific pattern, and produce a function that has the specific effect of the pattern. The pattern is usually a simple suffix, which are described in the next section.

### Server-side suffixes

These suffixes transform the function on the server, before any actual code is executed on the client.

#### `ForPlayer`

The first parameter is an identifier of a player. This sends a message to the player, instructing the game to call the base function with the remaining arguments. This function continues immediately and does not wait for any result. This function retrieves another function, which can be called to wait for the actual result of the call (specifying the timeout as its single argument). If the function ends in an unhandled error, it is logged using `FW_ErrorLog`.

#### `ForPlayerWait`

Like `ForPlayer`, but when the client executes the function, it sends back the result (or error) to the server. In the meantime, the execution of the coroutine on the server is paused, and it is resumed when the result of the call arrives. Therefore, this function can be used to check that the call was successful, or to retrieve any information from the player, at the cost of waiting a bit for the result (this is asynchronous in all cases however, and can be executed concurrently using `FW_Async`).

#### `ForPlayerTryWait`

Like `ForPlayerWait`, but wrapped in a call to `pcall`, ensuring that erroneous calls do not stop the execution of the code.

#### `ForPlayerTimeout`

Like `ForPlayerWait`, but with an additional argument after the `playerid` with timeout in milliseconds. If the function's result does not come within the timeout, the call ends with an error.

#### `ForPlayerTryTimeout`

A combination of `ForPlayerTryWait` and `ForPlayerTryTimeout`. A timeout does not stop the execution of the code.

#### `ForPlayerDiscard`

Like `ForPlayer`, but does not return anything and thus does not allocate any resources to be able to link the results back to the call.

#### `ForAll`

Executes the function on all clients. Does not wait for any of them, but returns a table of function that can be used to wait for any particular player when indexed by that player's ID, in the similar manner as `ForPlayer`.

#### `ForAllDiscard`

Like `ForAll`, but does not return any results, similarly to `ForPlayerDiscard`.

#### `ForGroup`

Like `ForAll`, but the first argument is a collection that specifies the players that should receive the call. It can be either a table, in which case it is iterated with `ipairs`, or an iterator function (e.g. a result from `pairs` or `ipairs).

#### `ForGroupDiscard`

Like `ForGroup` and `ForAllDiscard`.

#### `ForOwner*`
```
ForOwner
ForOwnerWait
ForOwnerTryWait
ForOwnerTimeout
ForOwnerTryTimeout
ForOwnerDiscard
```

This assumes that the first argument is the server id of an entity. It looks for the owner of the entity, then obtains the network id of the entity and sends it to the player, appending `NetworkIdIn1` to the base function name. Otherwise it behaves like the corresponding `ForPlayer*` suffixes.

#### `FromPlayer`

Not part of the actual RPC mechanism, but is used by [[state observers]]. Retrieves a value that has been previously updated in an event as a result of `FW_RegisterObserver`.

### Client-side suffixes

These suffixes are visible only via the RPC mechanism and cannot be called from normal client-side scripts.

#### `DoScript(script, ...)`

Not a suffix but an actual function. Parses `script` and executes it, passing any arguments to it. The script is executed in a special protected environment, with the following characteristics:

* Other RPC-specific functions and suffixes are available, unlike normal client-side scripts.
* `_G` can be always used to access the external (normal) environment.
* Accessing global variables also searches in `_G`, with the exception of `rawget`, `rawset`, and `debug`.
* Setting a global variable that already exist in the external environment results in an error.

The result of this function are the values returned from the script.

#### <code>NetworkIdIn<i>&lt;n&gt;</i></code>

Assumes the *n*-th argument is a network id of an entity, in which case it is translated to the local id and handled to the base function.

#### <code>NetworkIdOut<i>&lt;n&gt;</i></code>

Assumes the *n*-th returned value is a local id of an entity, in which case it is translated to the network id and returned.

#### <code>ShiftIn<i>&lt;n&gt;</i></code>

Relocates the *n*-th argument to the first position, moving all the other arguments in-between to fill its place, before calling the base function.

#### <code>ShiftOut<i>&lt;n&gt;</i></code>

Relocates the *n*-th returned value to the first position, moving all the other results in-between to fill its place, before returning.

#### `Skip`

Skips the first argument, useful for [[player updates]] when it is the single part of a key.

#### `ThisFrame`

This suffix is a bit special, in that it is its absence instead of presence that is checked. In that case, `ThisFrame` is appended to the base function name, and if that function exists, it is registered to be called on each following frame, unless another call to the same function stops it.

The first argument to this function toggles or affects the effect. If boolean is specified, the effect is turned on for `true` and turned off for `false`. If an integer is specified, it represents the timeout for the effect, after which it is stopped.

#### `Named`

Similarly, looks for a function with `ThisFrame` appended to the base name, but uses a key/index as the first argument to identify the effect. Thus multiple effects using the same function can be executing at the same time and controlled with their respective keys. This can be viewed as an extension of the behaviour without `Named`, where the key is the function itself.

#### `EachFrame`

Same usage as with `ThisFrame`, but it is a normal suffix and it also permits the base function without `ThisFrame` at the end.

#### `EachFrameNamed`

A combination of the previous two, looks for the same functions but allows specifying the key.

#### `Self`

Prepends the result of `PlayerId()` to the argument list, so if a particular function is made to check something for a specific player, this can be used to check the current player.

#### `SelfPed`

Prepends the result of `PlayerPedId()` to the argument list, useful for calling ped-related functions on the player ped.

#### `ToName`

Interprets the first argument to the function as a special variable name, and when the function returns, stores its result to that name.

#### `WithName`

Interprets the first argument to the function as a special variable name, and replaces it with the value previously stored via `ToName` at that name.

#### `ForObject`

Treats the first argument as an object, and instead of looking for a global function with the rest of the name, it looks for a *method* on that object, and calls it.

#### <code>Properties</code>[<code>Of<i>&lt;n&gt;</i></code>]

Treats the first *n* (1 by default) arguments as targets, and the rest as properties to assign to the targets, concatenated using the base name. For example:
```lua
SetVehicleProperties(vehicleid, {
  Colours = {1, 2}
  DirtLevel = 10
})
-- corresponds to
SetVehicleColours(vehicleid, 1, 2)
SetVehicleDirtLevel(vehicleid, 10)
```
```lua
SetPedWeaponPropertiesOf2(ped, weapon, {
  LiveryColor = {component, color},
  TintIndex = 1
})
-- corresponds to
SetPedWeaponLiveryColor(ped, weapon, component, color)
SetPedWeaponTintIndex(ped, weapon, 1)
```

### Combining suffixes

Any combination of the suffixes can be used to specify the call, like in this case:
```lua
SoundVehicleHornShiftIn2ForOwner(vehicleid, 1000)
```
This instructs the owner of the vehicle to first execute `SoundVehicleHornShiftIn2NetworkIdIn1(networkid, 1000)`, which in turn calls `SoundVehicleHornShiftIn2(localid, 1000)`. This shifts the arguments, resulting in `SoundVehicleHorn(1000, localid)`. Assuming `SoundVehicleHornThisFrame` exists, it is then called on the vehicle each consecutive frame for 1 second.