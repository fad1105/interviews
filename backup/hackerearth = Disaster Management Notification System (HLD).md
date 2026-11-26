
https://chatgpt.com/share/6a74742f-808c-83ee-a5d6-007725cf2c71

Yes. This is a classic **System Design (HLD)** interview question asked in companies like Uber, Amazon, Google, Microsoft, Walmart, Flipkart, etc.

Your requirements are good, but they need to be organized. Below is a complete High Level Design (HLD).

---

# Disaster Management Notification System (HLD)

## Problem Statement

Design a nationwide Disaster Management Notification System that can notify all users within a disaster region in **5-10 minutes**.

The application is **pre-installed on every smartphone**.

Government authorities (IMD, Disaster Management Authority, etc.) can create disaster alerts.

Users entering the affected region after the alert should also receive the notification.

Scale:

* 1 Billion users
* 10 disaster events/day
* 10 Million affected users/event

---

# Functional Requirements

### 1. Government can create Disaster Alert

Input

* Disaster Type (Flood, Earthquake, Cyclone...)
* Latitude
* Longitude
* Radius
* Severity
* Start Time
* Expiry Time
* Message

Example

```
Earthquake

Lat : 12.9716
Long : 77.5946

Radius : 25 KM

Severity : HIGH
```

---

### 2. User Location Update

The app periodically sends

```
UserId

Latitude

Longitude

Timestamp
```

Example

```
User123

12.9701

77.6020

2:15 PM
```

---

### 3. Send Notification

When disaster is created

Find all users inside radius

Send Push Notification

---

### 4. Retry Failed Notification

If notification fails

Retry

```
3 retries

Exponential Backoff
```

---

### 5. User Entering Later

Example

```
2:00 PM

Disaster Created
```

User

```
2:15 PM

Outside Region
```

At

```
2:30 PM

Moves Inside Region
```

System should immediately notify user.

---

### 6. Disaster Expiry

After expiry time

No more notifications.

---

# Non Functional Requirements

### Availability

99.99%

---

### Reliability

No notification loss

---

### Scalability

Support

```
1 Billion users

100 Million notifications/day
```

---

### Latency

Government request

```
< 2 seconds
```

Notification Delivery

```
Within 5-10 minutes
```

---

### Fault Tolerance

Retry notification

Recover from server failure

---

### Consistency

Eventual consistency is acceptable.

---

# Capacity Estimation

## Users

```
1 Billion
```

---

### Location Updates

Suppose

```
Every 5 minutes
```

Total/day

```
1B × 288

≈288 Billion updates/day
```

---

### Storage

Assume

```
20 bytes/location
```

Retention

```
1 Week
```

```
1B × 2000 bytes

≈2 TB (active snapshot)

Historical data much larger
```

---

### Notifications

```
10 disasters/day

10 Million users/disaster

100 Million notifications/day
```

---

# High Level Architecture

```text
                     Government Portal
                            |
                            |
                     Disaster Service
                            |
                  Publish Disaster Event
                            |
                     Kafka / Event Bus
                            |
          -----------------------------------
          |                                 |
          |                                 |
 Location Matching Service          Audit Service
          |
Find Users inside Radius
          |
Publish Notification Jobs
          |
       Kafka Queue
          |
   ------------------------
   |          |          |
Worker     Worker     Worker
   |          |          |
 Push Notification Service
          |
   FCM / APNS / Cell Broadcast
          |
      User Mobile App
```

---

# Major Components

## 1. Government Portal

Used by

* IMD
* Government
* Disaster Authority

Functions

```
Create Alert

Update Alert

Cancel Alert
```

---

## 2. Disaster Service

Responsible for

```
Validate request

Store disaster

Publish event
```

Database

```
Disaster Table
```

---

### Disaster Schema

```
Disaster

id

type

latitude

longitude

radius

severity

message

startTime

expiryTime

status
```

---

## 3. Location Service

Receives

```
Current user location
```

API

```
POST /location
```

Stores latest location.

---

Location Table

```
UserId

Latitude

Longitude

Timestamp
```

---

## 4. Geo Spatial Database

Need efficient

```
Find users within radius
```

Possible technologies

* PostGIS
* MongoDB Geo Index
* Elasticsearch Geo
* Redis GEO
* H3/S2 Geospatial Indexing (preferred for massive scale)

---

Example

```
Find users

within 20 KM
```

instead of scanning

```
1 Billion users
```

---

## 5. Matching Service

Input

```
Disaster Created
```

Query

```
Find users

inside radius
```

Output

```
Notification Jobs
```

---

## 6. Kafka

Decouple

```
Matching

Notification
```

Benefits

* Retry
* High throughput
* Scalability
* Backpressure handling

Topics

```
Disaster Created

Notification Jobs

Retry Queue
```

---

## 7. Notification Service

Consumes

Notification Jobs

Sends Push Notification

Using

* FCM (Android)
* APNS (iPhone)
* Cell Broadcast (Emergency Alerts)

---

## 8. Retry Service

If push fails

```
Retry

1 minute

5 minute

15 minute
```

After retries

Dead Letter Queue (DLQ)

---

## 9. User Entry Detection

Challenge

User wasn't inside area initially.

Solution

Every location update

```
Check active disasters
```

If

```
User enters region

AND

Not notified
```

Send notification immediately.

Maintain

```
Notification History

(UserId, DisasterId)
```

to prevent duplicate notifications.

---

# Database Design

## User Table

```
User

userId

deviceToken

platform

status
```

---

## Location Table

```
Location

userId

latitude

longitude

updatedAt
```

---

## Disaster Table

```
Disaster

id

type

latitude

longitude

radius

severity

message

expiry
```

---

## Notification Table

```
Notification

notificationId

userId

disasterId

status

retryCount

createdAt
```

---

# APIs

## Create Disaster

```
POST /disasters
```

Request

```json
{
  "type":"Flood",
  "latitude":12.9,
  "longitude":77.6,
  "radius":25,
  "severity":"HIGH",
  "message":"Move to safe place."
}
```

---

## Update Location

```
POST /location
```

```json
{
  "userId":123,
  "latitude":12.9,
  "longitude":77.6
}
```

---

## Get Active Disaster

```
GET /disasters/active
```

---

# Scaling Strategy

## Location Service

Scale Horizontally

```
Load Balancer

↓

Location Service

↓

100 Pods
```

---

## Kafka

Partition

```
Region-wise

or

Geo Hash
```

---

## Notification Workers

Autoscale

```
100 Workers

↓

500 Workers

↓

1000 Workers
```

Based on queue size.

---

## Geo Partitioning

Partition users using

```
GeoHash

or

Uber H3

or

Google S2
```

Instead of scanning

```
1 Billion users
```

Search only nearby cells.

---

# Failure Handling

### Notification Failure

```
Retry

↓

DLQ
```

---

### Kafka Failure

Replication Factor = 3

---

### Database Failure

Primary + Multiple Read Replicas

---

### Service Failure

Kubernetes restarts failed pods.

---

# Monitoring

* Notification success rate
* Notification latency (P50, P95, P99)
* Queue lag
* Active disasters
* Retry count
* Failed notifications
* Location update rate

---

# End-to-End Flow

```text
                    IMD / Government
                           |
                     Create Disaster
                           |
                           V
                  Disaster Service
                           |
                           V
                    Disaster Database
                           |
                           V
                  Publish Event (Kafka)
                           |
                           V
                 Geo Matching Service
                           |
          Find Users inside Radius (Geo DB)
                           |
                           V
              Notification Jobs (Kafka)
                           |
                -----------------------
                |         |           |
              Worker    Worker      Worker
                |         |           |
                +---------+-----------+
                          |
                          V
               Push Notification Service
                          |
                FCM / APNS / Cell Broadcast
                          |
                          V
                     Mobile Application

----------------------------------------------------

User Location Updates

Mobile App
      |
POST /location
      |
Location Service
      |
Geo Database
      |
Check Active Disasters
      |
If user enters disaster region
      |
Trigger Notification
```

# Design Decisions

| Requirement              | Design Choice                                                                   |
| ------------------------ | ------------------------------------------------------------------------------- |
| 1 Billion users          | Horizontal scaling                                                              |
| Find users within radius | H3/S2 geospatial indexing                                                       |
| 5–10 minute delivery     | Kafka + parallel notification workers                                           |
| Avoid duplicate alerts   | Notification History table                                                      |
| User enters region later | Check active disasters on every location update                                 |
| Notification failure     | Retry with exponential backoff + DLQ                                            |
| High availability        | Replicated Kafka, load balancers, stateless services                            |
| High throughput          | Partition Kafka by geospatial region                                            |
| Fast location queries    | Geo-indexed database (PostGIS, MongoDB Geo, Elasticsearch, Redis GEO, or H3/S2) |

This HLD is at the level expected in most senior backend/system design interviews and covers the core architecture, APIs, databases, scalability, reliability, and end-to-end data flow.


Below is a **Mermaid Architecture Diagram** suitable for an HLD interview. You can paste it into **draw.io (Mermaid)**, **GitHub**, **Notion**, or the **Mermaid Live Editor**.

---

# Overall Architecture Diagram

```mermaid
flowchart LR

    %% External Actors
    GOV[Government / IMD Portal]
    USER[Mobile App]

    %% API Layer
    LB[API Gateway / Load Balancer]

    %% Core Services
    DS[Disaster Service]
    US[User Service]
    LS[Location Service]
    GS[Geo Matching Service]
    NS[Notification Service]
    RS[Retry Service]

    %% Databases
    DDB[(Disaster DB)]
    UDB[(User DB)]
    LDB[(Geo Location DB<br/>H3 / PostGIS)]
    NDB[(Notification DB)]

    %% Messaging
    K1[(Kafka<br/>Disaster Events)]
    K2[(Kafka<br/>Notification Jobs)]
    DLQ[(Dead Letter Queue)]

    %% Push Provider
    PUSH[FCM / APNS / Cell Broadcast]

    %% Government Flow
    GOV --> LB
    LB --> DS
    DS --> DDB
    DS --> K1

    %% Disaster Processing
    K1 --> GS
    GS --> LDB
    GS --> K2

    %% Notification Processing
    K2 --> NS
    NS --> PUSH
    PUSH --> USER

    %% Notification Status
    NS --> NDB

    %% Retry
    NS -- Failed --> RS
    RS --> K2
    RS --> DLQ

    %% User Location Update
    USER --> LB
    LB --> LS
    LS --> LDB

    %% User Management
    LB --> US
    US --> UDB

    %% New User Enters Disaster Zone
    LS --> GS
```

---

# Service Communication Flow (Sequence)

```mermaid
sequenceDiagram

participant Gov as Government Portal
participant DS as Disaster Service
participant Kafka as Kafka
participant GM as Geo Matching Service
participant GeoDB as Geo DB
participant NS as Notification Service
participant Push as FCM/APNS
participant User as Mobile App

Gov->>DS: Create Disaster Alert
DS->>GeoDB: Save Disaster
DS->>Kafka: Publish Disaster Event

Kafka->>GM: Disaster Event

GM->>GeoDB: Find Users Within Radius

GeoDB-->>GM: User List

GM->>Kafka: Publish Notification Jobs

Kafka->>NS: Notification Job

NS->>Push: Send Push Notification

Push->>User: Emergency Alert

NS->>GeoDB: Update Notification Status

alt Push Failed
    NS->>Kafka: Retry Queue
end
```

---

# User Enters Disaster Region Later

```mermaid
sequenceDiagram

participant User
participant LocationService
participant GeoDB
participant GeoMatching
participant Notification
participant Push

User->>LocationService: Send Current Location

LocationService->>GeoDB: Update Latest Location

LocationService->>GeoMatching: Check Active Disasters

GeoMatching->>GeoDB: Is user inside active disaster radius?

GeoDB-->>GeoMatching: YES

GeoMatching->>Notification: Create Notification Job

Notification->>Push: Send Push

Push->>User: Emergency Notification
```

---

# Internal Notification Pipeline

```
    A["Disaster Created"]
        |
        v
    B["Kafka Disaster Topic"]
        |
        v
    C["Geo Matching Workers"]
        |
        v
    D["Find Users in Radius"]
        |
        v
    E["Kafka Notification Topic"]
        |
        +-------------------+
        |                   |
        v                   v
    Worker1             Worker2
        |                   |
        +---------+---------+
                  |
                  v
        NotificationService
                  |
          +-------+-------+
          |               |
          v               v
       Success         Failure
          |               |
          v               v
 Notification DB     Retry Queue
                          |
                          v
                    Retry Service
                          |
                          v
                  Notification Topic
```

---

# Final HLD Architecture (Interview Version)

```text
                  +-------------------------+
                  | Government / IMD Portal |
                  +------------+------------+
                               |
                               v
                     API Gateway / LB
                               |
         +---------------------+----------------------+
         |                     |                      |
         |                     |                      |
         v                     v                      v
  Disaster Service      User Service         Location Service
         |                     |                      |
         |                     |                      |
         v                     v                      v
  Disaster DB             User DB            Geo Location DB
         |                                          ^
         |                                          |
         +-------------> Kafka ----------------------+
                              |
                              v
                    Geo Matching Service
                              |
                    Find Users in Radius
                              |
                              v
                 Kafka Notification Topic
                              |
               +--------------+--------------+
               |              |              |
               v              v              v
          Notification   Notification   Notification
             Worker         Worker         Worker
               \              |              /
                \             |             /
                 +------------+------------+
                              |
                    Notification Service
                              |
                    FCM / APNS / Cell Broadcast
                              |
                              v
                       Mobile Applications

                 Failed Push
                      |
                      v
                Retry Service
                      |
                      v
                 Dead Letter Queue
```

This architecture is the level of detail typically expected in an **SDE-2/L5 System Design interview**, showing clear separation of services, asynchronous communication via Kafka, geospatial querying, notification fan-out, retries, and handling users who enter the disaster zone after the alert is created.
