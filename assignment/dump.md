
```mermaid
sequenceDiagram
    autonumber
    participant FE as Browser (Frontend)
    participant LB as Load Balancer
    participant WA as Worker A (Owner)
    participant WB as Worker B (Random)
    participant Redis as Redis Stream

    %% 1. Normal Start
    rect rgb(200, 220, 200)
    Note over FE, Redis: 1. Normal Query Start
    FE->>LB: Submit Query (query_id)
    LB->>WA: Route to Worker A
    WA->>WA: Store in local memory:<br/>runtime.tasks[query_id] = task
    loop AI Generating
        WA->>Redis: XADD stream:{query_id} (TOKEN)
        Redis-->>FE: Read events & render UI
    end
    end

    %% 2. Process-local Stop Bug
    rect rgb(255, 220, 220)
    Note over FE, Redis: 2. BUG: Misrouted Stop (Cross-instance failure)
    FE->>LB: Click "Stop" (query_id)
    LB->>WB: Routes to Worker B (Random)
    WB->>WB: Check runtime.tasks (Not Found)
    WB-->>FE: {"ok": true} (Lies to the frontend)
    Note over WA: Worker A has no idea the user clicked Stop
    WA->>Redis: Continues writing tokens to stream...
    end

    %% 3. Cooperative Stop Bug
    rect rgb(255, 230, 200)
    Note over FE, Redis: 3. BUG: Cooperative-only Stop (Routed to correct owner)
    FE->>LB: Click "Stop" (query_id)
    LB->>WA: Routes to Worker A (Owner)
    WA->>WA: runtime.interrupt_flags[query_id] = True
    Note over WA: Agent stuck in a 2-minute network call.<br/>Doesn't check the flag. Stop is delayed.
    end

    %% 4. Missing Terminal Event Bug
    rect rgb(255, 200, 200)
    Note over FE, Redis: 4. BUG: Crash / Hard Cancel (Infinite Spinner)
    Note over WA: Server crashes, Deploy happens, or Task Cancelled
    WA-xRedis: Process dies BEFORE writing "CANCELLED" / "ERROR"
    loop consumeStream (No Watchdog)
        FE->>Redis: Wait for TERMINAL event
        Note over FE: Frontend has no timeout.<br/>UI spins forever.
    end
    end
```


```mermaid
sequenceDiagram
    autonumber
    participant FE as Browser (Frontend)
    participant LB as Load Balancer
    participant WA as Worker A (Owner)
    participant WB as Worker B (Random)
    participant Redis as Redis (KV, Pub/Sub, Stream)
    participant Reaper as Orphan Reaper (Cron)

    %% Phase 1: Robust Start
    rect rgb(230, 245, 230)
    Note over FE, Reaper: 1. Start Query & Register Ownership
    FE->>LB: Submit Query (query_id)
    LB->>WA: Route to Worker A
    WA->>Redis: SET owner:{query_id} = worker_A_id (with TTL)
    WA->>WA: Store local task & Start background Heartbeat
    loop AI Generating
        WA->>Redis: XADD stream:{query_id} (TOKEN)
        WA->>Redis: Periodic Heartbeat: Update owner TTL
        Redis-->>FE: Stream read & render UI
    end
    end

    %% Phase 2: Distributed Immediate Stop
    rect rgb(230, 240, 255)
    Note over FE, Reaper: 2. Distributed Stop (Works from ANY worker)
    FE->>LB: Click "Stop" (query_id)
    LB->>WB: Routes to Worker B (Random)
    WB->>Redis: SET stop:{query_id} = 1 (Durable Intent)
    WB->>Redis: PUBLISH pubsub:stop query_id
    WB-->>FE: {"ok": true}
    
    Note over Redis, WA: Pub/Sub delivers the message instantly
    Redis-->>WA: Broadcasts query_id on pubsub:stop
    WA->>WA: task.cancel() (Immediate hard abort)
    end

    %% Phase 3: Guaranteed Cleanup
    rect rgb(240, 230, 255)
    Note over FE, Reaper: 3. Guaranteed Terminal Event (Idempotent)
    WA-->>WA: asyncio.CancelledError caught
    WA->>Redis: SETNX finalized:{query_id} = 1 (Acquire cleanup lock)
    WA->>Redis: XADD stream:{query_id} (CANCELLED)
    Redis-->>FE: Receives CANCELLED -> Unblocks UI!
    WA->>Redis: DEL owner:{query_id} (Cleanup)
    end

    %% Phase 4: Crash Recovery
    rect rgb(255, 240, 230)
    Note over FE, Reaper: 4. Crash & Deploy Recovery
    Note over WA: Worker A suffers "kill -9", OOM, or Deploy.<br/>Dies silently without writing CANCELLED.
    Note over Redis: Heartbeat stops. owner:{query_id} TTL expires & vanishes.
    Reaper->>Redis: Cron: Scan active queries
    Reaper->>Redis: GET owner:{query_id} (Returns NULL)
    Reaper->>Redis: SETNX finalized:{query_id} = 1 (Acquire cleanup lock)
    Reaper->>Redis: XADD stream:{query_id} (ERROR)
    Redis-->>FE: Receives ERROR -> Unblocks UI!
    end
```
