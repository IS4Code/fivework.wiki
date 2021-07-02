The command system is similar to callbacks, and is fairly straightforward. There are two tables, `cmd` and `cmd_ac` (the latter using permissions) that accept registrations of new commands, like with this example:
```lua
function cmd.teleport(playerid, command, x, y, z)
  -- ...
end
```
This method is usable on both the client (`playerid` is 0 then) and the server. `command` is the raw command string, with the unparsed arguments, followed by the actual argument list recognized by the command parser.

`FW_TriggerCommand` can be used to trigger a command from one of the two tables. Permissions are ignored in this case.