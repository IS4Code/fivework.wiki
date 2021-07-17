See [FiveM Docs](https://docs.fivem.net/docs/scripting-reference/events/server-events/) for description of standard events.

#### `OnEntityCreated(entityid)`

Called when an entity is created.

#### `OnEntityCreating(entityid)`

Called during the creation of an entity. Use `return false` to cancel it.

#### `OnResourceStart(name)`

Called when a resource is started.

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

#### `OnPlayerSpawn(playerid)`

Called when a player spawns.

#### `OnGameEvent(playerid, name, ...)`

Called when a specific game-related event occurs for the player. See [here](https://docs.fivem.net/docs/game-references/game-events/) for a list of events.

#### `OnPlayerDeath(playerid, reason, killerid, killerpos, data)`

Called when a player is killed or dies for another reason.

#### `OnPlayerText(playerid, message)`

Called when a player types a message into the chat (requires a chat resource). Use `return false` to stop the message from propagating.

#### `OnPlayerKeyStateChange(playerid, pressed, released)`

Requires `FW_RegisterControlKey([controller,] key)` in order to be called. `pressed` and `released` are tables indexed by the specific keys, containing `true` if the key was pressed/released in the last frame. Other usable functions are `FW_UnregisterControlKey` and `FW_IsControlKeyRegistered`, with the same parameters.

#### `OnPlayerUpdate(playerid, updates)`

Monitors the change of the result of a specific function. First, `FW_RegisterUpdate(fname, ...)` must be called to register a specific function with the name `fname` to be called on every frame. If the result of the function changes from the previous value, the event is triggered. `updates` is a table with table keys and table values; each key contains prior arguments to `FW_RegisterUpdate` (beginning with the function name), while the value contains the new result and the old result of the function, in this order. Functions `FW_UnregisterUpdate` and `FW_IsUpdateRegistered` are also available.

By default, the monitored function is called every frame, but it is possible to change this interval in case the function is more time-consuming. `FW_SetUpdateInterval` can be used either with a single interval argument, setting the default interval, or followed by the same arguments as `FW_RegisterUpdate`, setting the specific interval for a single monitor. `FW_GetUpdateInterval` is available as well.

#### `OnPlayerReceivedCommand(playerid, rawCommand, ...)`

Called when a player executes a command that has been registered via the `cmd` table. Returning `false` stops the command from executing.

#### `OnPlayerPerformedCommand(playerid, rawCommand, status, ...)`

Called after a player finishes executing a command that has been registered via the `cmd` table. If the command handler returned successfully, `status` is `true` and the additional arguments get filled with values returned from the handler itself. If the execution ended with an error, `status` is `false`, followed by the error message or other data. Returning `true` will prevent the error from being propagated.