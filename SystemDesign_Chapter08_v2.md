# Chapter 8: Design a URL Shortener — Delivery Framework Edition

> Structured using the FAANG Delivery Framework:
> **Requirements → Core Entities → API → High-Level Design → Deep Dives**

---

## 1. Requirements (~5 minutes)

### Functional Requirements

These are the "Users should be able to..." statements. Keep it to **exactly 3** — resist the urge to add more.

| # | Functional Requirement |
|---|------------------------|
| **FR1** | Users should be able to **create a short URL** from a long URL |
| **FR2** | Users should be able to **click a short URL** and get redirected to the original long URL |
| **FR3** | Users should be able to **optionally pick a custom** short link (nice-to-have, deprioritize) |

**Why only these 3?** Everything else (analytics, expiry, user accounts) is a feature you can mention but should NOT design for. The interviewer will steer you if they want more. Keeping scope tight is what separates passing candidates from failing ones.

### Non-Functional Requirements

Framed with specifics — not generic "should be fast" statements.

| # | Non-Functional Requirement | Why it matters |
|---|---------------------------|----------------|
| **NFR1** | System should be **highly available** (prioritize availability over consistency — AP system) | A short link failing to redirect is a terrible user experience. Stale data is acceptable briefly (eventual consistency). |
| **NFR2** | **URL redirection should be low latency** (< 100ms p99) | Redirects happen on every click — users expect instant navigation. This is the hot path. |
| **NFR3** | System should **scale to 100M+ new URLs/day** with a 10:1 read-to-write ratio | Read-heavy workload (~12K reads/sec vs ~1.2K writes/sec). This shapes caching and DB strategy. |
| **NFR4** | Short URLs should **not be guessable/enumerable** (security consideration) | Sequential IDs leak information; users could scrape other people's URLs. |

### Capacity Estimation — Only Where It Influences Design

Skip the generic "how much storage" math unless it drives a decision. Here, **one number matters**:

> **How long should the hash be?**

- Character set: `[0-9, a-z, A-Z]` = **62 characters**
- Total URLs to support over 10 years: `100M/day × 365 × 10` = **365 billion**
- Smallest `n` where `62^n ≥ 365B` → **n = 7** (since 62^7 ≈ 3.5 trillion)
- **This directly drives the design**: our shortURL is exactly `{domain}/{7-char hash}`

Other numbers (for context, not for lengthy calculation):

| Metric | Value |
|--------|-------|
| Write QPS | ~1,160/sec |
| Read QPS | ~11,600/sec |
| Storage (10 yr) | ~365 TB |

> "We're dealing with a large, read-heavy, distributed system. I'll do specific math when it impacts a design decision."

---

## 2. Core Entities (~2 minutes)

Jot these down as a simple bulleted list. Don't define full schemas yet — that comes during High-Level Design when you know what state changes per request.

- **URL** — the core resource. Has a short form and a long form.
- **User** — the creator of a short URL (optional — system can work without auth).

That's it. This is a deceptively simple domain. The complexity is in the **hashing and redirection**, not the data model.

> *"These are my first-draft entities. I'll flesh out the schema as I build the design."*

---

## 3. API / System Interface (~5 minutes)

**Protocol choice: REST** — this is a classic CRUD-over-HTTP use case. No need for GraphQL (single resource type) or gRPC (client-facing, not service-to-service).

### Endpoint 1: Create Short URL (maps to FR1)

```
POST /v1/urls
Headers:
  Authorization: Bearer <token>       ← user derived from auth, never from body
Body:
{
  "long_url": "https://www.example.com/very/long/path/to/resource?q=search"
}

Response: 201 Created
{
  "short_url": "https://tinyurl.com/zn9edcu",
  "long_url": "https://www.example.com/very/long/path/to/resource?q=search",
  "created_at": "2025-04-07T10:30:00Z"
}
```

### Endpoint 2: Redirect Short URL (maps to FR2)

```
GET /v1/{shortCode}

Response: 301 or 302 Redirect
Headers:
  Location: https://www.example.com/very/long/path/to/resource?q=search
```

**Key design decision — 301 vs 302:**

| | 301 (Permanent) | 302 (Temporary) |
|---|---|---|
| Browser caches? | Yes — bypasses your server on repeat visits | No — every click hits your server |
| Server load | Lower | Higher |
| Analytics | Lose repeat-click data | Track every click |
| Choose when | Performance is priority | Analytics/tracking is priority |

> **Memory Aid**: "**301 = Permanent = Performance**, **302 = Temporary = Tracking**"

**Decision**: Use **302** — analytics is almost always needed for URL shorteners (click counts, geo data, referrers). Mention this trade-off explicitly to your interviewer.

---

## 4. High-Level Design (~10-15 minutes)

Build up the design **one endpoint at a time**, starting simple. Don't add caches, queues, or sharding yet — that's for Deep Dives.

### Endpoint 1: Create Short URL — `POST /v1/urls`

```
Client                    Web Server              Database
  │                           │                       │
  │── POST /v1/urls ─────────→│                       │
  │   {long_url: "..."}       │                       │
  │                           │── Check: does this    │
  │                           │   longURL exist? ────→│
  │                           │                       │
  │                           │←─ No (new URL) ──────│
  │                           │                       │
  │                           │── Generate unique ID   │
  │                           │   (ID Generator)       │
  │                           │                       │
  │                           │── Convert ID → base-62 │
  │                           │   (e.g., 2009215674938 │
  │                           │    → "zn9edcu")        │
  │                           │                       │
  │                           │── INSERT (id, short,  │
  │                           │   long) ─────────────→│
  │                           │                       │
  │←─ 201 {short_url} ──────│                       │
```

### Endpoint 2: Redirect — `GET /v1/{shortCode}`

```
Client                    Web Server              Database
  │                           │                       │
  │── GET /zn9edcu ──────────→│                       │
  │                           │── SELECT longURL      │
  │                           │   WHERE short=        │
  │                           │   "zn9edcu" ─────────→│
  │                           │                       │
  │                           │←─ longURL ───────────│
  │                           │                       │
  │←─ 302 Redirect ──────────│                       │
  │   Location: longURL       │                       │
```

### Data Model (flesh out now that we see what state changes per request)

**Table: `urls`**

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGINT PK | From distributed ID generator |
| `short_code` | VARCHAR(7) | Indexed — this is the lookup key for redirects |
| `long_url` | TEXT | The original URL |
| `created_at` | TIMESTAMP | For analytics / TTL |

> No need to list `user_id`, `updated_at`, etc. unless the interviewer asks. Keep it focused.

### High-Level Architecture Diagram

```
                         ┌──────────┐
                         │  Client  │
                         └────┬─────┘
                              │
                         ┌────▼─────┐
                         │   Load   │
                         │ Balancer │
                         └────┬─────┘
                              │
                    ┌─────────┼─────────┐
                    │         │         │
               ┌────▼──┐ ┌───▼───┐ ┌───▼────┐
               │Web Svr│ │Web Svr│ │Web Svr │
               │   1   │ │   2   │ │   N    │
               └───┬───┘ └───┬───┘ └───┬────┘
                   │         │         │
               ┌───▼─────────▼─────────▼───┐
               │     Database (MySQL)       │
               │  ┌──────────────────────┐  │
               │  │ id | short | long    │  │
               │  └──────────────────────┘  │
               └───────────────────────────┘

               ┌───────────────────────────┐
               │  Distributed ID Generator │
               │       (Snowflake)         │
               └───────────────────────────┘
```

> **This is deliberately simple.** It satisfies both functional requirements. Now we harden it in Deep Dives.

---

## 5. Deep Dives (~10 minutes)

This is where you address the non-functional requirements, edge cases, and bottlenecks. Lead with the **most interesting / impactful** topic first.

---

### Deep Dive 1: Hash Function — The Heart of the System (addresses NFR4 + core design)

**The core question: How do we generate a unique 7-character short code?**

Two approaches exist. You should know both and be able to articulate trade-offs.

#### Approach A: Hash + Collision Resolution

```
longURL ──→ Hash(longURL)     ──→ Take first 7 chars ──→ Exists in DB?
            (CRC32/MD5/SHA-1)                                │
                                                     NO ─────┤──→ Use it
                                                             │
                                                     YES ────┤──→ Append predefined
                                                                  string, re-hash
                                                                  (repeat until unique)
```

**How it works:**
1. Hash the longURL using CRC32 (8 chars), MD5 (32 chars), or SHA-1 (40 chars)
2. All outputs are > 7 chars → **truncate to first 7**
3. Check if this 7-char code already exists in the database
4. If collision → append a predefined string to the longURL, hash again
5. Repeat until no collision

**Problem:** Checking the DB on every request is expensive.
**Optimization:** Use a **Bloom Filter** — a probabilistic data structure that tells you "definitely NOT in the set" (no false negatives) or "probably in the set" (possible false positives). This avoids most DB lookups.

```
Hash → First 7 chars → Bloom Filter check
                            │
                 "Definitely not exists" → Safe to use (skip DB)
                            │
                 "Probably exists" → Query DB to confirm
```

#### Approach B: Base-62 Conversion

```
longURL ──→ Unique ID Generator ──→ 2009215674938 ──→ Base-62 ──→ "zn9edcu"
               (Snowflake)                              │
                                              Guaranteed unique — no collision check
```

**How it works:**
1. Generate a globally unique numeric ID using a distributed ID generator (Snowflake: 64-bit = timestamp + datacenter + machine + sequence)
2. Convert the numeric ID to a base-62 string using the character map: `0-9` → 0-9, `a-z` → 10-35, `A-Z` → 36-61
3. The result IS the short code. No collision possible since each ID is unique.

**Worked example:**

```
ID = 11157 (base 10)

11157 ÷ 62 = 179 remainder 59 → 59 = 'X'
  179 ÷ 62 =   2 remainder 55 → 55 = 'T'
    2 ÷ 62 =   0 remainder  2 →  2 = '2'

Read bottom-up: "2TX"
Short URL: https://tinyurl.com/2TX
```

#### Head-to-Head Comparison

| Dimension | Hash + Collision | Base-62 Conversion |
|-----------|-----------------|---------------------|
| **Collisions** | Must detect + resolve | Impossible |
| **Short code length** | Fixed (always 7) | Variable (grows with ID) |
| **Needs ID generator?** | No | Yes (Snowflake) |
| **Predictable / enumerable?** | No (hash is random) | Yes (sequential IDs) — security risk |
| **Same longURL → same short?** | Yes (deterministic hash) | No (new ID each time, unless you add a DB check) |
| **DB dependency on write** | Must check for collision | No check needed |

**Which to choose?**

> Use **Base-62 Conversion** for its simplicity at scale (zero collisions). Mitigate the predictability concern by using Snowflake IDs (which incorporate timestamps and aren't purely sequential) or by adding a random salt to the ID before conversion.

---

### Deep Dive 2: Read Path Optimization — Cache Layer (addresses NFR2: low latency redirects)

**The problem:** Reads are 10x writes (~12K reads/sec). Every redirect currently queries the database. At scale, this crushes the DB and adds latency.

**Solution:** Add a **read-through cache** (Redis) in front of the database.

```
Client → LB → Web Server → Check Redis Cache
                                  │
                        HIT ──────┤──→ Return longURL (< 1ms)
                                  │
                        MISS ─────┤──→ Query DB
                                  │     │
                                  │     ▼
                                  │   Store in Redis
                                  │     │
                                  │     ▼
                                  └──→ Return longURL
```

**Updated Architecture:**

```
                         ┌──────────┐
                         │  Client  │
                         └────┬─────┘
                              │
                         ┌────▼─────┐
                         │   Load   │
                         │ Balancer │
                         └────┬─────┘
                              │
                    ┌─────────┼─────────┐
                    │         │         │
               ┌────▼──┐ ┌───▼───┐ ┌───▼────┐
               │Web Svr│ │Web Svr│ │Web Svr │  ← Stateless, horizontally scalable
               └───┬───┘ └───┬───┘ └───┬────┘
                   │         │         │
               ┌───▼─────────▼─────────▼───┐
               │       Redis Cache          │  ← Read-through cache
               │  <shortCode, longURL>      │    (handles ~99% of reads)
               └───────────┬───────────────┘
                           │ (cache miss only)
               ┌───────────▼───────────────┐
               │     Database (MySQL)       │  ← Persistent storage
               │  id | short_code | long_url│
               └───────────────────────────┘
               ┌───────────────────────────┐
               │  Distributed ID Generator │
               │    (Snowflake / 64-bit)   │
               └───────────────────────────┘
```

**Why this works:**
- URL mappings are **immutable** (never updated or deleted per our requirements) — perfect for caching
- Popular URLs (Pareto: 20% of URLs get 80% of clicks) stay hot in cache
- Cache misses are rare after warm-up
- Redis latency: < 1ms vs DB latency: 5-10ms

**Cache eviction:** LRU (Least Recently Used) — naturally keeps popular URLs in cache and evicts rarely-accessed ones.

---

### Deep Dive 3: Scaling the Database (addresses NFR3: 100M+ URLs/day, 365B total)

**The problem:** 365 billion records over 10 years. A single MySQL instance cannot hold this.

**Strategy 1: Read Replicas**

```
         ┌──────────┐
         │  Master   │ ← All WRITES (create short URL)
         └────┬─────┘
              │ replication
     ┌────────┼────────┐
     ▼        ▼        ▼
 ┌───────┐ ┌───────┐ ┌───────┐
 │Replica│ │Replica│ │Replica│ ← All READS (cache misses on redirect)
 └───────┘ └───────┘ └───────┘
```

Reads (redirects) vastly outnumber writes → multiple read replicas absorb the load.

**Strategy 2: Sharding**

When even the master can't handle the write volume or a single shard can't hold all data:

```
short_code hash → Shard assignment

  hash("zn9edcu") % 4 = ?

  0 → Shard 0    1 → Shard 1    2 → Shard 2    3 → Shard 3
```

- **Shard key:** Hash of `short_code` (ensures even distribution across shards)
- Why not shard by `id`? Because redirect lookups are by `short_code`, not `id`. Sharding by `short_code` means redirects hit exactly one shard (no scatter-gather).

**No resharding headaches:** Use **consistent hashing** so adding/removing shards only redistributes a fraction of keys.

---

### Deep Dive 4: Availability & Multi-Data Center (addresses NFR1: high availability)

**Failure scenarios and mitigations:**

| What fails | Impact | Mitigation |
|------------|--------|------------|
| Web server | Some requests fail | Stateless servers behind LB — LB routes to healthy instances. Auto-scaling replaces failed servers. |
| Redis cache | Redirect latency spikes (all reads hit DB) | Redis cluster with replication. Multiple cache nodes across availability zones. Cache is not the source of truth — DB is the fallback. |
| Database master | Can't create new short URLs | Promote a read replica to master. Snowflake IDs are independent of DB, so ID generation is unaffected. |
| ID generator | Can't create new short URLs | Run multiple Snowflake instances (different datacenter + machine IDs). Pre-generate ID batches as buffer on each web server. |
| Entire data center | Everything in that DC is down | Multi-DC deployment. GeoDNS routes users to nearest healthy DC. Async replication keeps DCs in sync. URL mappings are immutable → replication conflicts are impossible. |

---

### Deep Dive 5: Rate Limiting & Abuse Prevention (addresses security edge case)

A malicious user could flood `POST /v1/urls` to exhaust the ID space or overwhelm the system.

**Defenses (layered):**
1. **Rate limiter** at the API gateway: max N requests per minute per IP / API key
2. **Authentication**: require API keys for URL creation; anonymous users get stricter limits
3. **Monitoring + alerting**: detect write QPS spikes → trigger automatic throttling
4. **IP blocklisting**: known bad actors blocked at the load balancer

---

## Complete URL Shortening Flow — End to End

```
┌─────────────────────────────────────────────────────────────────┐
│                     CREATE SHORT URL                            │
│                                                                 │
│  Client ── POST /v1/urls {long_url} ──→ Load Balancer           │
│                                             │                   │
│                                         Web Server              │
│                                             │                   │
│                              ┌──── Is longURL already in DB?    │
│                              │              │                   │
│                           YES│           NO │                   │
│                              ▼              ▼                   │
│                      Return existing   ID Generator (Snowflake) │
│                      shortURL              │                   │
│                                      Base-62 Conversion         │
│                                   (ID → 7-char short code)     │
│                                             │                   │
│                                      INSERT into DB             │
│                                             │                   │
│                                   ←── Return shortURL           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     REDIRECT SHORT URL                          │
│                                                                 │
│  User clicks tinyurl.com/zn9edcu ──→ Load Balancer              │
│                                           │                     │
│                                       Web Server                │
│                                           │                     │
│                                   Check Redis Cache             │
│                                      /         \                │
│                                   HIT          MISS             │
│                                    │             │              │
│                                    │        Query DB            │
│                                    │             │              │
│                                    │        Store in Cache      │
│                                    │             │              │
│                                    └──────┬──────┘              │
│                                           ▼                     │
│                                   302 Redirect                  │
│                               Location: longURL                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Final Architecture — After All Deep Dives

```
                              ┌──────────┐
                              │  Client  │
                              └────┬─────┘
                                   │
                              ┌────▼─────┐
                              │ GeoDNS   │  ← Routes to nearest DC
                              └────┬─────┘
                                   │
                 ┌─────────────────┼─────────────────┐
                 │            Data Center 1           │  Data Center 2
                 │                                    │  (mirror setup)
            ┌────▼─────┐                              │
            │   Load   │                              │
            │ Balancer │                              │
            └────┬─────┘                              │
                 │                                    │
            ┌────▼────────┐                           │
            │ Rate Limiter│ ← API Gateway             │
            └────┬────────┘                           │
                 │                                    │
       ┌─────────┼─────────┐                          │
       │         │         │                          │
  ┌────▼──┐ ┌───▼───┐ ┌───▼────┐                     │
  │Web Svr│ │Web Svr│ │Web Svr │  Stateless           │
  └───┬───┘ └───┬───┘ └───┬────┘                     │
      │         │         │                           │
  ┌───▼─────────▼─────────▼───┐                       │
  │      Redis Cache Cluster   │  < 1ms reads          │
  └───────────┬───────────────┘                       │
              │                                       │
  ┌───────────▼───────────────┐                       │
  │   MySQL (Sharded)         │  Consistent hashing    │
  │  Master + Read Replicas   │  Async cross-DC repl.  │
  └───────────────────────────┘                       │
                                                      │
  ┌───────────────────────────┐                       │
  │   Snowflake ID Generator  │  DC-aware (5-bit DC ID)│
  │   (multiple instances)    │                       │
  └───────────────────────────┘                       │
```

---

## Quick 2-Page Chapter Summary

### Page 1 — Requirements, Entities, API, and High-Level Design

**Requirements (keep it tight):**
- **FR1**: Create short URL from long URL
- **FR2**: Click short URL → redirect to long URL
- **NFR1**: High availability (AP system)
- **NFR2**: Low latency redirects (< 100ms)
- **NFR3**: Scale to 100M URLs/day, 10:1 read/write
- **Capacity**: Hash length = 7 chars (62^7 ≈ 3.5T > 365B URLs)

**Core Entities:** URL (short_code, long_url), User (optional)

**API (REST):**
- `POST /v1/urls` → creates short URL (201 Created)
- `GET /v1/{shortCode}` → 302 redirect to long URL
- Use 302 for analytics, 301 for performance — mention the trade-off

**High-Level Design (simple first):**
Client → Load Balancer → Stateless Web Servers → Database. ID Generator (Snowflake) creates unique IDs. Base-62 converts ID to 7-char short code. Store `(id, short_code, long_url)` in MySQL.

**Hash approach chosen: Base-62 Conversion** — zero collisions, needs an ID generator but avoids expensive collision-checking DB queries. Alternative (Hash + Collision Resolution) uses CRC32/MD5 truncated to 7 chars + Bloom Filter to reduce lookups.

---

### Page 2 — Deep Dives and Final Architecture

**Deep Dive 1 — Hash Function:**
Base-62 with Snowflake IDs. No collisions. Trade-off: sequential IDs are predictable (mitigate with timestamp-based Snowflake structure). Hash+Collision is the alternative (fixed length, but expensive collision resolution).

**Deep Dive 2 — Cache Layer (read optimization):**
Redis read-through cache between web servers and DB. Handles ~99% of reads at < 1ms. LRU eviction. URL mappings are immutable → ideal for caching.

**Deep Dive 3 — Database Scaling:**
Read replicas absorb redirect traffic (10:1 read/write). Shard by hash of `short_code` (matches the lookup pattern). Consistent hashing for easy re-sharding.

**Deep Dive 4 — Availability:**
Stateless web tier (auto-scale). Redis cluster with replication. DB master failover via replica promotion. Multi-DC with GeoDNS + async replication. Immutable URLs = no replication conflicts.

**Deep Dive 5 — Abuse Prevention:**
Rate limiter at API gateway. Auth + API keys. Monitoring for write QPS spikes. IP blocklisting.

**Top 10 Facts to Remember:**

1. Hash length = 7 (62^7 ≈ 3.5T > 365B)
2. Base-62 conversion wins over hash+collision for production
3. Snowflake generates unique IDs (timestamp + DC + machine + seq)
4. 302 redirect for analytics, 301 for performance
5. Redis read-through cache for the hot read path
6. Shard DB by hash of `short_code`, not by `id`
7. URL mappings are immutable — simplifies caching and replication
8. Bloom Filter optimizes the hash+collision approach (skip DB lookups)
9. Rate limiting prevents ID-space exhaustion attacks
10. Multi-DC + GeoDNS for global availability

**One-liner to open your interview:**
> "A URL shortener at scale needs three things: a collision-free ID-to-hash conversion using base-62 over Snowflake IDs, a cache-first read path for low-latency redirects, and horizontal scaling via stateless servers with a sharded database."

---

*Ready for the next chapter when you are!*
