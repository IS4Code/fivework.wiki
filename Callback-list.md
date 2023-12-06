See [FiveM Docs](https://docs.fivem.net/docs/scripting-reference/events/server-events/) for description of standard events.

### Server and resources

#### `OnResourceStart(name)`

Called when a resource is started.

#### `OnResourceStop(name)`

Called when a resource is stopped.

#### `OnScriptInit()`

Called when the current resource has loaded.

#### `OnScriptExit()`

Called when the current resource is being unloaded.

### Entities

#### `OnEntityCreated(entityid)`

Called when an entity is created.

#### `OnEntityCreating(entityid)`

Called during the creation of an entity. Use `return false` to cancel it.

#### `OnWeaponDamage(playerid, data)`

Called when a client wants to apply damage to a server-owned entity. Use `return false` to cancel it.

#### `OnEntityDamaged(playerid, victim, attacker, weapon, fatal, ...)`

Called when a player reports damaging an entity.

#### `OnVehicleDestroyed(playerid, entity, destroyer, weapon, ...)`

Called when a vehicle is destroyed.

### Players

#### `OnPlayerConnect(playerid)`

Called when a player becomes known to the network.

#### `OnPlayerDisconnect(playerid, reason)`

Called when a player disconnects.

#### `OnIncomingConnection(playerid, name, setKickReason, deferrals)`

Called when a player first connects to the server. Use `return false` to kill the connection.

#### `OnPlayerEnterVehicle(playerid, vehicleid, seat, networkid, localid, modelkey, ...)`

Called after a player finishes entering a vehicle. Requires `baseevents`.

#### `OnPlayerExitVehicle(playerid, vehicleid, seat, networkid, localid, modelkey, ...)`

Called after a player finishes exiting a vehicle. Requires `baseevents`.

#### `OnPlayerInit(playerid)`

Called when a player finishes loading the script.

#### `OnPlayerActivate(playerid)`

Called when a player becomes active in the network (on `NetworkIsPlayerActive`).

#### `OnPlayerSpawn(playerid)`

Called when a player spawns.

#### `OnPlayerDeath(playerid, reason, killerid, killerpos, data)`

Called when a player is killed or dies for another reason.

#### `OnPlayerPickup(playerid, pickup, player, hash, amount, ...)`

Called when a player picks up a pickup.

### Player events

#### `OnGameEvent(playerid, name, ...)`

Called when a specific game-related event occurs for the player. See [here](https://docs.fivem.net/docs/game-references/game-events/) for a list of events.

#### `OnPlayerText(playerid, message)`

Called when a player types a message into the chat (requires a chat resource). Use `return false` to stop the message from propagating.

#### `OnPlayerKeyStateChange(playerid, pressed, released)`

Requires `FW_RegisterControlKey([controller,] key)` in order to be called. `pressed` and `released` are tables indexed by the specific keys, containing `true` if the key was pressed/released in the last frame. Other usable functions are `FW_UnregisterControlKey` and `FW_IsControlKeyRegistered`, with the same parameters. This callback can also monitor disabled controls.

#### `OnPlayerUpdate(playerid, updates)`

Monitors the change of the result of a specific client-side function. See [[player updates]] for more information.

#### `OnPlayerReceivedCommand(playerid, rawCommand, ...)`

Called when a player executes a command that has been registered via the `cmd` table. Returning `false` stops the command from executing.

#### `OnPlayerPerformedCommand(playerid, rawCommand, status, ...)`

Called after a player finishes executing a command that has been registered via the `cmd` table. If the command handler returned successfully, `status` is `true` and the additional arguments get filled with values returned from the handler itself. If the execution ended with an error, `status` is `false`, followed by the error message or other data. Returning `true` will prevent the error from being propagated.

#### `OnUnregisteredNetCallback(playerid, name, args)`

Called when a player requests to call a callback that has not been registered. Can be used to detect players tampering with the script.

#### `OnPlayerEnterExitArea(playerid, name, entered)`

Called when a player entered or exited a named area (see [[player updates]]).

#### `OnPlayerEnterExitSphere(playerid, name, entered)`

Called when a player entered or exited a named sphere (see [[player updates]]).

#### `OnPlayerEnterExitCircle(playerid, name, entered)`

Called when a player entered or exited a named circle (see [[player updates]]).

### NativeUI integration

These callbacks are invoked from menus created by `ShowMenu`. Individual menu items are identified by their names.

#### `OnNativeUIIndexChange(playerid, menu, newindex)`
#### `OnNativeUIListChange(playerid, menu, list, newindex)`
#### `OnNativeUISliderChange(playerid, menu, slider, newindex)`
#### `OnNativeUIProgressChange(playerid, menu, progress, newindex)`
#### `OnNativeUICheckboxChange(playerid, menu, item, checked)`
#### `OnNativeUIListSelect(playerid, menu, list, index)`
#### `OnNativeUISliderSelect(playerid, menu, slider, index)`
#### `OnNativeUIProgressSelect(playerid, menu, progress, index)`
#### `OnNativeUIItemSelect(playerid, menu, item, index)`
#### `OnNativeUIMenuChanged(playerid, menu, newmenu, forward)`
#### `OnNativeUIMenuClosed(playerid, menu)`