There are lots of times when the client or the server have to wait until a specific event occurs. In case of the client, it is necessary to wait when a model, location or other things are fully loaded, before they can be accessed.

The framework allows to write sequential code but with the ability to wait for certain events. This kind of wait never blocks the execution of other parts of code, the server or the client, and it is completely safe to execute other code or modify variables in the meantime.

Most of the time, it is not necessary to do anything special when calling an asynchronous function (i.e. a function that may wait for an event), however, there are some things you should be aware of:

* Asynchronous calls differ in implementation when inside `Citizen.CreateThread` or executed outside framework mechanisms. The asynchronous model in this framework is very similar to what Cfx already provides, but allows yielding a custom scheduler that resumes the execution when desired, using less resources for executions that yield often. It is not recommended to use the framework asynchronous functions outside `FW_Async` (when `FW_IsAsync()` returns `true`), however, there is some degree of compatibility ‒ `Sleep` and `Citizen.Wait` can be used interchangeably, and calls to `FW_Schedule` are handled via `Citizen.Await`, with a slightly less performant mechanism using promises.
* Additionally, do not call `Citizen.Await` inside an asynchronously executed function, as they are meant to be used inside `Citizen.CreateThread`. However, it is possible to execute a function that uses the native system inside `FW_Async` via `FW_Threaded`, and functions that use the framework system could be called via `FW_Awaited` when inside `Citizen.CreateThread`.
* Waiting is done automatically, but this means that when the execution of such a function ends, the environment can be in a different state than before. Variables may be different, players may have disconnected, entities may have been removed etc.
* An asynchronous context is created automatically in framework-controlled event and command handlers. In other cases, `FW_Async` must be used first.

### Basic functions

##### `FW_Async(func, ...)`

This function does all the hard work of setting up a coroutine and processing its execution. First, it calls `func(...)` inside the coroutine.

* If the function yields (using `FW_Schedule` or any function that calls it), the first result is assumed to be a "scheduler" function. This function is called with a continuation function as the first argument. The additional arguments are the other yielded values. The continuation function again resumes the coroutine with its input which is then interpreted as the result of `coroutine.yield`.
* It is the responsibility of the scheduler to call the continuation function exactly once at some point in the future.
* The result of `FW_Async` is either `true, ...` if the function executed normally without any asynchronous call, or otherwise `false, scheduler(...)` (`...` being the returned/yielded values). The actual returned values from the scheduler (not the ones that were passed to the continuation) can therefore be used to observe the details about the asynchronous operation from the outside. The continuation function passed to the scheduler also follows this pattern.
* Errors in the coroutine are not captured internally via `xpcall`, in which case `FW_Traceback` is used to capture the stack trace, and `FW_ErrorLog` to report the error.
* Additional useful tasks are performed within the function, configurable via `FW_SetTimeMonitor` and `FW_SetAsyncCleanup`.

##### `Sleep(ms)`

Like `Citizen.Wait`, but usable in `FW_Async`. Schedules the execution of the following code after the specified duration. If used outside `FW_Async`, `Citizen.Wait` is called instead.

##### `Yield(...)`

Useful if you want to return specific values from `FW_Async` or a continuation. Its scheduler resumes the execution.

* If the execution ended without any additional asynchronous operation, the result of the scheduler is whatever the actual function returned. Thus the result of `FW_Async` can be expected to be `false` plus the values returned from the function.
* If the execution is followed by another asynchronous operation (the continuation itself returned `false`), the values passed to `Yield` are returned instead (again prepended with `false`) from `FW_Async`.

Note that the first result of `FW_Async` does not actually mean whether the code ran to the end, but whether a call to `coroutine.yield` occurred during the execution. `Yield` itself has to call the function immediately to know whether it returned normally.

##### `FW_IsAsync()`

Returns `true` if the current coroutine has been created by `FW_Async` (or marked via `FW_MarkAsync`).

##### `FW_MarkAsync(thread)`

Marks a particular coroutine (or the current one) as asynchronous, in order to use functions that require `FW_IsAsync()` return `true`.

##### `FW_AsyncContext(thread)`

Retrieves a table that can be used to store user-provided context-specific information for a particular coroutine (or the current one). If the coroutine is not marked as asynchronous, `nil` is returned.

##### `FW_Schedule(scheduler, ...)`

This is the required function to call when defining custom asynchronous actions for use with `FW_Async`. If `FW_IsAsync()` returns `true`, it calls `coroutine.yield`. Otherwise, a new promise is created that is completed in a call to `scheduler`, and awaited using `Citizen.Await`.

##### `FW_Threaded(func, ...)`

Executes `func(...)` inside `Citizen.CreateThread` but as an asynchronous operation, thus it waits until it finishes. `Citizen.Wait` etc. can be used inside the function. This can be used to adapt code that uses the CFX way of running threads to the framework. The calls returns the values returned from `func`.

##### `FW_Awaited(func, ...)`

Wraps a call to `FW_Async(func, ...)` inside a promise object and calls `Citizen.Await` on it. This function is used from a native thread and can be used to wait for the result of a function that uses the framework system. The calls returns the values returned from `func`.

##### `FW_SetTimeMonitor(interval)`

Sets the time monitor interval, in milliseconds, for active code in `FW_Async`. The default interval is 2 seconds. If code between calls to `FW_Schedule` or other asynchronous functions takes longer than the configured interval, the situation is reported.

##### `FW_SetAsyncCleanup(size)`

Configures the cleanup behaviour in `FW_Async`. This is the same as calling `collectgarbage('step', size)` after calls to `FW_Schedule`. The default value for `size` is 4.

##### `FW_SetTimeout(interval, callback, ...)`

Executes `callback(...)` after the specified interval in milliseconds. This function may use either `Citizen.SetTimeout` or the custom implementation, depending on whether `FW_SetNewTimeoutScheduler` was called.

##### `FW_SetNewTimeoutScheduler(set_new)`

If `set_new` is true, uses a custom scheduler implementation for `FW_SetTimeout` and all framework calls that depend on it, including `Sleep`. The custom scheduler does not do excessive allocations, and uses no additional CPU time for tasks that are not supposed to be run yet. By default, `set_new` is false.