There are lots of times when the client or the server have to wait until a specific event occurs. In case of the client, it is necessary to wait when a model, location or other things are fully loaded, before they can be accessed.

The framework allows to write sequential code but with the ability to wait for certain events. This kind of wait never blocks the execution of other parts of code, the server or the client, and it is completely safe to execute other code or modify variables in the meantime.

Most of the time, it is not necessary to do anything special when calling an asynchronous function (i.e. a function that may wait for an event), however, there are some things you should be aware of:

* **Do not** call any such a function inside `Citizen.CreateThread`. The asynchronous model in this framework is very similar to what Cfx already provides, but allows yielding a custom scheduler that resumes the execution when desired. This is not compatible with the default system and could result in all sorts of issues. Functions that use the framework system could however be called via `FW_Awaited`.
* Additionally, do not call `Citizen.Wait` or `Citizen.Await` inside an asynchronously executed function. They are meant to be used inside `Citizen.CreateThread`. However, it is possible to execute a function that uses the default system via `FW_Threaded`.
* Waiting is done automatically, but this means that when the execution of such a function ends, the environment can be in a different state than before. Variables may be different, players may have disconnected, entities may have been removed etc.
* An asynchronous context is created automatically in framework-controlled event and command handlers. In other cases, `FW_Async` must be used first.

### Basic functions

##### `FW_Async(func, ...)`

This function does all the hard work of setting up a coroutine and processing its execution. First, it calls `func(...)` inside the coroutine.

* If the function yields (using `FW_Schedule` or an asynchronous function), the first result is assumed to be a "scheduler" function. This function is called with a continuation function as the first argument. The additional arguments are the other yielded values. The continuation function again resumes the coroutine with its input which is then interpreted as the result of `coroutine.yield`.
* It is the responsibility of the scheduler to call the continuation function exactly once at some point in the future.
* The result of `FW_Async` is either `true, ...` if the function executed normally without any asynchronous call, or otherwise `false, scheduler(...)` (`...` being the returned/yielded values). The actual returned values from the scheduler (not the ones that were passed to the continuation) can therefore be used to observe the details about the asynchronous operation from the outside. The continuation function passed to the scheduler also follows this pattern.
* Errors in the coroutine are not captured internally via `xpcall`, in which case `FW_Traceback` is used to capture the stack trace, and `FW_ErrorLog` to report the error.

##### `Sleep(ms)`

Like `Citizen.Wait`, but usable in `FW_Async`. Schedules the execution of the following code after the specified duration.

##### `Yield(...)`

Useful if you want to return specific values from `FW_Async` or a continuation. Its scheduler resumes the execution.

* If the execution ended without any additional asynchronous operation, the result of the scheduler is whatever the actual function returned. Thus the result of `FW_Async` can be expected to be `false` plus the values returned from the function.
* If the execution is followed by another asynchronous operation (the continuation itself returned `false`), the values passed to `Yield` are returned instead (again prepended with `false`) from `FW_Async`.

Note that the first result of `FW_Async` does not actually mean whether the code ran to the end, but whether a call to `coroutine.yield` occurred during the execution. `Yield` itself has to call the function immediately to know whether it returned normally.

##### `FW_IsAsync()`

Returns `true` if the current coroutine has been created by `FW_Async` (or marked via `FW_MarkAsync`). A coroutine needs to be considered asynchronous in order to use `FW_Schedule` (and functions like `Sleep` and other that use it).

##### `FW_MarkAsync(thread)`

Marks a particular coroutine (or the current one) as asynchronous, in order to use functions that require `FW_IsAsync()` return `true`.

##### `FW_Schedule(scheduler, ...)`

This is the preferred function to call when defining custom asynchronous actions in use with `FW_Async`. Internally, it only asserts `FW_IsAsync()` and calls `coroutine.yield`.

##### `FW_Threaded(func, ...)`

Executes `func(...)` inside `Citizen.CreateThread` but as an asynchronous operation, thus it waits until it finishes. `Citizen.Wait` etc. can be used inside the function. This can be used to adapt code that uses the CFX way of running threads to the framework.

##### `FW_Awaited(func, ...)`

Wraps a call to `FW_Async(func, ...)` inside a promise object and calls `Citizen.Await` on it. This function has to be used from a native thread and can be used to wait for the result of a function that uses the framework system.