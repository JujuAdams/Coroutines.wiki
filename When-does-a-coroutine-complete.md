A coroutine is considered "complete" when any of the three following things happens:

1. The coroutine runs out of code to execute, much like you'd expect with normal functions
2. When the coroutine is cancelled using the `.Cancel()` [method](Coroutine-Methods)
3. Upon reaching a `RETURN...THEN` [command](Coroutine-Syntax)

In any case, the [`CO_ON_COMPLETE`](CO_ON_COMPLETE) completion code is executed.