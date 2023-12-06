In order for the server to know if a particular information changed, the `OnPlayerUpdate` callback can be used. However, since there are countless properties a player may update, it is necessary to register those that are important to the script. All these functions are client-side, but may be called via the [[server‐client RPC]] mechanism (and are compatible with its naming scheme).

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

By default, `nil` is considered the initial value for every monitored function, but there are also additional functions that allow specifying the default value of the monitored function. These functions have `Default` at the end, and `value` following `fname`.

##### `FW_RegisterUpdateDefault(fname, value, ...)`

Like `FW_RegisterUpdate`, but `value` is considered the initial value and a change will not be reported if the current value is same.

##### `FW_UnregisterUpdateDefault(fname, value, ...)`

Like `FW_UnregisterUpdate`, but `OnPlayerUpdate` will not be called if the current value is `value`.

### Keys

Monitors created by `FW_RegisterUpdate(fname, ...)` are identified by the value of both `fname` and all the arguments. This makes it possible to monitor two function calls with the same name but different arguments, for example `GetAmmoInPedWeapon` differing in both ped and weapon. It is however possible to specify the number of arguments that should contribute to the identification of the monitor. These functions have `Key` after `Update` (before `Default`), and with `key_length` following `fname` (and before `value`).

##### `FW_RegisterUpdateKey(fname, key_length, ...)`

Like `FW_RegisterUpdate`, but `key_length` specifies the length of the initial portion of `...` that forms the key. If 0, only `fname` forms the key and thus the registration may overwrite any previously existing monitor of the same function (and key length). If `nil`, all arguments are used for the key.

The `key_length` parameter is specified only when registering the monitor. It is not necessary for other functions ‒ simply provide only the relevant number of arguments in `...`.

### Groups

Groups are a way to "stream" updates, by restricting them to script-defined conditions, for example a particular time of day or a specific map area. By default, all monitors are always active, but when restricted to a group, they are active only if that group is active. Groups are *not* a way to modify the identifier of the monitor, they only control where the monitor can be found. All monitors with the same key are shared across groups (in terms of the state and results).

These functions have `Group` before `Update`, and the `group` parameter before `fname`. A group itself may be identified by any value, be it a number, string, or a table (compared by value) ‒ it is necessary to use `FW_SetUpdateGroupsFactory` first to provide the actual list of active groups.

##### `FW_SetUpdateGroupsFactory(group_factory)`

Sets the factory function to be used for determining what groups are considered "active". The function is treated as an iterator function, i.e. it may return the result of `pairs` or `ipairs`. The function itself may produce any number of groups. If there is only one active group at any time, it may be specified this way (assuming it is obtained from a custom `GetCurrentMapArea` function):

```lua
local function once(value, control)
  if control ~= nil then return end
  return value
end

FW_SetUpdateGroupsFactory(function()
  return once, GetCurrentMapArea()
end)
```

When groups are checked, both the current frame's active groups and the previous active groups are considered, i.e. when a player has just left a particular group, it is still checked once (in case the monitored function correlates with the group in some way).

##### `FW_RegisterGroupUpdate(group, fname, ...)`

Like `FW_RegisterUpdate`, but assigns the monitor only to a particular group. `group` may be a value or an iterator function, which can be used to register the update in multiple groups.

##### `FW_UnregisterGroupUpdate(group, fname, ...)`

Like `FW_UnregisterUpdate`, but removes the monitor only from a particular group. `group` may be a value or an iterator function, which can be used to unregister the update from multiple groups.

##### `FW_IsGroupUpdateRegistered(group, fname, ...)`

Like `FW_IsUpdateRegistered`, but checks the monitor's presence in a particular group only.

##### `FW_SetGroupUpdateInterval(newinterval, group, fname, ...)`

Like `FW_SetUpdateInterval`, but locates the monitor in a particular group. Since the monitor's actual state is shared across groups, this affects all monitors with the same key.

##### `FW_GetGroupUpdateInterval(group, fname, ...)`

Like `FW_GetUpdateInterval`, but locates the monitor in a particular group.

### Area checks

Area checks are an optional convenience mechanism implemented using updates, allowing to monitor a player's presence in a particular area. They are implemented using this trio of position checking functions:
```lua
function IsEntityWithinRange(entity, x, y, z, range) -- sphere
  local pos = GetEntityCoords(entity)
  return GetDistanceBetweenCoords(pos.x, pos.y, pos.z, x, y, z, true) <= range
end

function IsEntityWithinRange2D(entity, x, y, z, range) -- circle
  local pos = GetEntityCoords(entity)
  return GetDistanceBetweenCoords(pos.x, pos.y, pos.z, x, y, z, false) <= range
end

function IsEntityWithinArea(entity, x1, y1, z1, x2, y2, z2) -- area
  local pos = GetEntityCoords(entity)
  return pos.x >= x1 and pos.x <= x2 and pos.y >= y1 and pos.y <= y2 and pos.z >= z1 and pos.z <= z2
end
```

##### `CheckPlayerUpdates(updates)`

Call this function in `OnPlayerUpdate` (as `CheckPlayerUpdates(playerid, updates)` on the server) in order to trigger any of the custom area check callbacks. This function browses `updates` and looks for any updates corresponding to area checks (and removes them in the process).

##### `Register*Check(name, ...)`

```lua
-- client
function RegisterAreaCheck(name, ...)
function RegisterSphereCheck(name, ...)
function RegisterCircleCheck(name, ...)
function RegisterGroupAreaCheck(group, name, ...)
function RegisterGroupSphereCheck(group, name, ...)
function RegisterGroupCircleCheck(group, name, ...)

-- server
function RegisterPlayerAreaCheck(playerid, name, ...)
function RegisterPlayerSphereCheck(playerid, name, ...)
function RegisterPlayerCircleCheck(playerid, name, ...)
function RegisterPlayerGroupAreaCheck(playerid, group, name, ...)
function RegisterPlayerGroupSphereCheck(playerid, group, name, ...)
function RegisterPlayerGroupCircleCheck(playerid, group, name, ...)
```

Registers a particular area check to a particular name, and optionally a group. The arguments correspond to what is ultimately passed to the position checking function (after `entity`).

##### `Unregister*Check(name)`

```lua
-- client
function UnregisterAreaCheck(name)
function UnregisterSphereCheck(name)
function UnregisterCircleCheck(name)
function UnregisterGroupAreaCheck(group, name)
function UnregisterGroupSphereCheck(group, name)
function UnregisterGroupCircleCheck(group, name)

-- server
function UnregisterPlayerAreaCheck(playerid, name)
function UnregisterPlayerSphereCheck(playerid, name)
function UnregisterPlayerCircleCheck(playerid, name)
function UnregisterPlayerGroupAreaCheck(playerid, group, name)
function UnregisterPlayerGroupSphereCheck(playerid, group, name)
function UnregisterPlayerGroupCircleCheck(playerid, group, name)
```

Unregisters a particular area check, optionally from a group.