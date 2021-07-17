In many cases, we want to observe the state of a player's game alongside some unrelated event, or we might want to obtain other information about the event's arguments. One possibility is to use the [RPC](Server‐client-RPC) mechanism to query the player for any information that is needed on the spot:
```lua
function public.OnSomeCustomEvent(playerid)
  local weather = GetPrevWeatherTypeHashNameForPlayer(playerid)
end
```
This call however carries a burden of having to wait for the reply that contains the result of the function. It would be much better to have that information available earlier, just in case.

*Note: The observed state can only be updated in callbacks that are handled via `FW_RegisterNetCallback`, and in results from RPC. The framework cannot affect the execution of normal events.*

This is what state observers are useful for. In this case, one can register an observer first (in client code):
```lua
FW_RegisterObserver('GetPrevWeatherTypeHashName')
```
Next time a framework-controlled event is to be sent to the server, this observer is processed and the result is sent alongside it. Obtaining a value is as simple as before:
```lua
function public.OnSomeCustomEvent(playerid)
  local weather = GetPrevWeatherTypeHashNameFromPlayer(playerid)
end
```
The suffix is `FromPlayer` now. Only the local cache is used in this case, and if the value is not found, `nil` is returned instead.

### Argument observers

This system can also be used to retrieve information about specific arguments that are passed in the events, not just the global state. However, there is no actual indication of an argument's meaning when it's encountered (i.e. the system can only see that it's an integer, not an entity id), so it has to be guessed. It is necessary to specify a validator in this case that ensures the information is retrieved only when it actually makes (or might make) sense.

```lua
FW_RegisterObserver('GetEntitySpeed', DoesEntityExist)
```

The validator is `DoesEntityExist` in this case. This function is called for every value that is an argument of an event, a value from another observer, return value from an RPC call, or its keys and values if it is a table, recursively. The information is retrieved only if the validator succeeds. The validator is a function here, but it also can be a string (treated as a global variable and accessed during registration), `true` (it always succeeds) or a table (the argument is looked for inside).

The rest is simple again:
```lua
function public.OnSomeCustomEvent(playerid, serverid, localid)
  local speed = GetEntitySpeedFromPlayer(playerid, localid)
end
```
Notice that the function now has an implicit parameter, which must be the actual argument whose state was observed.

Be aware that observers may be invoked recursively on all created values. An observer will not be invoked on a value that has been already processed in the event before, or on `nil` or NaN values.

### Parameterized observers

The observed function may also require some additional arguments. They can be easily specified in `FW_RegisterObserver`:

```lua
FW_RegisterObserver('GetEntityRotation', DoesEntityExist, 0)
FW_RegisterObserver('GetEntityRotation', DoesEntityExist, 1)
FW_RegisterObserver('GetEntityRotation', DoesEntityExist, 2)
```

This really creates 3 observers for the same function, differing only in the additional argument. They call `GetEntityRotation(entity, 0)` etc. when processed. On the server, the arguments must be specified exactly as written in `FW_RegisterObserver` when retrieving the value:

```lua
function public.OnSomeCustomEvent(playerid, serverid, localid)
  local rotation = GetEntityRotationFromPlayer(playerid, localid, 0)
end
```

A global observer can also be parameterized, if the validator is set to `nil`:

```lua
FW_RegisterObserver('IsPrevWeatherType', nil, 'clear')
```

Again, the value is retrieved via `IsPrevWeatherTypeFromPlayer(playerid, 'clear')`.

### Errors in observers

If an error occurs in a validator, it is treated as an unsuccessful match. If an error occurs in the actual observed function, the error is packed and re-raised on the server when the result is accessed.

#### `FW_UnregisterObserver(name, ...)`

This function can be used to remove a previously registered observer. The arguments are the same as for `FW_RegisterObserver` but without the validator.