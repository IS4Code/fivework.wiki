The callback system is an extensible view over standard CFX events. It allows to separate the declaration and technical details from the actual event handler, improving code maintainability.

In all cases, the actual callback is implemented in a straightforward way:
```lua
function public.OnScriptInit(...)
  -- ...
end
```
If the callback is declared, this registers a handler instructed to call `public.OnScriptInit` when the actual event occurs. In this case, it is fired when the current resource is started.

A locally defined callback can be triggered using `FW_TriggerCallback(name, ...)`. This is equivalent to calling `public[name](...)`, but with a `nil` check.

The following sections are relevant to callback declarations, i.e. when you want to create a new event callback instead of using the pre-defined ones.

### Local callbacks

A local callback is one that is defined only on one side of the communication (client or server) and uses directly an event that is processed by that side. There are 3 ways in total to declare such callback:
```lua
-- Client
function FW_RegisterCallback(name, eventname, cancellable, processor)
-- Server
function FW_RegisterCallback(name, eventname, has_source, cancellable, processor)
function FW_RegisterServerCallback(name, eventname, has_source, cancellable, processor)
```
All arguments except `name` and `eventname` are optional. In any case, implementing such a callback results in an event registration (with normal `AddEventHandler`) using `eventname`. There are additional parameters that affect the processing of the callback:
* `has_source` indicates that the global `source` variable is meaningful for this (server-side) event. It is prepended to the argument list if `true`.
* `cancellable` indicates that the event can be cancelled. In this case, the callback should return `true` or `false`, causing the framework to call `CancelEvent` in case of the latter.
* `processor` is an additional function that receives all the arguments supposed to be passed to the callback handler, and returns a different list of values that are actually given to the handler.

The event handler goes through these steps when executing the callback:

1. Check if `public[name]` exists. If not, do nothing.
2. If `has_source` is `true`, include `source` in the original event arguments.
3. If `processor` exists, call it with the arguments and replace them with its results.
4. Call the actual callback handler.
5. If `cancellable` is `true` and the result of the handler is `false` (`nil` is ignored), cancel the event.

`FW_RegisterServerCallback` is included for convenience. It additionally calls `RegisterServerEvent` so that the server may respond to networked events from clients in the same manner.

### Net callbacks

Net callbacks are intended to be called on the server, but require client registration to respond to a non-networked event. This has the advantage of processing the arguments on the client first and including other useful information in the list.

```lua
-- Client
function FW_RegisterNetCallback(name, eventname, processor)
-- Server
function FW_RegisterNetCallback(name, processor)
```

`processor` has the same semantics as for local callbacks. These are the complete steps when executing the callback:

1. `eventname` is triggered on the client.
2. Its arguments are packed (optionally replaced with `processor(...)`) and sent to the server in another event.
3. The server recognizes `name` and executes the callback handler, again processing its arguments with its `processor` first. `source` is always included first in this case.

The event cannot be cancelled in this case, since its client-side handler is already ended when it reaches the server. `FW_TriggerNetCallback` may be called on the client, invoking the server-side handler directly. In this case, only the `processor` on the server is used.