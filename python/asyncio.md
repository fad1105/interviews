
Think of `asyncio` as a way for Python to pause a function while it waits for something slow (like a database or network request), allowing the server to handle other users in the meantime instead of just freezing.

Here are the specific `asyncio` concepts used in the code, explained simply:

### 1. `async def` and `await`

* **`async def`**: Defines a function as a "coroutine." This means the function has the ability to be paused and resumed.
* **`await`**: The actual pause button. When you say `await redis.get(...)`, Python pauses this function, goes to do other work, and comes back exactly to this line when Redis replies.

### 2. `async for`

Used for looping over a stream of data where each item might take time to arrive.

* **In our code:** `async for event in agent.stream(...)` means "wait for the AI to generate the next word, process it, then wait for the next one."

### 3. `asyncio.current_task()`

Gets a reference to the "job" currently running this specific code.

* **Why we used it:** We need to store this job in our `runtime.tasks` dictionary so that if the user clicks "Stop", we can look up this exact job and kill it.

### 4. `asyncio.create_task(function())`

Spawns a function to run in the background *without* waiting for it to finish.

* **Why we used it:** We used this to start the `keep_alive(query_id)` heartbeat. We want the heartbeat to run concurrently in the background while the main function focuses on streaming the AI's response.

### 5. `task.cancel()`

The kill switch. If you have a reference to a task (which we saved using `current_task()`), calling `.cancel()` forces it to stop whatever it is doing immediately.

* **In our code:** When a user clicks Stop, the pub/sub listener finds the task and calls `task.cancel()`.

### 6. `asyncio.CancelledError`

When you call `task.cancel()`, Python doesn't just instantly delete the task. Instead, it aggressively throws an `asyncio.CancelledError` exactly at the line where the task is currently `await`-ing.

* **Why we used it:** We wrap our AI stream in a `try/except asyncio.CancelledError:` block. This allows us to catch the kill switch, do our cleanup, and finally write `{"type": "CANCELLED"}` to Redis so the frontend knows the stop was successful.