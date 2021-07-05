### Server-side functions

#### `SendClientMessage`

```lua
function SendClientMessage(playerid, color, message)
function SendClientMessageToAll(color, message)
function SendClientMessageFormat(playerid, color, format, ...)
function SendClientMessageToAllFormat(color, format, ...)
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

#### `PlayerIdentifiers(playerid)`

Returns an iterator that lists all the player's string identifiers in the form `type, value`.

#### `SaveResourceData(name, file, ...)`

Stores the arguments in a JSON-based format in path `file` for resource `name`.

#### `LoadResourceData(name, file)`

Loads the data back from `file`.

#### `SaveScriptData(file, ...)`

Like `SaveResourceData`, but uses the current resource.

#### `LoadScriptData(file)`

Like `LoadResourceData`, but uses the current resource.

### Client-side functions

All client-side functions are also callable from the server via the RPC mechanism.

#### `GetStringHash(text)`

Returns a `GetHashKey`-based hash of `text` without character-based collisions that affect the original function. Uppercase and lowercase letters are differentiated, and consecutive spaces are not treated as one.

#### `GetStringEntry(text)`

If `text` is a string, registers a GXT entry (via `AddTextEntry`) for `text` with a unique label corresponding to `text` and returns the label.
Otherwise, if `text` is a table, treats its contents as individual labels and concatenates the result (with `text.sep` as the separator), returning a label that would correspond to the result. For example `{'STRING', 'STRING', sep=","}` will result in a label for `~a~,~a~`.

#### Declarative text commands

```lua
DisplayTextThisFrame(text, data, ...)
DisplayHelp(text, data, ...)
ThefeedPostTicker(text, data, ...)
```

Calls the corresponding `BeginTextCommand…(GetStringEntry(text))` and `EndTextCommand…(...)` functions, based on the function name.

`data` has a specific structure that affects which functions are called between the enclosing commands. It is a table either storing other tables with the specific fields, or storing the fields directly. Any field name except `Components` is called as `SetText…`. If the field value is a table, it is unpacked and used as the arguments (otherwise it is used as the single argument to the function).

The `Components` field should contain a sequence of values specifying additional substituted values (for `~a~` in `text`). The substitution function depends on the type of the value (or the first element of the table): it is `AddTextComponentInteger` or `AddTextComponentFormattedInteger` for integers, `AddTextComponentFloat` for floats, and `AddTextComponentSubstringPlayerName` for other primitive values. If the value is a table with a single key, `AddTextComponentSubstring…` is called with the key appended, and the value as its arguments.

Example:
```lua
DisplayTextThisFrame(text, {
  Font = 1,
  Proportional = 1,
  Colour = {0, 255, 0, 255},
  Outline = {},
  Components = {3, {0.5, 2}, "str", {Website = "web"}}
}, x, y)
-- corresponds to
BeginTextCommandDisplayText(GetStringEntry(text))
SetTextFont(1)
SetTextProportional(1)
SetTextColour(0, 255, 0 ,255)
SetTextOutline()
AddTextComponentInteger(3)
AddTextComponentFloat(0.5, 2)
AddTextComponentSubstringPlayerName("str")
AddTextComponentSubstringWebsite("web")
EndTextCommandDisplayText(x, y)
```

#### `LoadModel(hash [, timeout])`

Asynchronously attempts to load the model, up to `timeout` milliseconds. Returns `true` on success.

#### `LoadCollisionAroundEntity(entity, x, y, z [, timeout])`

Asynchronously attempts to load collision around an entity located at position `x, y, z`, up to `timeout` milliseconds. Returns `true` on success.

#### `GetPlayerFromPed(ped)`

Returns the player id that controls the ped.

#### Entity enumerators

```lua
function EnumerateAllObjects()
function EnumerateAllPeds()
function EnumerateVehicles()
function EnumeratePickups()
function EnumeratePeds() -- without player peds
function EnumerateObjects() -- without attached objects
```

Returns an iterator that goes through various entities.

#### `FindNearestEntity(pos, iterator [, maxdist])`

Finds the closest entity to `pos` in the iterator. Only entities up to `maxdist` are included. Returns the entity together with the distance to `pos`.