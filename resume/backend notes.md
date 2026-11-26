
```mermaid
flowchart TB
    Client["Web / Mobile Client"]
    AdminUser["Admin User"]

    LB["Nginx / Load Balancer"]

    Django["Django Application"]
    API["Django REST API"]
    Admin["Django Admin"]
    ASGI["Django Channels<br/>ASGI Server"]

    DB[("PostgreSQL")]

    RabbitMQ[("RabbitMQ<br/>Celery Broker")]

    Beat["Celery Beat<br/>Scheduler"]

    DefaultWorker["Celery Workers<br/>queue: default"]
    LongWorker["Long Running Workers<br/>queue: long_running"]

    Redis[("Redis<br/>Channels Layer")]

    External["External Services / APIs"]

    %% Incoming traffic
    Client --> LB
    AdminUser --> LB

    LB --> API
    LB --> ASGI
    LB --> Admin

    %% Django
    API --> Django
    Admin --> Django
    ASGI --> Django

    Django --> DB

    %% Celery scheduling
    Admin -->|"Create / update schedule"| DB
    Beat -->|"Read schedules"| DB
    Beat -->|"Publish scheduled task"| RabbitMQ

    %% Task dispatch
    Django -->|"Send async task"| RabbitMQ

    %% RabbitMQ queues
    RabbitMQ -->|"default queue"| DefaultWorker
    RabbitMQ -->|"long_running queue"| LongWorker

    %% Workers
    DefaultWorker --> DB
    LongWorker --> DB

    DefaultWorker --> External
    LongWorker --> External

    %% Channels
    ASGI <--> Redis

    DefaultWorker -. "Events / notifications" .-> Redis
    LongWorker -. "Progress / notifications" .-> Redis

    %% Browser websocket
    Redis -. "WebSocket events" .-> ASGI

```


```mermaid
flowchart LR
    subgraph Application["Application"]
        Web["Django API/Admin<br/>Gunicorn"]
        ASGI["Django Channels<br/>Uvicorn/Daphne"]
    end

    subgraph Celery["Celery"]
        Beat["Celery Beat"]
        WDefault["Worker<br/>default"]
        WLong["Worker<br/>long_running"]
    end

    subgraph Infrastructure["Infrastructure"]
        Rabbit[("RabbitMQ")]
        Redis[("Redis")]
        PostgreSQL[("PostgreSQL")]
    end

    Web --> PostgreSQL
    Web --> Rabbit
    Web --> Redis

    ASGI --> PostgreSQL
    ASGI --> Redis

    Beat --> PostgreSQL
    Beat --> Rabbit

    Rabbit --> WDefault
    Rabbit --> WLong

    WDefault --> PostgreSQL
    WLong --> PostgreSQL

    WDefault -.-> Redis
    WLong -.-> Redis

```


```mermaid
sequenceDiagram
    participant A as Admin User
    participant D as Django Admin
    participant DB as PostgreSQL
    participant B as Celery Beat
    participant R as Redis
    participant W as Long Task Worker
    participant WS as Django Channels

    A->>D: Create scheduled task
    D->>DB: Save schedule

    B->>DB: Check scheduled tasks
    DB-->>B: Task is due

    B->>R: Publish task
    R->>W: Deliver long_running task

    W->>DB: Update task status
    W->>R: Publish progress event

    R->>WS: WebSocket event
    WS-->>A: Task progress

    W->>DB: Mark task completed
    W->>R: Publish completion event
    R->>WS: WebSocket event
    WS-->>A: Task completed

```


```
django-web
    └── API + Admin

django-asgi
    └── WebSockets / Channels

celery-beat
    └── Scheduling

celery-worker-default
    └── Short/normal tasks

celery-worker-long
    └── Long-running tasks

celery-worker-email
    └── Email tasks

rabbitmq
    └── Celery broker

redis
    └── Django Channels layer

postgresql
    └── Application + task state

```