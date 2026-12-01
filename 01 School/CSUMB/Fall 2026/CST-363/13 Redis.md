---
📕 Courses:
  - "!!Intro to Databases"
tags:
  - ComputerScience
  - ComputerScience/Databases
Date Created: 2026-12-01
---
```table-of-contents
```
---
# What is Redis?
- **RE**mote **DI**ctionary **S**erver
- As in-memory NoSQL data store with optional on-disk persistence
	- serves requests sequentially on a main thread; some background I/O work is threaded
	- A "data structure store": Supports strings, hashes, lists, sets, sorted sets, and more
	- Typically delivers sub-millisecond latency for simple operations
- Known for high performance and versatility
- Many production systems use Redis for caching, sessions, rate limiting, messaging, streaming, and lightweight queues
![[Pasted image 20261201105125.png]]

# Comparison to SQL

| **Aspect**        | **SQL Databases**                                          | **Redis**                                                    |
| ----------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| Data Model        | Relational model with structured tables                    | Key-value store with support for multiple native data types  |
| Storage           | Typically disk-based, often with caching performance       | In-memory for speed, with optional on-disk persistence       |
| Query Language    | Uses SQL                                                   | Uses Redis commands (for example, `GET`, `SET`, `HGETALL`)   |
| Typical Strengths | Joins, complex queries, transactions, relational integrity | Caching, low-latency lookups, counters, messaging, streaming |

# Where Traditional RDBMSs Struggle
- **Hot-Read Caching**
	- A small subset of data ("hot" records) is read far more often that the rest
	- Repeated reads can still consume query-planning, buffer-cache, and storage resources
		- Accessing data from RAM is usually much faster than re-reading from disk-backed systems
- **With Redis:**
	- `GET user:1234` is typically very low latency for simple lookups
	- Common eviction policies such as LRU or LFU help keep frequently used data in memory
		- Redis executes direct operations on native data types without SQL query planning
- **High-Frequency Counters & Concurrency**
	- Frequently updating the same counter can become a hotspot under heavy write load
	- In an RDBMS, each update still participates in transaction/concurrency control
	- Under sustained write pressure, MVCC bookkeeping and VACUUM work add overhead
> PostgreSQL is designed for transactional correctness and concurrency, not as a specialized in-memory counter engine
- **With Redis:**
	- `INCR page:view:5678` is atomic and `O(1`
		- Redis serves commands sequentially on a single main thread
- **Ephemeral State & Session Management:**
	- Short lived data such as sessions, feature flags, and temporary locks often expires on its own
	- Frequent `INSERT`/`DELETE` churn increases index maintenance overhead
	- In an RDBMS, this can create table bloat and add `VACUUM` overhead
- **With Redis:**
	- Keys can have a `TTL`, so temporary state expires automatically
	- Redis handles expiration internally and avoids VACUUM-style table cleanup
	- Native types like strings, hashes, lists, and sets supports fast state lookups
- **Event Streaming:**
	- Many applications need an append-only event log that multiple consumers can process
	- In an RDBMS, building replayable streams and coordinated consumers usually requires extra schema, polling, and application logic
	- Scaling many consumers cleanly can become awkward when the database is also serving OLTP traffic
- **With Redis Streams:**
	- Append-only log of events
	- Consumer groups for work distribution
	- Replayable history and acknowledgment-based processing
- **Messaging & Event Streaming**:
	- Applications often need both live notifications and replayable event logs
	- In an RDBMS, these patterns usually require extra tables, polling, and coordination logic
- **With Redis:**
	- **Pub/Sub** for live fan-out to active subscribers
	- **Streams** for persisted event logs, consumer groups, and replay
- **Heavy Analytical & Batch Workloads**:
	- Large scans, joins, and aggregations can interfere with online transaction processing (OLTP), meaning the day-to-day reads and writes an app depends on
	- Long-running analytical queries may consume CPU, memory, and I/O needed by transactional workloads
	- Many systems separate real-time serving from deep analytics for this reason
- **With Redis:**
	- Good for near-real-time counters, rolling windows, cached aggregates, and recent metrics
	- RedisTimeSeries can store and aggregate time-series data efficiently
	- Deep historical analytics and batch jobs usually still belong in PostgreSQL or a data warehouse

# Core Data Structures
- Redis has **5 classic core data structures**
- In all cases, data is stored under a key
	- **String**: A sequence of bytes
	- **Hash**: A collection of field-value pairs
		- like a Python dictionary
	- **List**: An ordered sequence of strings
	- **Set**: An unordered collection of unique strings
	- **Sorted Set**: A collection of unique strings ordered by score

| **Data Type**  | Common Commands   | **Typical Use**                               |
| -------------- | ----------------- | --------------------------------------------- |
| **String**     | `SET/GET/INCRBY`  | Counters, flags                               |
| **Hash**       | `HSET/HGETALL`    | User profiles                                 |
| **List**       | `RPUSH/LRANGE`    | Log buffers, task queues                      |
| **Set**        | `SADD/SMEMBERS`   | Unique tags                                   |
| **Sorted Set** | `ZADD/ZRANGE`     | Leaderboards, feeds                           |
| **Stream**     | `XADD/XREADGROUP` | Event logs, consumer groups, replayable feeds |

# Memory-Oriented Caveats
> Redis is fast because the working dataset lives primarily in RAM - here's how to keep it that way

| **Lever**                       | **Why it matters**                                   | **Quick Tips**                                                                                                    |
| ------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `maxmemory`                     | Sets an upper bound on dataset memory                | Leave headroom and monitor with `INFO MEMORY`                                                                     |
| **Eviction policy**             | Decides which keys are removed when memory is full   | Examples: `allkeys-lru` for caches, `volatile-ttl` when only expiring keys should be evicted                      |
| **Big-key anti-pattern**        | Large keys can increase latency and slow replication | Prefer many smaller keys over few very large ones                                                                 |
| **Memory-efficient structures** | Same task, less RAM                                  | Bitmaps for compact flags HyperLogLog for approximate cardinality<br>Bloom filters for probable membership checks |
| **Diagnostics**                 | Spot trouble early                                   | `MEMORY USAGE <key>`<br>`MEMORY DOCTOR`<br>`MEMORY STATS`                                                         |
- **Rule of thumb**: If a key or value becomes very large, it can waste memory and increase latency - consider splitting it up or using a leaner structure

# Hands-on: Basic Commands
- Access the Redis command line interface with `redis-cli`
- In our course Docker setup:
```docker
docker exec -it cst363-redis redis-cli
```

1. Strings & counters
```redis
SET page_views 0
INCRBY page_views 42
GET page_views # 42
```

2. Lists
```redis
RPUSH recent_log "user123 signup" "user123 click"
LRANGE recent_log 0 -1
```

3. Sets and Membership
```redis
SADD online_users u1 u2 u3
SCARD online_users
SISMEMBER online_users u2
```

4. Pub/Sub Teaser
```redis
SUBSCRIBE classroom

# in another shell
PUBLISH classroom "Hello CST 363"
```
> Pub/Sub delivers messages to currently connected subscribers only; it does not store messages for replay later

# Redis Persistence and Durability
> Isn't everything lost on reboot?

| **Mechanism**              | **What it Does**                                                  | **Write Frequency**                                      | **Disk footprint**      | Worst-case Data Loss**                       |
| -------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------- | ----------------------- | -------------------------------------------- |
| **RDB snapshot**           | Creates a point-in-time snapshot of the dataset in an `.rdb` file | On a schedule (for example, `save 900 1`, `save 300 10`) | Compact, binary file    | Writes since the last snapshot               |
| **AOF (Append-Only File)** | Logs each write operation and replays it on restart               | `appendfsync always` \| `everysec` \| `no`               | Usually larger than RDB | 0 s with `always`; about 1 s with `everysec` |
- "Data loss" here means writes not yet persisted if the server crashes

# Common Production Pattern
```redis
appendonly yes # enable AOF
appendfsync everysec # fsync about once per second
save 3600 1 # RDB snapshot every hour
```
- *Combines low data-loss risk from AOF with compact periodic RDB snapshots for backups and faster restarts*

# Redis + PostgreSQL
- **Read-through cache**
	- Flash route checks Redis first; on a miss, it queries Postgres and caches the result with a TTL
- **Async persistence via Redis Streams**
	- App appends events to a Redis **Stream**; a separate worker persists them to Postgres asynchronously
- **Real-time counters**
	- `INCR` in Redis for fast counters; periodic ETL moves aggregates to Postgres for durable analytics
- **Post/Sub fan-out** for live WebSocket notifications while Postgres remains the source of truth
	- Publisher sends one message to a channel
	- Redis immediately delivers it to active subscribers on that channel

# NBA Play-by-Play App
- **Real-time replay + durable storage**
- Simulated live multi-game replay of NBA play-by-play
- Accelerated or real-time playback via `SIM_SPEED`
- **Redis** for low-latency fan-out and caching
- **Postgres** for durable event logging
- Browser dashboard via Flask + Server-Sent Events (SSE)

# Data Ingestion & Scheduling
- **Read CSV** (`pbp2023.csv`) into Pandas
- **Filter** to a few games on a certain date (here 2023-03-24)
- **Compute** `elapsed_seconds` per event:
```
elapsed = minutes*60 + seconds + periods_before*period_length
```
- **Seed a min-heap** with each game's first event
```
heap = [(elapsed0, game_id, idx0, events0), ...]
```

# Real-Time Replay Loop
- **Pop** next event from heap -> `(sim_t, gid, idx, evts)`
- **Sleep** until the target replay time for that event
	- Derived from `sim_t / SIM_SPEED`
- **Publish** payload -> Redis Pub/Sub + cache
- **Batch** payload -> Postgres `INSERT ... executemany
- **Push** the next event for that game back into the heap
- Repeat until the heap is empty

# Redis: Real-Time Layer
- **Pub/Sub**
	- `r.publish("pbp_live", payload_json)`
	- Flask SSE subscribes -> pushes to browser
- **Cache**
	- `r.set("game:{id}:latest", payload_json, ex=120)`
	- Quick lookup of current score/state

# Postgres: Durable Log
- Table `pbp(ts timestamptz, game_id text, ...)`
- Batched writes (`200` events per COMMIT)
- Index on `(game_id, ts)` for fast history queries
- Enables audit, replay, analytics after the demo

# Flask + SSE Front-End
- `/` -> renders Bootstrap dashboard
- `/events` -> SSE endpoint using `redis.pubsub().listen()`
- Browser JS:
	- `js<br />const es = new EventSource("/events");<br />es.onmessage = ev -> { ... }<br />`
- Updates:
	- Scoreboard cards per game
	- Live feed list (last 100 plays)

# Why This Architecture?

| **Concern**          | **Tool** | **Role**                                    |
| -------------------- | -------- | ------------------------------------------- |
| Real-time updates    | Redis    | Pub/Sub & in-memory cache                   |
| Durable persistence  | Postgres | Batched event store                         |
| Simple streaming     | SSE      | Server-sent events -> browser `EventSource` |
| Merge multiple feeds | Heap     | Time-ordered "live" event scheduling        |

# Possible Enhancements
- **Scale fan-out**: Redis Streams, Kafka, or WebSockets
- **Async I/O**: FastAPI/Quart + async Redis client
- **Historical API**: add `/history?game_id=?` querying Postgres
- **Schema enhancements**: Numeric time fields, PKs, constraints
- **Simplify demo**: flatten+sort or `heapq.merge` for static CSV
---
# References
1. 