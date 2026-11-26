
Problem: 

stop don't reach to write worker
tool call still going on whne stop praise
creashes/deploy happened --> don't handle the cancled state


no ownership 
stop event by user before task start  ( worker might take time)





```python
async def run_query(query_id: str, user_msg: str):
    # 1. Check for preemptive stop (Stop/Start race)
    if await redis.get(f"stop:{query_id}"):
        await write_terminal(query_id, "CANCELLED")
        return

    task = asyncio.current_task()
    runtime.tasks[query_id] = task
    
    # 2. Establish Ownership & Liveness
    await redis.set(f"owner:{query_id}", runtime.worker_id, ex=15)
    heartbeat_task = asyncio.create_task(keep_alive(query_id)) 

    try:
        async for event in agent.stream(user_msg):
            # Cooperative boundaries remain for "pause-and-ask", NOT for "Stop"
            if runtime.pause_requested(query_id):
                break 
            await redis.xadd(f"stream:{query_id}", event)

        await write_terminal(query_id, "DONE")

    except asyncio.CancelledError:
        # Immediate stop triggered by task.cancel()
        await write_terminal(query_id, "CANCELLED")
        raise
    except Exception:
        await write_terminal(query_id, "ERROR")
        raise
    finally:
        heartbeat_task.cancel()
        runtime.tasks.pop(query_id, None)
        await redis.delete(f"owner:{query_id}")

async def write_terminal(query_id: str, status: str):
    """Idempotent write: ensure we only write a terminal event once."""
    added = await redis.set(f"finalized:{query_id}", "1", nx=True, ex=3600)
    if added:
        await redis.xadd(f"stream:{query_id}", {"type": status})
```


```python
async def handle_stop(request):
    query_id = request["query_id"]

    # 1. Durable stop flag (catches queries that haven't started yet)
    await redis.set(f"stop:{query_id}", "1", ex=3600)

    # 2. Broadcast immediate hard-cancel to all workers
    await redis.publish("pubsub:stop", query_id)

    # 3. Handle dead-owner scenario
    # If the owner is missing or dead (no TTL), the broadcast will be ignored.
    # We must terminate the stream directly to unblock the FE.
    owner = await redis.get(f"owner:{query_id}")
    if not owner:
        await write_terminal(query_id, "CANCELLED")

    return {"ok": True, "status": "stop_issued"}

# --- Runs on startup in every worker ---
async def listen_for_stops():
    """Subscribed to pubsub:stop"""
    async for message in pubsub.listen():
        query_id = message.data
        if query_id in runtime.tasks:
            # Hard cancel! Raises CancelledError in run_query immediately.
            runtime.tasks[query_id].cancel()
```


```python
async def reap_orphans():
    """Runs every N seconds. Justification: Catches kill -9 and network partitions."""
    # Find active streams (can be tracked via a Redis SET 'active_queries')
    active_queries = await redis.smembers("active_queries")
    
    for query_id in active_queries:
        owner = await redis.get(f"owner:{query_id}")
        
        # If no owner key exists, the worker died without cleaning up.
        if not owner:
            # Idempotent write guarantees we don't race with a late worker
            await write_terminal(query_id, "ERROR") 
            await redis.srem("active_queries", query_id)
```
