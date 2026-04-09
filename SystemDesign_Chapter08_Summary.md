# Chapter 8: Design a URL Shortener

---

## Chapter Summary

This chapter walks through designing a **URL shortening service** (like TinyURL or bit.ly) end-to-end using the 4-step system design interview framework. The system takes a long URL and generates a compact short URL; when someone visits the short URL, they are redirected to the original. The core design challenges are: choosing a **hash function** to generate short, unique identifiers, handling **collisions**, deciding between **301 vs 302 redirects**, and building for **scale** (365 billion URLs over 10 years). Two hashing approaches are compared in depth: **hash + collision resolution** and **base-62 conversion**. The final design uses base-62 conversion backed by a distributed unique ID generator, a relational database for persistence, and a cache layer for fast reads.

---

## Step 1 — Understand the Problem & Establish Design Scope

### Clarification Questions Asked

| Question | Answer |
|----------|--------|
| How does the URL shortener work? | Takes a long URL, returns a short alias. Clicking alias redirects to the original URL. |
| What is the traffic volume? | **100 million** URLs generated per day |
| How long should the shortened URL be? | **As short as possible** |
| What characters are allowed? | Numbers (0-9) + lowercase (a-z) + uppercase (A-Z) = **62 characters** |
| Can shortened URLs be deleted or updated? | No (simplified assumption) |

### Functional Requirements

1. **URL Shortening**: Given a long URL → return a much shorter URL
2. **URL Redirecting**: Given a short URL → redirect to the original long URL
3. **High availability**, scalability, and fault tolerance

### Back-of-the-Envelope Estimation

| Metric | Calculation | Result |
|--------|-------------|--------|
| **Write QPS** | 100M / 24 / 3600 | **~1,160 writes/sec** |
| **Read QPS** (10:1 read/write ratio) | 1,160 × 10 | **~11,600 reads/sec** |
| **Total URLs over 10 years** | 100M × 365 × 10 | **365 billion records** |
| **Storage over 10 years** | 365 billion × 100 bytes | **~365 TB** |

> **Memory Aid**: "**100M daily, 1K writes/sec, 10K reads/sec, 365B total, 365TB storage**" — numbers scale by roughly 10x at each step.

---

## Step 2 — High-Level Design

### API Endpoints (REST-style)

#### 1. URL Shortening — `POST`

```
POST api/v1/data/shorten
  Request body:  { longUrl: "https://www.example.com/very/long/path..." }
  Response:      shortURL  (e.g., "https://tinyurl.com/y7keocwj")
```

#### 2. URL Redirecting — `GET`

```
GET api/v1/{shortUrl}
  Response:      HTTP 301/302 redirect → longURL
```

---

### URL Redirecting — 301 vs 302

This is a **critical design decision** that interviewers love to ask about.

```
 Browser ──GET /zn9edcu──→ URL Shortener Service
                                    │
                          Looks up shortURL
                          in DB / Cache
                                    │
         ←── 301 or 302 Redirect ──┘
                (Location: longURL)
                                    │
 Browser ──GET longURL──→ Original Server
```

| | 301 Redirect (Permanent) | 302 Redirect (Temporary) |
|---|---|---|
| **Meaning** | URL is **permanently** moved | URL is **temporarily** moved |
| **Browser behavior** | **Caches** the redirect — subsequent requests go directly to long URL, **bypassing** the shortener service | Does **NOT cache** — every request goes through the shortener service first |
| **Server load** | **Lower** — only first request hits your servers | **Higher** — every click hits your servers |
| **Analytics** | **Harder** — can't track repeat clicks | **Easier** — every click is logged; track click rate, source, geo, etc. |
| **Best when** | Reducing server load is the priority | **Analytics / tracking** is important |

> **Memory Aid**: Think **"301 = Permanent = Performance"** (reduces load), **"302 = Temporary = Tracking"** (enables analytics).

### URL Shortening — Conceptual Model

```
www.tinyurl.com/{hashValue}
                    ▲
                    │
        Hash Function f(longURL) → hashValue (7 chars)
```

**Requirements for the hash function:**
- Each longURL must map to exactly **one** hashValue
- Each hashValue must map back to exactly **one** longURL

---

## Step 3 — Design Deep Dive

### 3.1 Data Model

In-memory hash tables are fine for prototyping but **not feasible** for production (memory is limited and expensive). Use a **relational database** instead.

**Database Table: `url_mapping`**

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT (PK) | Auto-generated unique ID |
| `shortURL` | VARCHAR(7) | The 7-character short URL hash |
| `longURL` | TEXT | The original long URL |

```
┌────────────┬───────────┬──────────────────────────────────────────┐
│     id     │ shortURL  │                 longURL                  │
├────────────┼───────────┼──────────────────────────────────────────┤
│ 2009215674938 │ zn9edcu  │ https://en.wikipedia.org/wiki/Systems... │
└────────────┴───────────┴──────────────────────────────────────────┘
```

---

### 3.2 Hash Function — The Core of the System

#### Hash Value Length Calculation

Characters allowed: `[0-9, a-z, A-Z]` = **62 possible characters**

We need the smallest `n` such that `62^n ≥ 365 billion` (total URLs to support):

| n | 62^n | Enough? |
|---|------|---------|
| 1 | 62 | No |
| 2 | 3,844 | No |
| 3 | 238,328 | No |
| 4 | 14.7 million | No |
| 5 | 916 million | No |
| 6 | 56.8 billion | No |
| **7** | **~3.5 trillion** | **Yes** (3.5T > 365B) |

**Result: Hash value length = 7 characters**

> **Memory Aid**: "**62^7 ≈ 3.5 Trillion** — more than enough for 365 Billion URLs"

---

#### Approach 1: Hash + Collision Resolution

**How it works:**
1. Apply a well-known hash function (CRC32, MD5, or SHA-1) to the long URL
2. Take the **first 7 characters** of the hash output
3. If collision exists → **append a predefined string** to the long URL and re-hash
4. Repeat until no collision

```
longURL ──→ Hash(longURL) ──→ First 7 chars ──→ Collision?
                                                    │
                                          NO ───────┤──→ Use this shortURL
                                                    │
                                          YES ──────┤
                                                    ▼
                                        Append predefined string
                                        to longURL, re-hash
                                                    │
                                          (repeat until no collision)
```

**Hash function output comparison:**

| Hash Function | Hash Value (for a sample URL) | Length |
|---|---|---|
| CRC32 | 5cb54054 | 8 chars |
| MD5 | 5a62509a84df9ee03fe1230b9... | 32 chars |
| SHA-1 | 0b30ae4... | 40 chars |

All outputs are **longer than 7 characters**, which is why we truncate.

**Problem**: Querying the database on every request to check for collisions is **expensive**.

**Optimization**: Use a **Bloom Filter** — a space-efficient probabilistic data structure that quickly tests whether an element is in a set. It can have false positives (says "exists" when it doesn't) but **never** false negatives (never says "doesn't exist" when it does). This dramatically reduces DB lookups.

```
longURL ──→ Hash ──→ First 7 chars ──→ Check Bloom Filter
                                            │
                                    "Probably exists" ──→ Query DB to confirm
                                            │
                                    "Definitely doesn't exist" ──→ Safe to use!
```

**Pros:**
- Can generate a fixed-length short URL
- Straightforward to implement

**Cons:**
- Collision resolution is expensive
- Multiple DB queries needed in worst case

---

#### Approach 2: Base-62 Conversion

**How it works:**
1. Generate a **unique numeric ID** (using a distributed ID generator — Chapter 7 Snowflake approach)
2. Convert that numeric ID to a **base-62 string**
3. Base-62 uses: `0-9` (digits) + `a-z` (lowercase) + `A-Z` (uppercase) = 62 characters

**Base-62 character mapping:**

```
 0 →  '0'      10 →  'a'      36 →  'A'
 1 →  '1'      11 →  'b'      37 →  'B'
 ...           ...             ...
 9 →  '9'      35 →  'z'      61 →  'Z'
```

**Conversion Example: ID = 11157 (base 10) → base 62**

```
11157 ÷ 62 = 179 remainder 59  →  59 → 'X'
  179 ÷ 62 =   2 remainder 55  →  55 → 'T'
    2 ÷ 62 =   0 remainder  2  →   2 → '2'

Read remainders bottom-up: "2TX"

So:  11157₁₀  =  2TX₆₂
Short URL:  https://tinyurl.com/2TX
```

**Verification**: 2 × 62² + 55 × 62¹ + 59 × 62⁰ = 7688 + 3410 + 59 = 11157 ✓

**Pros:**
- **Zero collisions guaranteed** (each unique ID → unique base-62 string)
- No need to check DB for duplicates

**Cons:**
- Depends on a **distributed unique ID generator**
- Short URL length is **not fixed** — grows as ID increases
- Security concern: next shortURL is **predictable** (sequential IDs → sequential URLs)

---

#### Head-to-Head Comparison

| Feature | Hash + Collision Resolution | Base-62 Conversion |
|---------|----------------------------|---------------------|
| **Short URL length** | Fixed (always 7) | Variable (grows with ID) |
| **Collision handling** | Must resolve collisions | No collision possible |
| **Need unique ID generator?** | No | Yes |
| **Predictability** | Not predictable (hash is random) | Predictable if IDs are sequential |
| **DB dependency** | Must check DB/Bloom filter for collisions | No collision check needed |
| **Same longURL → same shortURL?** | Yes (same input → same hash) | No (each request gets new ID) |

> **Memory Aid**: "**Hash = Fixed length but Collisions**, **Base-62 = No collisions but Needs ID generator**"

---

### 3.3 URL Shortening — Complete Flow (Base-62 Design)

```
    ┌─────────────────────────────────────────────────────────────┐
    │                   URL SHORTENING FLOW                       │
    │                                                             │
    │   Client                                                    │
    │     │                                                       │
    │     │  POST /api/v1/data/shorten                            │
    │     │  { longUrl: "https://en.wikipedia.org/wiki/..." }     │
    │     ▼                                                       │
    │   Web Server                                                │
    │     │                                                       │
    │     ├──→ Is longURL already in DB?                          │
    │     │         │                                             │
    │     │    YES ─┤──→ Return existing shortURL                 │
    │     │         │                                             │
    │     │    NO ──┤                                             │
    │     │         ▼                                             │
    │     │    Generate new unique ID                             │
    │     │    (Distributed ID Generator)                         │
    │     │         │                                             │
    │     │         ▼                                             │
    │     │    Convert ID → base-62 string                        │
    │     │    (e.g., 2009215674938 → "zn9edcu")                  │
    │     │         │                                             │
    │     │         ▼                                             │
    │     │    Save to DB: (id, shortURL, longURL)                │
    │     │         │                                             │
    │     │         ▼                                             │
    │     └──→ Return shortURL to client                          │
    │          "https://tinyurl.com/zn9edcu"                      │
    └─────────────────────────────────────────────────────────────┘
```

**Concrete example walkthrough:**

| Step | Action | Value |
|------|--------|-------|
| 1 | Input longURL | `https://en.wikipedia.org/wiki/Systems_design` |
| 2 | ID generator returns | `2009215674938` |
| 3 | Base-62 conversion | `2009215674938` → `"zn9edcu"` |
| 4 | Save to DB | `id=2009215674938, shortURL="zn9edcu", longURL="https://en.wiki..."` |
| 5 | Return to client | `https://tinyurl.com/zn9edcu` |

---

### 3.4 URL Redirecting — Complete Flow

```
    ┌─────────────────────────────────────────────────────────────┐
    │                  URL REDIRECTING FLOW                        │
    │                                                             │
    │   User clicks: https://tinyurl.com/zn9edcu                  │
    │        │                                                    │
    │        ▼                                                    │
    │   Load Balancer                                             │
    │        │                                                    │
    │        ▼                                                    │
    │   Web Server                                                │
    │        │                                                    │
    │        ├──→ Check Cache (Redis/Memcached)                   │
    │        │        │                                           │
    │        │   HIT ─┤──→ Return longURL ──→ 301/302 Redirect    │
    │        │        │                                           │
    │        │   MISS─┤                                           │
    │        │        ▼                                           │
    │        │   Query Database                                   │
    │        │        │                                           │
    │        │   FOUND ──→ Update cache + Return longURL          │
    │        │        │     → 301/302 Redirect                    │
    │        │        │                                           │
    │        │   NOT FOUND ──→ Return error                       │
    │        │          (invalid shortURL)                        │
    └─────────────────────────────────────────────────────────────┘
```

**Why cache?** Reads are **10x** more frequent than writes (11,600 reads/sec vs 1,160 writes/sec). Storing `<shortURL, longURL>` mappings in a cache dramatically reduces DB load and latency.

---

### 3.5 Complete System Architecture

```
                        ┌─────────────┐
                        │    Client    │
                        │ (Browser /  │
                        │  Mobile)    │
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │    Load     │
                        │  Balancer   │
                        └──────┬──────┘
                               │
                 ┌─────────────┼─────────────┐
                 │             │             │
          ┌──────▼──────┐  ┌──▼────┐  ┌─────▼─────┐
          │ Web Server  │  │ Web   │  │ Web       │
          │     1       │  │ Svr 2 │  │ Server N  │
          └──────┬──────┘  └──┬────┘  └─────┬─────┘
                 │            │             │
          ┌──────▼────────────▼─────────────▼──────┐
          │              Cache (Redis)              │
          │     <shortURL, longURL> mappings        │
          └──────────────────┬─────────────────────┘
                             │ (cache miss)
          ┌──────────────────▼─────────────────────┐
          │           Database (MySQL/Postgres)     │
          │   ┌────────┬──────────┬─────────────┐   │
          │   │   id   │shortURL  │  longURL    │   │
          │   ├────────┼──────────┼─────────────┤   │
          │   │  ...   │ zn9edcu  │ https://... │   │
          │   └────────┴──────────┴─────────────┘   │
          └────────────────────────────────────────┘

          ┌────────────────────────────────────────┐
          │     Distributed Unique ID Generator     │
          │  (Snowflake / Chapter 7 approach)       │
          └────────────────────────────────────────┘
```

---

## Step 4 — Wrap Up & Additional Talking Points

These are **bonus topics** to mention if time permits in an interview:

| Topic | Detail |
|-------|--------|
| **Rate Limiter** | Prevent malicious users from flooding with URL creation requests. Filter by IP address or API key. (Refer to Chapter 4) |
| **Web Server Scaling** | Web tier is stateless → easy to scale horizontally by adding/removing servers behind load balancer |
| **Database Scaling** | Use **replication** (master-slave for read/write split) and **sharding** (shard by hash of shortURL or by ID range) |
| **Analytics** | Track: how many clicks per link, when they click, geographic source, referrer. Use 302 redirects to enable tracking. |
| **Availability & Reliability** | Multi-data center deployment, database replication, failover mechanisms |

---

## Master Mnemonic: The URL Shortener Design

> **"Every Short URL Relies on Hashing, Databases, and Caching Redirects"**

| Letter | Concept |
|--------|---------|
| **E**very | **E**stimate — back-of-envelope (100M/day, 365B total, 365TB) |
| **S**hort | **S**hortening API — POST endpoint |
| **U**RL | **U**RL redirecting — GET endpoint, 301 vs 302 decision |
| **R**elies on | **R**edirect flow — LB → Server → Cache → DB |
| **H**ashing | **H**ash function — hash+collision vs base-62 conversion |
| **D**atabases | **D**ata model — id, shortURL, longURL table |
| **C**aching | **C**ache layer — Redis for fast reads |
| **R**edirects | **R**ate limiting, scaling, analytics (wrap-up topics) |

---

## Quick-Reference Decision Cheat Sheet

```
┌──────────────────────────────────────────────────────────┐
│          URL SHORTENER — KEY DECISIONS                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Hash length?          → 7 characters (62^7 ≈ 3.5T)     │
│                                                          │
│  Hash approach?        → Base-62 conversion              │
│                          (no collisions, needs ID gen)   │
│                                                          │
│  ID generator?         → Snowflake (distributed, 64-bit) │
│                                                          │
│  301 or 302 redirect?  → 302 if analytics matters        │
│                          301 if reducing server load     │
│                                                          │
│  Storage?              → Relational DB (MySQL/Postgres)  │
│                                                          │
│  Caching?              → Redis for <short,long> mapping  │
│                                                          │
│  Scaling?              → Stateless web → horizontal      │
│                          DB → replication + sharding     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## Diagrams / Visual Representations

### The Two Hashing Approaches — Visual Comparison

```
  APPROACH 1: Hash + Collision Resolution

  longURL ──→ [CRC32/MD5/SHA-1] ──→ "5cb54054..." ──→ Take first 7: "5cb5405"
                                                            │
                                                   Check DB: exists?
                                                     /          \
                                                   NO           YES (collision!)
                                                   │              │
                                              Use it!      Append string to longURL
                                                              & re-hash
                                                              (repeat)

  ─────────────────────────────────────────────────────

  APPROACH 2: Base-62 Conversion

  longURL ──→ ID Generator ──→ 2009215674938 ──→ Base-62 ──→ "zn9edcu"
                (Snowflake)                                      │
                                                          Guaranteed unique!
                                                          (no collision check needed)
```

### The Read Path — Why Cache Matters

```
  Without Cache:                    With Cache:
  ─────────────                     ─────────────
  User → LB → Server → DB          User → LB → Server → Cache (HIT) ← 99% of reads
       (every read hits DB)                          │
       Latency: ~10ms                          Cache MISS (rare)
       DB load: very high                            │
                                                     ▼
                                               Query DB → Update Cache
                                               Latency: ~1ms for cache hits
                                               DB load: dramatically reduced
```

---

## Interview Questions

### Basic Questions

1. **What are the two main operations of a URL shortener?**
   - **URL shortening** (POST: long URL → short URL) and **URL redirecting** (GET: short URL → redirect to long URL). The shortening uses a hash function or ID-based conversion; redirecting uses database/cache lookup followed by an HTTP 301 or 302 redirect.

2. **What is the difference between a 301 and 302 redirect? When would you use each?**
   - **301 (Permanent)**: browser caches the redirect and bypasses the shortener on future visits. Lower server load, but you lose click analytics. **302 (Temporary)**: browser sends every request through the shortener. Higher server load, but enables tracking click rates, geography, referrers. Use 302 when analytics matter, 301 when minimizing server load matters.

3. **Why is the hash value length chosen as 7?**
   - The character set is `[0-9, a-z, A-Z]` = 62 characters. We need to support 365 billion URLs (100M/day × 365 days × 10 years). The smallest `n` where `62^n ≥ 365 billion` is n=7, since `62^7 ≈ 3.5 trillion > 365 billion`.

4. **Why not store URL mappings in an in-memory hash table?**
   - Memory is limited and expensive. For 365 billion records at ~100 bytes each, you'd need ~365 TB of RAM — completely infeasible. A relational database with an in-memory cache layer (Redis) gives the right balance of cost, durability, and speed.

5. **What database schema would you use?**
   - A simple table with three columns: `id` (BIGINT primary key, from the distributed ID generator), `shortURL` (VARCHAR(7), indexed), and `longURL` (TEXT). The shortURL column is indexed for O(1) lookups during redirects.

6. **What is base-62 encoding and why is it used?**
   - Base-62 encodes a numeric ID using 62 characters (0-9, a-z, A-Z). It converts a large integer into a compact alphanumeric string. It's used because URL shorteners allow exactly these 62 characters, and converting a unique ID to base-62 guarantees a unique short URL with zero collision risk.

---

### Intermediate Questions

7. **Compare Hash + Collision Resolution vs Base-62 Conversion. Which would you choose and why?**
   - **Hash + Collision**: Fixed-length output, no ID generator needed, but requires collision detection (expensive DB/Bloom filter checks). **Base-62**: No collisions guaranteed, but needs a distributed ID generator and produces variable-length URLs. I'd choose **Base-62** for production because collision-free generation is simpler at scale — the trade-off of needing an ID generator (Snowflake) is manageable, and variable length is acceptable since URLs are all short anyway (≤7 chars for 3.5T URLs).

8. **What is a Bloom Filter and how does it help in the hash + collision resolution approach?**
   - A Bloom Filter is a space-efficient probabilistic data structure that tests set membership. It can say "definitely not in the set" (no false negatives) or "probably in the set" (possible false positives). In the collision resolution approach, before querying the database to check if a shortURL exists, we check the Bloom Filter first. If it says "not in set," we skip the expensive DB query entirely. This dramatically reduces DB lookups for new URLs.

9. **How does the distributed unique ID generator work with base-62 conversion?**
   - We use a **Snowflake-style** ID generator (covered in Chapter 7): a 64-bit ID composed of timestamp (41 bits) + datacenter ID (5 bits) + machine ID (5 bits) + sequence number (12 bits). Each generated ID is globally unique without coordination. We then convert this numeric ID to a base-62 string to create the shortURL. Since each ID is unique, each shortURL is guaranteed to be unique.

10. **Why is caching important in the URL redirecting flow? What caching strategy would you use?**
    - Reads outnumber writes 10:1 (11,600 reads/sec vs 1,160 writes/sec). Most popular URLs will be accessed repeatedly. Using a **read-through cache** (check cache → on miss, query DB → store in cache → return), we serve the vast majority of requests from Redis (sub-millisecond) instead of hitting the database. This reduces DB load and cuts latency from ~10ms to ~1ms for cache hits.

11. **If the same long URL is submitted multiple times, should it return the same short URL or a different one each time?**
    - **With Hash + Collision Resolution**: Same longURL → same hash → same shortURL (deterministic). **With Base-62 Conversion**: Each request generates a new unique ID → different shortURL each time. You can add a check: "Is this longURL already in the DB?" → if yes, return the existing shortURL. This saves storage but adds a DB lookup on every write. The chapter's design includes this check (Step 2 in the shortening flow).

12. **Walk through the complete lifecycle of creating and then using a short URL.**
    - **Creation**: Client POSTs longURL → Web server checks if longURL exists in DB → If not, ID generator creates unique ID → base-62 converts ID to shortURL → Saves (id, shortURL, longURL) to DB → Returns shortURL to client.
    - **Usage**: User clicks shortURL → Request hits load balancer → Routed to web server → Server checks Redis cache for shortURL → On HIT: gets longURL → On MISS: queries DB, updates cache → Returns 301/302 redirect with longURL → Browser navigates to original site.

---

### Advanced / Scenario-Based Questions

13. **You notice that 20% of short URLs account for 80% of all redirect traffic. How would you optimize for this?**
    - This is a classic **80/20 (Pareto) distribution**. Optimizations:
      - **Multi-tier caching**: Hot URLs in local in-memory cache (fastest), warm URLs in Redis, cold URLs in DB only.
      - **CDN caching**: For the hottest URLs, cache the 301 redirect response at the CDN edge — users get redirected without even hitting your servers.
      - **Pre-warming cache**: Proactively load known popular URLs into cache.
      - **Read replicas**: Add more DB read replicas to handle the long tail of cache misses.

14. **How would you handle database scaling when you have 365 billion records?**
    - **Sharding strategy**: Shard by the hash of shortURL (e.g., first character or consistent hashing). This distributes reads and writes evenly across shards. **Replication**: Master-slave per shard — master for writes, multiple slaves for reads. **Archiving**: URLs older than a threshold with zero traffic could be archived to cold storage. **Index optimization**: B-tree index on shortURL column for O(log n) lookups. At 365B records, you'd need ~thousands of shards to keep each shard manageable.

15. **A malicious user is generating millions of short URLs per minute to exhaust your ID space and overwhelm your system. How do you defend against this?**
    - **Rate limiting** (Chapter 4): Limit URL creation requests per IP address, per API key, or per authenticated user. Example: max 100 URLs per minute per IP.
    - **Authentication**: Require API keys or user accounts for URL creation.
    - **CAPTCHA**: For anonymous users, add a CAPTCHA challenge on bulk creation.
    - **Monitoring & alerting**: Detect unusual spikes in write QPS and trigger automated throttling.
    - **IP blacklisting**: Block known malicious IPs at the load balancer level.

16. **Your URL shortener needs to work across multiple data centers globally. What challenges arise and how do you solve them?**
    - **Data synchronization**: Users create URLs in one DC but may access them from another. Solution: asynchronous replication across DCs with eventual consistency. Short URLs are immutable (no updates/deletes), so conflicts are rare.
    - **ID generation**: Snowflake handles multi-DC natively (5-bit datacenter ID ensures uniqueness across DCs).
    - **Cache consistency**: Each DC has its own Redis cache. On a cache miss, query local DB replica. Replication lag is acceptable since URLs are append-only.
    - **GeoDNS**: Route users to the nearest DC for low latency.
    - **Failover**: If one DC goes down, redirect all traffic to a healthy DC.

17. **Design an analytics layer on top of the URL shortener. What data would you capture and how?**
    - **Use 302 redirects** so every click passes through your servers.
    - **Data to capture per click**: timestamp, shortURL, user-agent (browser/OS), IP address (for geo-location), referrer URL, device type.
    - **Architecture**: Log each click event asynchronously to a **message queue** (Kafka). Consumers process events and write to an **analytics data warehouse** (e.g., ClickHouse, BigQuery). Build dashboards for: total clicks, unique visitors, clicks over time, geographic distribution, top referrers.
    - **Why async?**: Click logging must not slow down the redirect. Fire-and-forget to the message queue, then redirect immediately.

18. **If the unique ID generator goes down, what happens? How do you ensure high availability for this critical component?**
    - The ID generator is a **single point of failure** for the shortening flow (not redirecting — that only needs cache/DB).
    - **Mitigation**: Run multiple ID generator instances across data centers. Snowflake inherently supports this (different datacenter + machine IDs). If one instance fails, others continue generating unique IDs. Use a **load balancer** in front of ID generator instances. Pre-generate a **batch of IDs** and cache them locally on each web server so there's a buffer if the ID service is temporarily unreachable.

---

## Key Numbers to Remember

| Metric | Value |
|--------|-------|
| Daily URL creation | 100 million |
| Write QPS | ~1,160 |
| Read QPS (10:1) | ~11,600 |
| Total URLs (10 years) | 365 billion |
| Storage (10 years) | ~365 TB |
| Hash length | **7 characters** |
| Character set | 62 (0-9, a-z, A-Z) |
| 62^7 | ~3.5 trillion |
| URL avg size | ~100 bytes |

---

## Quick Chapter Summary (2-Page Revision Sheet)

### Page 1 — What, Why, and How

**What is a URL Shortener?**
A service that converts long URLs into short, compact links (e.g., `tinyurl.com/zn9edcu`). Clicking the short link redirects you to the original URL.

**Scale at a glance:** 100M URLs/day | ~1.2K writes/sec | ~12K reads/sec | 365B records over 10 years | ~365 TB storage | Hash length = 7 chars from a 62-character set.

**Two APIs:**
- `POST /api/v1/data/shorten` → takes a longURL, returns a shortURL
- `GET /api/v1/{shortUrl}` → redirects (301 or 302) to the longURL

**301 vs 302 Redirect:**
- 301 (Permanent) → browser caches it, less server load, no analytics
- 302 (Temporary) → every click hits your server, enables click tracking

**Data Model:** Relational DB table with 3 columns — `id` (BIGINT PK), `shortURL` (VARCHAR 7), `longURL` (TEXT).

**Two Hash Function Approaches:**

| | Hash + Collision Resolution | Base-62 Conversion |
|---|---|---|
| How | CRC32/MD5/SHA-1 → take first 7 chars → check for collision → re-hash if needed | Generate unique ID (Snowflake) → convert to base-62 string |
| Collisions | Possible — use Bloom Filter to speed up checks | Impossible — each ID is unique |
| URL length | Fixed (always 7) | Variable (grows with ID) |
| Predictable? | No (hash output is random) | Yes (sequential IDs) |
| Needs ID gen? | No | Yes |

**Chosen approach: Base-62 Conversion** — zero collisions, simpler at scale.

**URL Shortening Flow:**
longURL → check if already in DB → if not, generate unique ID → convert to base-62 → save (id, shortURL, longURL) → return shortURL.

**URL Redirecting Flow:**
User clicks shortURL → Load Balancer → Web Server → check Redis cache → HIT: return longURL → MISS: query DB, update cache → 301/302 redirect to longURL.

---

### Page 2 — Architecture, Scaling, and Interview Essentials

**System Architecture:**

```
Client → Load Balancer → Web Servers (stateless)
                              │
                   ┌──────────┴──────────┐
                   ▼                     ▼
             Redis Cache            Database
          (shortURL→longURL)    (id, short, long)
                                      │
                   Distributed Unique ID Generator
                        (Snowflake)
```

**Why Cache?** Reads are 10x writes. Redis serves most redirects in <1ms. Only cache misses hit the DB.

**Scaling strategies:**
- **Web tier**: Stateless → add/remove servers behind LB freely
- **Database**: Master-slave replication (read/write split) + sharding (by shortURL hash)
- **Cache**: Redis cluster across data centers
- **ID Generator**: Snowflake supports multi-DC natively (datacenter ID + machine ID)

**Wrap-up talking points for interviews:**
- Rate limiting to prevent abuse (Chapter 4)
- Analytics via 302 redirects + async event logging (Kafka → data warehouse)
- Multi-data-center with GeoDNS, async replication, local caches
- ID generator HA: multiple instances, pre-generated ID batches as buffer

**Top 10 things to remember:**

1. 100M URLs/day, 365B over 10 years, 365 TB storage
2. Hash length = 7 (because 62^7 ≈ 3.5T > 365B)
3. Base-62 conversion > Hash+collision for production (no collisions)
4. Snowflake ID generator feeds into base-62 conversion
5. 301 = cached by browser (performance), 302 = tracked by server (analytics)
6. Read-through cache (Redis) is essential — 10:1 read/write ratio
7. DB table: id, shortURL, longURL — simple and effective
8. Bloom Filter optimizes the hash+collision approach (reduces DB lookups)
9. Sharding key for DB: hash of shortURL for even distribution
10. Same longURL submitted twice: base-62 gives different shortURLs unless you add a DB check

**One-liner to open your interview answer:**
> "A URL shortener at scale needs three things: a collision-free ID-to-hash conversion (base-62 + Snowflake), a cache-first read path for high-throughput redirects, and a horizontally scalable stateless web tier behind a load balancer."

---

*Ready for the next chapter when you are!*
