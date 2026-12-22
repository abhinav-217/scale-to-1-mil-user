# 🚀 Scale From Zero to Millions of Users

> Short revision notes on scaling a system, step by step.
> Source: ByteByteGo, *Scale From Zero To Millions Of Users*

## 📚 Contents

1. [Single Server Setup](#1-single-server-setup)
2. [Database](#2-database)
3. [Vertical vs Horizontal Scaling](#3-vertical-vs-horizontal-scaling)
4. [Load Balancer](#4-load-balancer)
5. [Database Replication](#5-database-replication)
6. [Cache](#6-cache)
7. [Content Delivery Network (CDN)](#7-content-delivery-network-cdn)
8. [Stateless Web Tier](#8-stateless-web-tier)
9. [Multiple Data Centres](#9-multiple-data-centres)
10. [Message Queue](#10-message-queue)
11. [Logging, Metrics, Automation](#11-logging-metrics-automation)
12. [Database Scaling](#12-database-scaling)
13. [Final Checklist](#13-final-checklist)

---

## 1. Single Server Setup

- **All on one server:** web app, DB, cache, etc.

```mermaid
sequenceDiagram
    participant U as User
    participant D as DNS
    participant W as Web Server
    U->>D: api.mysite.com
    D-->>U: 15.125.23.214
    U->>W: HTTP request
    W-->>U: HTML / JSON
```

- **DNS:** usually a paid 3rd-party service
- **Web app:** server-side (Java, Python: logic, storage) + client-side (HTML, JS: presentation)
- **Mobile app:** HTTP + **JSON** (simple API response format), e.g. `GET /users/12`

## 2. Database

- User growth → separate **web tier** and **data tier** → scale independently

| Basis | Relational (RDBMS/SQL) | Non-relational (NoSQL) |
|---|---|---|
| Examples | MySQL, PostgreSQL, Oracle | Cassandra, DynamoDB, HBase, CouchDB, Neo4j |
| Storage | Tables, rows | Key-value, graph, column, document |
| Joins | Supported | Generally not supported |

- **Default:** relational (40+ years, proven)
- **Consider NoSQL for:**
  - Super-low latency
  - Unstructured / non-relational data
  - Only serialise/deserialise (JSON, XML, YAML)
  - Massive data

## 3. Vertical vs Horizontal Scaling

| Vertical (Scale up) | Horizontal (Scale out) |
|---|---|
| Add CPU, RAM to server | Add more servers |
| Simple, good for low traffic | Better for large scale |
| Hard limit, no failover/redundancy | Overcomes these limits |

## 4. Load Balancer

- **Problem:** one web server → offline = site down, overload = slow/failed requests
- **LB:** evenly distributes traffic across a load-balanced server set

```mermaid
flowchart LR
    U[User] -->|Public IP| LB[Load Balancer]
    LB -->|Private IP| S1[Server 1]
    LB -->|Private IP| S2[Server 2]
```

- **Private IP:** same-network only, not internet-reachable → better security
- **Failover:** Server 1 fails → traffic to Server 2 → add healthy replacement
- **Growth:** add servers → LB auto-routes to them

## 5. Database Replication

- **Master:** writes (insert, update, delete) → replicates to **slaves**
- **Slaves:** data copies, reads only
- **Reads >> writes** → usually more slaves than masters

```mermaid
flowchart LR
    W[Web Servers] -->|Writes| M[(Master)]
    M -->|Replicate| S[(Slaves)]
    W -->|Reads| S
```

- **Benefits:**
  - **Performance:** parallel reads across slaves
  - **Reliability:** copies in multiple locations → survives disasters
  - **High availability:** one DB offline → use another
- **Failures:**
  - **Only slave down:** reads → master temporarily → replace slave
  - **One of many slaves down:** reads → healthy slaves → replace
  - **Master down:** promote slave → add new slave
- **Promotion catch:** slave may be stale → run **data recovery scripts**
- **Alternatives:** multi-master, circular replication (more complex)

## 6. Cache

- **What:** temporary in-memory store for costly results / frequent data
- **Why:** repeated DB calls slow the app
- **Benefits:** faster, less DB load, scales independently
- **Read-through:** check cache → hit: return | miss: query DB → store → return

```python
# Memcached API
SECONDS = 1
cache.set('myKey', 'hi there', 3600 * SECONDS)
cache.get('myKey')
```

### Considerations

- **When:** frequent reads, rare writes
- **Volatile:** restart = data lost → keep important data in persistent store
- **Expiry:**
  - None → stays in memory permanently
  - Too short → frequent DB reloads
  - Too long → stale data
- **Consistency:** DB + cache updates not in one transaction → may mismatch (harder across regions; *Facebook's "Scaling Memcache"*)
- **SPOF** (one failure stops whole system) → multiple cache servers across data centres
- **Overprovision memory:** buffer for growing usage
- **Eviction (cache full):** **LRU** (most popular), LFU, FIFO

## 7. Content Delivery Network (CDN)

- **What:** geographically spread servers for **static content** (images, videos, CSS, JS)
- **Closer server → faster load** (e.g. CDN 30 ms vs origin 120 ms)
- **Dynamic content caching:** HTML cached by path, query string, cookies, headers
- **Flow:**
  1. User A requests file via CDN URL (CloudFront, Akamai)
  2. Cache miss → CDN fetches from **origin** (web server / Amazon S3)
  3. Origin returns file + optional **TTL** header
  4. CDN caches → returns to A
  5. User B gets cached copy until TTL expires

### Considerations

- **Cost:** pay for data transfer → remove rarely used assets
- **Expiry:** too long → stale | too short → repeated origin fetches
- **Fallback:** CDN outage → clients fetch from origin
- **Invalidation:** vendor APIs or **versioning** (`image.png?v=2`)

## 8. Stateless Web Tier

- **State:** client data (e.g. session) remembered between requests

| Stateful | Stateless |
|---|---|
| State kept on web server | State in shared store |
| Same user → same server | Any server handles any request |
| Hard to add/remove servers, handle failures | Simple, robust, scalable |

- **Sticky sessions:** LB pins user to a server → adds overhead
- **Shared store:** RDBMS, Memcached/Redis, NoSQL (chosen: easy to scale)
- **Autoscaling:** servers added/removed by traffic load

## 9. Multiple Data Centres

- **Why:** global users → better availability and experience
- **GeoDNS:** user location → nearest DC (US-East x%, US-West (100 − x)%)
- **DC outage:** 100% traffic → healthy DC
- **Challenges:**
  - **Traffic redirection:** GeoDNS
  - **Data sync:** failover DC may lack data → replicate across DCs (Netflix: asynchronous)
  - **Test/deploy:** test from different locations, automate deployment for consistency

## 10. Message Queue

- **What:** durable, in-memory buffer for **asynchronous** communication

```mermaid
flowchart LR
    P[Producer] -->|Publish| Q[[Message Queue]]
    Q -->|Consume| C[Consumer]
```

- **Decoupling:** either side can work while the other is unavailable
- **Example:** photo crop/blur/sharpen → web servers queue jobs → workers process
- **Independent scaling:** long queue → add workers | mostly empty → reduce

## 11. Logging, Metrics, Automation

- **Good practice for small sites → essential at large scale**
- **Logging:** track errors (per server or centralised)
- **Metrics:** business insight + system health
  - **Host:** CPU, memory, disk I/O
  - **Aggregated:** whole DB/cache tier
  - **Business:** DAU, retention, revenue
- **Automation:** CI (verify each check-in), automated build/test/deploy → higher productivity

## 12. Database Scaling

### Vertical

- Add CPU, RAM, disk (AWS RDS: up to **24 TB RAM**)
- **Stack Overflow (2013):** 10M+ monthly unique visitors, only **1 master DB**
- **Drawbacks:** hardware limits, higher SPOF risk, high cost

### Horizontal (Sharding)

- Split DB into **shards:** same schema, unique data
- **Routing:** `user_id % 4` → Shard 0–3
- **Sharding (partition) key:** 1+ columns deciding data location; key goal → **even distribution**
- **Challenges:**
  - **Resharding:** shard full / uneven growth → change function, move data (common technique: **consistent hashing**)
  - **Celebrity (hotspot):** Katy Perry, Justin Bieber, Lady Gaga on one shard → read overload → shard per celebrity, maybe partition further
  - **Joins:** hard across shards → **de-normalise**
- **Also:** move some non-relational functions to NoSQL → less DB load

## 13. Final Checklist

- [x] Keep web tier **stateless**
- [x] Build **redundancy** at every tier
- [x] **Cache** as much as possible
- [x] Support **multiple data centres**
- [x] Host static assets in **CDN**
- [x] **Shard** the data tier
- [x] Split tiers into **individual services**
- [x] **Monitor** and **automate**

> 💡 Scaling is an **iterative process**.
