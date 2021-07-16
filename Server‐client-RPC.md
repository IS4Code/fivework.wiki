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

The first parameter is an identifier of a player. This sends a message to the player, instructing the game to call the base function with the remaining arguments. The client then executes the function, sending back the result (or error) to the server. In the meantime, the execution of the coroutine on the server is paused, and it is resumed when the result of the call arrives. Therefore, this function can be used to check that the call was successful, or to retrieve any information from the player, at the cost of waiting a bit for the result (this is asynchronous in all cases however).

#### `ForPlayerNoWait`

Like `ForPlayer`, but continues immediately and does not wait for any result.

#### `ForAll`

Executes the function on all clients. Does not wait for any of them.

#### `ForGroup`

Like `ForPlayerNoWait`, but the first argument is a collection that specifies the players that should receive the call. It can be either a table, in which case it is iterated with `ipairs`, or an iterator function.

#### `ForOwner`

This assumes that the first argument is the server id of an entity. It looks for the owner of the entity, then obtains the network id of the entity and sends it to the player, appending `NetworkIdIn1` to the base function name. This function waits for the result like `ForPlayer`.

#### `ForOwnerNoWait`

Like `ForOwner`, but does not wait for the result, akin to `ForPlayerNoWait`.

#### `FromPlayer`

Not part of the actual RPC mechanism, but is used by [state observers](State-observers). Retrieves a value that has been previously updated in an event as a result of `FW_RegisterObserver`.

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

#### `ThisFrame`

This suffix is a bit special, in that it is its absence instead of presence that is checked. In that case, `ThisFrame` is appended to the base function name, and if that function exists, it is registered to be called on each following frame, unless another call to the same function stops it.

The first argument to this function toggles or affects the effect. If boolean is specified, the effect is turned on for `true` and turned off for `false`. If an integer is specified, it represents the timeout for the effect, after which it is stopped.

#### `Named`

Similarly, looks for a function with `ThisFrame` appended to the base name, but uses a key/index as the first argument to identify the effect. Thus multiple effects using the same function can be executing at the same time and controlled with their respective keys. This can be viewed as an extension of the behaviour without `Named`, where the key is the function itself.

#### `EachFrame`

Same usage as with `ThisFrame`, but it is a normal suffix and it also permits the base function without `ThisFrame` at the end.

#### `EachFrameNamed`

A combination of the previous two, looks for the same functions but allows specifying the key.

### Combining suffixes

Any combination of the suffixes can be used to specify the call, like in this case:
```lua
SoundVehicleHornShiftIn2ForOwner(vehicleid, 1000)
```
This instructs the owner of the vehicle to first execute `SoundVehicleHornShiftIn2NetworkIdIn1(networkid, 1000)`, which in turn calls `SoundVehicleHornShiftIn2(localid, 1000)`. This shifts the arguments, resulting in `SoundVehicleHorn(1000, localid)`. Assuming `SoundVehicleHornThisFrame` exists, it is then called on the vehicle each consecutive frame for 1 second.