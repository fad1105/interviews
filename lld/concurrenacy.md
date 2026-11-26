
# Concurrency in Low-Level Design

## Overview

Concurrency problems in Low-Level Design interviews typically fall into three categories:

1. **Correctness** - Prevent shared state corruption
2. **Coordination** - Coordinate work between threads
3. **Scarcity** - Manage limited resources

```mermaid
flowchart TD

    A[Concurrency Problems]

    A --> B[Correctness]
    A --> C[Coordination]
    A --> D[Scarcity]

    B --> B1[Check Then Act]
    B --> B2[Read Modify Write]

    C --> C1[Producer Consumer]
    C --> C2[Blocking Queue]

    D --> D1[Semaphore]
    D --> D2[Resource Pool]
```

---

# 1. Correctness

## What is Correctness

Correctness issues occur when multiple threads access and modify shared state simultaneously, causing inconsistent or incorrect results.

Typical examples:

* Ticket Booking System
* Parking Lot
* Inventory Management
* Rate Limiter
* Bank Account Balance

---

## Pattern 1: Check Then Act

### Problem

A thread checks a condition and later performs an action.

Another thread may change the state between those two operations.

```mermaid
sequenceDiagram

    participant Alice
    participant Seat

    Alice->>Seat: Check Available
    Seat-->>Alice: Yes

    Note over Alice,Seat: Context Switch

    Alice->>Seat: Book Seat
```

### Example

```java
public void bookSeat(String seatId, User user) {

    if (seats.get(seatId).isAvailable()) {
        seats.get(seatId).book(user);
    }
}
```

### Race Condition

```text
Thread A checks seat -> Available

Thread B checks seat -> Available

Thread A books seat

Thread B books seat

Result:
Seat booked twice
```

---

## Solution: Lock

### Java

```java
private final Object lock = new Object();

public void bookSeat(String seatId, User user) {

    synchronized (lock) {

        if (seats.get(seatId).isAvailable()) {
            seats.get(seatId).book(user);
        }
    }
}
```

### Python

```python
import threading

lock = threading.Lock()

def book_seat(seat_id, user):

    with lock:
        if seats[seat_id].is_available():
            seats[seat_id].book(user)
```

---

## Pattern 2: Read Modify Write

### Problem

Operations such as incrementing a counter are not atomic.

```text
count++

Actually becomes:

1. Read count
2. Add 1
3. Write count
```

### Example

```java
count++;
```

### Race Condition

```text
Initial Count = 5

Thread A reads 5
Thread B reads 5

Thread A writes 6
Thread B writes 6

Expected = 7
Actual = 6
```

---

## Solution 1: Atomic Variable

### Java

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
```

---

## Solution 2: Lock

### Python

```python
import threading

count = 0
lock = threading.Lock()

def increment():

    global count

    with lock:
        count += 1
```

---

## Correctness Decision Tree

```mermaid
flowchart TD

    A[Shared State]

    A --> B[Check Then Act]
    A --> C[Read Modify Write]

    B --> D[Lock]

    C --> E[Atomic Variable]
    C --> F[Lock]
```

---

# 2. Coordination

## What is Coordination

Coordination problems occur when threads need to communicate or pass work to each other.

Typical examples:

* Email Processing
* Notification System
* Job Queue
* Background Workers
* Task Scheduling

---

## Producer Consumer Model

```mermaid
flowchart LR

    A[API Thread]
    A2[API Thread]
    A3[API Thread]
    B[Blocking Queue]
    C[Worker Thread]
    C2[Worker Thread]

    A --> B
    A2 --> B
    A3 --> B
    B --> C
    B --> C2
```

---

## Bad Solution: Busy Waiting

### Java

```java
while (true) {

    if (!queue.isEmpty()) {
        process(queue.poll());
    }
}
```

### Problem

* Wastes CPU
* Constant polling
* Poor scalability

---

## Slightly Better: Sleep Polling

```java
while (true) {

    Task task = queue.poll();

    if (task != null) {
        process(task);
    } else {
        Thread.sleep(100);
    }
}
```

### Problem

* Still wastes CPU
* Adds latency

---

## Best Solution: Blocking Queue

A worker sleeps automatically when no work exists.

The worker wakes automatically when work arrives.

---

## Java Example

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

BlockingQueue<Task> queue =
    new LinkedBlockingQueue<>(1000);

public void submit(Task task) {

    queue.put(task);
}

public void worker() throws Exception {

    while (true) {

        Task task = queue.take();

        process(task);
    }
}
```

---

## Python Example

```python
from queue import Queue

queue = Queue(maxsize=1000)

def submit(task):
    queue.put(task)

def worker():

    while True:

        task = queue.get()

        process(task)
```

---

## Back Pressure

When producers generate work faster than consumers can process it.

### Solution

Use a **Bounded Blocking Queue**

```text
Queue Capacity = 1000

Queue Full

Producer Blocks

System Slows Down Naturally
```

---

## Coordination Flow

```mermaid
flowchart TD

    A[Producer]

    A --> B[Bounded Blocking Queue]

    B --> C[Consumer 1]
    B --> D[Consumer 2]
    B --> E[Consumer 3]
```

---

# 3. Scarcity

## What is Scarcity

Scarcity problems occur when resources are limited.

Examples:

* Database Connections
* External APIs
* File Downloads
* Network Connections
* GPU Resources

---

## Solution 1: Semaphore

Semaphore controls how many threads can access a resource simultaneously.

---

## Example

External API allows only 10 concurrent requests.

```mermaid
flowchart LR

    A[Thread]
    B[Semaphore]
    C[External API]

    A --> B
    B --> C
```

---

## Java Example

```java
import java.util.concurrent.Semaphore;

Semaphore semaphore = new Semaphore(10);

public void callApi() throws Exception {

    semaphore.acquire();

    try {

        performApiCall();

    } finally {

        semaphore.release();
    }
}
```

---

## Python Example

```python
import threading

semaphore = threading.Semaphore(10)

def call_api():

    semaphore.acquire()

    try:

        perform_api_call()

    finally:

        semaphore.release()
```

---

## Why Finally Is Important

Without `finally`

```text
Acquire Permit

Exception Occurs

Permit Never Returned

System Eventually Stops
```

---

## Solution 2: Resource Pool

Used when managing actual reusable objects.

Examples:

* Database Connections
* HTTP Clients
* TCP Connections

---

## Connection Pool Architecture

```mermaid
flowchart TD

    A[Connection Pool]

    A --> B[Connection 1]
    A --> C[Connection 2]
    A --> D[Connection 3]

    E[Worker Thread] --> A
```

---

## Java Example

```java
BlockingQueue<Connection> pool =
    new LinkedBlockingQueue<>(10);

public void executeQuery(String sql)
    throws Exception {

    Connection conn = pool.take();

    try {

        conn.execute(sql);

    } finally {

        pool.put(conn);
    }
}
```

---

## Python Example

```python
from queue import Queue

pool = Queue(maxsize=10)

def execute_query(sql):

    conn = pool.get()

    try:

        conn.execute(sql)

    finally:

        pool.put(conn)
```

---

# Interview Mental Checklist

```mermaid
flowchart TD

    A[Concurrency Problem]

    A --> B{Shared State}

    B -->|Yes| C[Correctness]

    C --> D[Lock]
    C --> E[Atomic Variable]

    A --> F{Work Moving Between Threads}

    F -->|Yes| G[Coordination]

    G --> H[Bounded Blocking Queue]

    A --> I{Limited Resource}

    I -->|Yes| J[Scarcity]

    J --> K[Semaphore]
    J --> L[Resource Pool]
```

---

# Quick Summary

| Category     | Problem                 | Primary Solution         |
| ------------ | ----------------------- | ------------------------ |
| Correctness  | Shared state corruption | Lock, Atomic Variable    |
| Coordination | Thread communication    | Bounded Blocking Queue   |
| Scarcity     | Limited resources       | Semaphore, Resource Pool |

---

# Interview Mapping

| System                | Category     | Solution        |
| --------------------- | ------------ | --------------- |
| Ticket Booking        | Correctness  | Lock            |
| Parking Lot           | Correctness  | Lock            |
| Rate Limiter          | Correctness  | Atomic Variable |
| Email Service         | Coordination | Blocking Queue  |
| Job Scheduler         | Coordination | Blocking Queue  |
| External API Calls    | Scarcity     | Semaphore       |
| Database Pool         | Scarcity     | Resource Pool   |
| File Download Service | Scarcity     | Semaphore       |

