### Server-side functions

##### `SendClientMessage`

```lua
SendClientMessage(playerid, color, message)
SendClientMessageToAll(color, message)
SendClientMessageFormat(playerid, color, format, ...)
SendClientMessageToAllFormat(color, format, ...)
```

Sends a chat message to a player (or all players). This triggers the `chat:addMessage` event for the corresponding clients, setting the usual fields. `color` can be a table `{r, g, b}` or an integer `0xRRGGBB`. `message` can be any primitive value, in which case it is converted to a table with a single string element, or a table.

The sequence part of the message table is stored in `args` in the event table, while its additional fields are copied to the actual event table.

`format` has the same syntax as for `string.format`, which is called under the hood.

Example:
```lua
SendClientMessage(10, 0xFF8000, "Text")
-- corresponds to
TriggerClientEvent('chat:addMessage', 10, {color = {255, 128, 0}, multiline = true, args = {"Text"}})

SendClientMessage(10, {0, 0, 255}, {"A", "B", multiline = false})
-- corresponds to
TriggerClientEvent('chat:addMessage', 10, {color = {0, 0, 255}, multiline = false, args = {"A", "B"}})
```

##### `PlayerIdentifiers(playerid)`

Returns an iterator that lists all the player's string identifiers in the form `type, value`.

##### `SaveResourceData(name, file, ...)`

Stores the arguments in a JSON-based format in path `file` for resource `name`.

##### `LoadResourceData(name, file)`

Loads the data back from `file`.

##### `SaveScriptData(file, ...)`

Like `SaveResourceData`, but uses the current resource.

##### `LoadScriptData(file)`

Like `LoadResourceData`, but uses the current resource.

### Client-side functions

All client-side functions are also callable from the server via the RPC mechanism.

##### `GetStringHash(text)`

Returns a `GetHashKey`-based hash of `text` without character-based collisions that affect the original function. Uppercase and lowercase letters are differentiated, and consecutive spaces are not treated as one.

##### `GetStringEntry(text)`

If `text` is a string, registers a GXT entry (via `AddTextEntry`) for `text` with a unique label corresponding to `text` and returns the label.
Otherwise, if `text` is a table, treats its contents as individual labels and concatenates the result (with `text.sep` as the separator), returning a label that would correspond to the result. For example `{'STRING', 'STRING', sep=","}` will result in a label for `~a~,~a~`. If the table has only one element, it simply returns it.

##### `LoadModel(hash [, timeout])`

Asynchronously attempts to load the model, up to `timeout` milliseconds. Returns `true` on success.

##### `LoadCollisionAroundEntity(entity, x, y, z [, timeout])`

Asynchronously attempts to load collision around an entity located at position `x, y, z`, up to `timeout` milliseconds. Returns `true` on success.

##### `GetPlayerFromPed(ped)`

Returns the player id that controls the ped.

##### `FindNearestEntity(pos, iterator [, maxdist])`

Finds the closest entity to `pos` in the iterator. Only entities up to `maxdist` are included. Returns the entity together with the distance to `pos`.

#### Entity enumerators

```lua
EnumerateAllObjects()
EnumerateAllPeds()
EnumerateAllVehicles()
EnumeratePickups()
EnumerateObjects() -- without attached objects
EnumeratePeds() -- without player peds
EnumerateVehicles() -- without player's vehicle
EnumerateAllEntities()
EnumerateEntities()
```

Returns an iterator that goes through various entities. The iterator is usable in a standard `for`…`in` loop.

#### Declarative text commands

```lua
DisplayTextThisFrame(text, data, ...)
DisplayHelp(text, data, ...)
ThefeedPostTicker(text, data, ...)
```

Calls the corresponding `BeginTextCommand…(GetStringEntry(text))` and `EndTextCommand…(...)` functions, based on the function name.

`data` has a specific structure that affects which functions are called between the enclosing commands. It is a table either storing other tables with the specific fields, or storing the fields directly. Any field name is called as `SetText…`. If the field value is a table, it is unpacked and used as the arguments (otherwise it is used as the single argument to the function).

The `data` table is also a sequence of values specifying additional substituted values (for `~a~`, `~1~` or similar in `text`). The substitution function depends on the type of the value (or the first element of the table): it is `AddTextComponentInteger` or `AddTextComponentFormattedInteger` for integers, `AddTextComponentFloat` for floats, and `AddTextComponentSubstringPlayerName` for other primitive values. If the value is a table with a single key, `AddTextComponentSubstring…` is called with the key appended, and the value as its arguments.

Example:
```lua
DisplayTextThisFrame(text, {
  3, {0.5, 2}, "str", {Website = "web"},
  Font = 1,
  Proportional = 1,
  Colour = {0, 255, 0, 255},
  Outline = {},
}, x, y)

-- corresponds to

BeginTextCommandDisplayText(GetStringEntry(text))
SetTextFont(1)
SetTextProportional(1)
SetTextColour(0, 255, 0, 255)
SetTextOutline()
AddTextComponentInteger(3)
AddTextComponentFloat(0.5, 2)
AddTextComponentSubstringPlayerName("str")
AddTextComponentSubstringWebsite("web")
EndTextCommandDisplayText(x, y)
```

For convenience, there are also two additional functions defined: `SetTextComponents(...)` and `SetTextComponentsList(list)`. This way it is also possible to use a `Components` or `ComponentsList` field in the `data` table if one wishes to.

#### Scaleform wrappers

Scaleform instances can be treated like normal objects and scaleform methods can be called like normal Lua methods. There are 5 objects that can be used to obtain a scaleform wrapper:

```lua
ScaleformMovie(id | name [, gc]) -- BeginScaleformMovieMethod
ScaleformMovieOnFrontend -- BeginScaleformMovieMethodOnFrontend
ScaleformMovieOnFrontendHeader -- BeginScaleformMovieMethodOnFrontendHeader
ScaleformScriptHudMovie(hudComponent) -- BeginScaleformScriptHudMovieMethod
ScaleformMinimapMovie(miniMap) -- CallMinimapScaleformFunction
```

If `ScaleformMovie` is used with a string argument, it first creates the scaleform. The `gc` parameter controls whether the scaleform should also be automatically removed by the garbage collector when the result is no longer accessible; it is `false` for integer arguments and `true` for string arguments.

It is best to show how to control the object with an example:
```lua
local scaleform = ScaleformMovie('mp_big_message_freemode')
scaleform:ShowShardWastedMpMessage("TEXT1", "TEXT2", 5)

-- corresponds to

local scaleform = RequestScaleformMovie('mp_big_message_freemode')

while not HasScaleformMovieLoaded(scaleform) do
  Citizen.Wait(0)
end
BeginScaleformMovieMethod(scaleform, 'SHOW_SHARD_WASTED_MP_MESSAGE')
ScaleformMovieMethodAddParamTextureNameString("TEXT")
ScaleformMovieMethodAddParamTextureNameString("TEXT2")
ScaleformMovieMethodAddParamInt(5)
EndScaleformMovieMethod()
--later
SetScaleformMovieAsNoLongerNeeded(scaleform)
```
The name of the method is translated to the corresponding naming style, and the arguments are pushed in order with respect to their types. Like with the text commands, the argument can also be a table with a single key, in which case `ScaleformMovieMethodAddParam…` is called with the key appended, and the value as its arguments.

To control the expected return value from the function, <code>Return<i>&lt;type&gt;</i></code> can be appended to the method name. If `type` is "None", the behaviour is not affected in any way, otherwise it is appended to `GetScaleformMovieMethodReturnValue…` which is used when retrieving the value ("Bool", "Int" and "String" are defined by default).

For example, `return scaleform:MethodNameReturnString()` would correspond to:
```lua
BeginScaleformMovieMethod(scaleform, 'METHOD_NAME')
local retval = EndScaleformMovieMethodReturnValue()
while not IsScaleformMovieMethodReturnValueReady(retval) do
  Citizen.Wait(0)
end
return GetScaleformMovieMethodReturnValueString(retval)
```

Calling any method on the scaleform object also asynchronously waits until it is fully loaded.