# Data types and Capacity

Absolutely. Let's turn this into a **Database Engineering + System Design foundation**, not just SQL syntax.

The storage calculation you just learned is the beginning. In real companies, engineers think about **data size, traffic, memory, CPU, indexes, network, reliability, scaling, and cost together**.

---

## Part 1 — Solve the Storage Problem

Our problem was:

> 5 million users  
> 4 posts/user/day  
> 2 KB/post  
> 5-year retention  
> 40% indexes + overhead  
> 3 database copies

Let's calculate it step by step.

## Step 1: Posts per day

```text
5,000,000 users    ×   4 posts/user/day   = 20,000,000 posts/day
```

So:

 **20 million posts/day**

---

## Step 2: Storage per day

Each post:

```text
2 KB
```

Therefore:

```text
20,000,000 × 2 KB
=
40,000,000 KB
```

Approximately:

```text
40 GB/day
```

---

## Step 3: Storage per year

```text
40 GB × 365
=
14,600 GB
```

Approximately:

```text
14.6 TB/year
```

---

## Step 4: Five years

```text
14.6 TB × 5
=
73 TB
```

So raw post data:

**≈ 73 TB**

---

## Step 5: Add 40% overhead

We assume:

```text
indexes + database overhead = 40%
```

Therefore:

```text
73 TB × 1.40
=
102.2 TB
```

So one database's estimated storage:

**≈ 102 TB**

---

## Step 6: Three copies

You have:

```text
1 Primary
2 Replicas
```

So:

```text
102.2 TB × 3
=
306.6 TB
```

### Final rough estimate

```text
≈ 307 TB
```

That's the basic capacity-planning answer.

But now comes the **real engineering thinking**.

---

# Part 2 — Why This Calculation Is Not Enough

A beginner might say:

> "We need a 307 TB database."

A database/system engineer asks:

### 1. Do we really need to keep all 5 years in MySQL?

Maybe not.

### 2. Do posts contain images/videos?

If yes, those might be stored elsewhere.

### 3. What is the actual average row size?

2 KB may be an assumption.

### 4. How large are indexes?

40% may be completely wrong for the actual schema.

### 5. Are the replicas full copies?

Usually yes for ordinary database replication, but architecture matters.

### 6. Do we need backups?

Yes.

### 7. What happens when storage reaches 80%?

We need operational headroom.

### 8. Is traffic growing?

Probably.

### 9. Are all five years of data equally important?

Probably not.

That's where **system design** begins.

---

# Part 3 — Data Lifecycle

Instead of:

```text
Everything → MySQL forever
```

a company might use:

```text
                    ┌── Hot
                    │   MySQL
                    │
New Data ───────────┤
                    │
                    ├── Warm
                    │   Object storage / warehouse
                    │
                    └── Cold
                        Archive
```

For example:

```text
0–90 days
     ↓
MySQL

3–12 months
     ↓
cheaper storage

1+ year
     ↓
archive
```

This can dramatically reduce database costs.

---

# Part 4 — Database vs File Storage

Suppose a post contains:

```text
Post text = 2 KB
Image = 4 MB
```

If you have:

```text
20 million posts/day
```

and every post has an image:

### Text

```text
20M × 2 KB
≈ 40 GB/day
```

### Images

```text
20M × 4 MB
≈ 80 TB/day
```

Look at the difference:

```text
Text       ≈ 40 GB/day
Images     ≈ 80 TB/day
```

The image data dominates completely.

That's why production systems commonly separate:

```text
MySQL
  ↓
post metadata

Object Storage
  ↓
images/videos/files
```

For example:

```text
posts

id
user_id
text
image_url
created_at
```

The actual image isn't necessarily inside the database.

---

# Part 5 — Capacity Planning Is Bigger Than Storage

You should think about a system as:

```text
             SYSTEM
                │
     ┌──────────┼──────────┐
     ↓          ↓          ↓
  Storage      CPU        RAM
     │          │          │
     └──────────┼──────────┘
                ↓
             Network
                │
                ↓
           Database
                │
        ┌───────┼───────┐
        ↓       ↓       ↓
      Reads   Writes   Cache
```

Let's understand each.

---

# Part 6 — QPS / RPS

Two terms you'll frequently see:

```text
QPS = Queries Per Second
RPS = Requests Per Second
```

Suppose your application receives:

```text
8,640,000 requests/day
```

There are:

```text
86,400 seconds/day
```

Therefore:

```text
8,640,000 / 86,400
=
100 requests/sec
```

So average:

**100 RPS**

But you cannot necessarily design for 100.

Maybe your peak is:

```text
500 RPS
```

So your infrastructure needs to handle the peak.

---

# Part 7 — Peak Traffic

Suppose:

```text
Average = 100 RPS
Peak = 1,000 RPS
```

This means traffic can be:

```text
10× higher
```

during certain periods.

For example:

```text
Normal:
100 RPS

Festival:
800 RPS

Flash sale:
2,000 RPS
```

This is why capacity planning uses **peak traffic**, not only average traffic.

---

# Part 8 — Read/Write Ratio

Suppose:

```text
100,000 requests/sec
```

and:

```text
90% reads
10% writes
```

Then:

```text
Read:
100,000 × 90%
=
90,000 reads/sec

Write:
100,000 × 10%
=
10,000 writes/sec
```

This tells us a lot about architecture.

Potential architecture:

```text
             Application
                  │
          ┌───────┴───────┐
          ↓               ↓
       Writes            Reads
          ↓               ↓
       Primary       Read Replicas
```

---

# Part 9 — Why Read Replicas Exist

Imagine:

```text
1 database
```

receiving:

```text
90,000 reads/sec
10,000 writes/sec
```

The database may become overloaded.

You could have:

```text
             Application
                  │
        ┌─────────┴─────────┐
        ↓                   ↓
     Writes              Reads
        ↓                   ↓
    Primary DB      ┌───────┼───────┐
                    ↓       ↓       ↓
                 Replica Replica Replica
```

Now reads can be distributed.

This is called:

**Read replication / read scaling.**

---

# Part 10 — But Replication Creates Another Problem

Replication isn't free.

You now have:

```text
Primary
Replica 1
Replica 2
Replica 3
```

If database size is:

```text
5 TB
```

then roughly:

```text
5 × 4
=
20 TB
```

of database copies.

And that's before considering backup architecture.

So:

> **Performance and reliability can increase storage requirements.**

---

# Part 11 — Database Indexes

This is one of the most important things you should learn.

Suppose:

```sql
SELECT *
FROM users
WHERE email = 'abc@gmail.com';
```

Without an index, the database may need to inspect many rows.

Imagine:

```text
100 million users
```

A naive search could involve a huge amount of work.

Create:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Now the database can use an index structure to find matching rows much faster.

Think of an index like:

```text
Book
│
├── Index
│    "Database" → page 520
│
└── Actual pages
```

---

# Part 12 — But Indexes Cost Storage

Suppose:

```text
Table = 500 GB
```

You add several large indexes.

You might end up with:

```text
Table:
500 GB

Indexes:
200 GB

Total:
700 GB
```

The exact number depends on the schema and storage engine.

So:

> **Indexes improve query performance but consume storage and can increase write cost.**

---

# Part 13 — Indexes Also Slow Writes

Suppose:

```sql
INSERT INTO users ...
```

If you have:

```text
1 index
```

the database needs to update that index.

If you have:

```text
10 indexes
```

it has more index structures to maintain.

Conceptually:

```text
INSERT
  │
  ├── Update table
  ├── Update index 1
  ├── Update index 2
  ├── Update index 3
  └── ...
```

Therefore:

> Don't create indexes blindly.

---

# Part 14 — Cardinality

Suppose:

```text
users = 100 million
```

Column:

```text
country
```

might contain:

```text
India
USA
UK
Japan
...
```

Only a limited number of distinct values.

But:

```text
email
```

might have:

```text
100 million unique values
```

The number of distinct values is related to **cardinality**.

High-cardinality fields often make selective indexes more useful.

---

# Part 15 — Composite Index

Suppose you frequently query:

```sql
SELECT *
FROM orders
WHERE user_id = 100
AND created_at > '2026-01-01';
```

You might consider:

```sql
CREATE INDEX idx_orders_user_date
ON orders(user_id, created_at);
```

This is a:

**Composite index.**

The order matters:

```text
(user_id, created_at)
```

is not equivalent to:

```text
(created_at, user_id)
```

for every query.

This is an important interview topic.

---

# Part 16 — EXPLAIN

One of the most important commands:

```sql
EXPLAIN
```

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'abc@gmail.com';
```

It helps you understand how MySQL plans to execute the query.

You'll eventually learn to look at things such as:

```text
type
possible_keys
key
rows
filtered
Extra
```

This is where SQL starts becoming **database performance engineering**.

---

# Part 17 — Row Size

Let's go deeper into storage.

Suppose:

```sql
CREATE TABLE users (
    id BIGINT,
    name VARCHAR(100),
    email VARCHAR(255),
    age TINYINT,
    active BOOLEAN
);
```

Conceptually:

```text
id       → 8 bytes
age      → 1 byte
boolean  → 1 byte
strings  → variable
```

But the real row isn't simply:

```text
8 + 1 + 1 + name + email
```

There are also storage-engine and row-format considerations.

Therefore:

> For production capacity planning, use **measured data** where possible rather than relying entirely on theoretical byte counts.

---

# Part 18 — NULL Has a Cost Too

Suppose:

```sql
middle_name VARCHAR(100) NULL
```

The database needs information about whether the value is:

```text
NULL
```

or:

```text
''
```

or an actual string.

NULL handling contributes to row metadata/overhead.

This is another reason simplistic:

```text
sum(column sizes)
```

isn't an exact production calculation.

---

# Part 19 — Data Type Selection

Suppose you're designing:

```sql
age
```

Would you use:

```sql
BIGINT
```

?

Probably not.

You could use something like:

```sql
TINYINT UNSIGNED
```

because the domain is small.

For:

```text
employee count
```

maybe:

```text
INT
```

For:

```text
global event IDs
```

you might need:

```text
BIGINT
```

The rule is:

> **Choose a type based on the domain and expected future range, not simply the largest available type.**

---

# Part 20 — UUID vs INT

This is a major production design topic.

Traditional:

```text
id = 1
id = 2
id = 3
```

could use:

```text
INT
```

or:

```text
BIGINT
```

Another option:

```text
550e8400-e29b-41d4-a716-446655440000
```

is a UUID.

### INT/BIGINT advantages

```text
smaller
simple
fast comparisons
compact indexes
```

### UUID advantages

```text
globally unique
can be generated across distributed systems
doesn't expose simple sequential IDs
```

But UUIDs can have storage/index-performance tradeoffs depending on representation and database design.

This is an excellent system-design interview topic.

---

# Part 21 — Database Connections

Suppose:

```text
10 application servers
```

Each has:

```text
50 DB connections
```

Then:

```text
10 × 50
=
500 connections
```

Now suppose you scale to:

```text
100 application servers
```

You could accidentally create:

```text
100 × 50
=
5,000 connections
```

Your database may not be happy.

That's why:

**Connection pooling**

is extremely important.

---

# Part 22 — Connection Pool

Instead of:

```text
Every request
     ↓
Create DB connection
     ↓
Query
     ↓
Destroy connection
```

you maintain:

```text
Application
     │
     ↓
Connection Pool
 ┌───┼───┐
 ↓   ↓   ↓
DB connections
```

Requests reuse connections.

This reduces connection creation overhead.

---

# Part 23 — Transactions

Imagine bank transfer:

```text
Account A = ₹1,000
Account B = ₹500
```

Transfer:

```text
₹100
```

We need:

```text
A = ₹900
B = ₹600
```

What if:

```text
A gets debited
```

but the application crashes before:

```text
B gets credited
```

That's unacceptable.

So we use transactions:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If something fails:

```sql
ROLLBACK;
```

---

# Part 24 — ACID

You should memorize the concept, not merely the acronym.

```text
A → Atomicity
C → Consistency
I → Isolation
D → Durability
```

### Atomicity

All or nothing.

### Consistency

Database remains valid according to its constraints/rules.

### Isolation

Concurrent transactions shouldn't improperly interfere with one another.

### Durability

Committed data should survive appropriate failures.

---

# Part 25 — Concurrency Problems

Suppose:

```text
Bank balance = ₹1,000
```

Two requests arrive simultaneously:

```text
User A → withdraw ₹800
User B → withdraw ₹800
```

If the operations aren't properly coordinated, both might incorrectly believe ₹1,000 is available.

This introduces:

```text
Race conditions
Lost updates
Dirty reads
Non-repeatable reads
Phantom reads
```

These lead into:

**Transaction isolation levels and locking.**

---

# Part 26 — Deadlocks

Imagine:

```text
Transaction A
locks Row 1
waits for Row 2

Transaction B
locks Row 2
waits for Row 1
```

Diagram:

```text
A ──locks──> Row 1
│              ↑
│              │
waits          │
│              │
↓              │
Row 2 <──locks─ B
```

Neither can continue.

That's a:

**Deadlock.**

Database systems detect/handle deadlocks, and application design must be prepared to retry or otherwise handle failures.

---

# Part 27 — Caching

Suppose:

```text
1 million users
```

frequently request:

```text
Trending posts
```

You don't necessarily want every request hitting MySQL.

Instead:

```text
User
 ↓
Application
 ↓
Redis
 ↓
if cache miss
 ↓
MySQL
```

So:

```text
               ┌── Redis → HIT
Request → App ─┤
               └── MySQL → MISS
```

This is a fundamental architecture pattern.

---

# Part 28 — Cache Hit Ratio

Suppose:

```text
1,000,000 requests
```

and:

```text
900,000 served by cache
100,000 served by database
```

Then:

```text
Cache Hit Ratio
=
900,000 / 1,000,000
=
90%
```

So:

**90% cache hit ratio**

This is a very useful metric.

---

# Part 29 — Cache Eviction

Cache storage is limited.

Suppose Redis can hold:

```text
10 GB
```

but your data requires:

```text
50 GB
```

You need an eviction strategy.

Common concepts include:

```text
LRU
LFU
TTL
```

### LRU

Least Recently Used.

### LFU

Least Frequently Used.

### TTL

Time To Live.

Example:

```text
Cache this value for 10 minutes.
```

---

# Part 30 — Latency

Another critical system-design metric.

Suppose:

```text
API request
 ↓
Application
 ↓
Database
 ↓
Response
```

takes:

```text
200 ms
```

You might want:

```text
50 ms
```

Now you investigate:

```text
Network = 5 ms
Application = 10 ms
Database = 150 ms
Serialization = 5 ms
Other = 30 ms
```

Database is dominating.

This leads to:

```text
query optimization
indexes
caching
connection pooling
database scaling
```

---

# Part 31 — p50 / p95 / p99

This is a very important production concept.

Suppose 1,000 requests are made.

### p50

50% of requests are faster than this.

### p95

95% are faster than this.

### p99

99% are faster than this.

Example:

```text
p50 = 30 ms
p95 = 100 ms
p99 = 500 ms
```

Your average might look okay while some users experience terrible latency.

That's why production systems monitor percentiles.

---

# Part 32 — Availability

Suppose your application promises:

```text
99.9% availability
```

There are:

```text
365 × 24 × 60
=
525,600 minutes/year
```

0.1% downtime:

```text
525,600 × 0.001
=
525.6 minutes
```

That's roughly:

**8.76 hours/year**

Compare:

```text
99%
99.9%
99.99%
99.999%
```

Each additional "9" becomes significantly harder and more expensive.

---

# Part 33 — Redundancy

If you have:

```text
1 database
```

and it dies:

```text
Application
    ↓
   ❌
 Database
```

If you have redundancy:

```text
             ┌── DB Primary
Application ─┤
             └── DB Replica
```

failure of one component doesn't necessarily mean total outage.

This leads to:

```text
High Availability
Failover
Replication
Disaster Recovery
```

---

# Part 34 — RPO and RTO

Very important production concepts.

### RPO

**Recovery Point Objective**

Question:

> How much data can we afford to lose?

For example:

```text
RPO = 5 minutes
```

means you aim not to lose more than roughly five minutes of data in the relevant disaster scenario.

### RTO

**Recovery Time Objective**

Question:

> How quickly must the system recover?

Example:

```text
RTO = 30 minutes
```

means the recovery target is roughly 30 minutes.

---

# Part 35 — Backup vs Replication

This is a common interview trap.

Replication:

```text
Primary → Replica
```

helps availability and read scaling.

But if someone accidentally executes:

```sql
DELETE FROM users;
```

and the deletion replicates:

```text
Primary
 ↓
Replica
 ↓
Replica
```

you've replicated the mistake.

That's why:

> **Replication is not a replacement for backups.**

Backups give you a way to recover historical state.

---

# Part 36 — Sharding

Suppose:

```text
1 database
=
20 TB
```

and traffic becomes enormous.

You could split data across multiple database servers.

For example:

```text
Users 1–10M
      ↓
DB 1

Users 10M–20M
      ↓
DB 2

Users 20M–30M
      ↓
DB 3
```

This is **sharding**.

Now the workload is distributed.

But sharding introduces significant complexity.

---

# Part 37 — Partitioning vs Sharding

These are often confused.

### Partitioning

Usually splitting data within one database system/logical database:

```text
Table
│
├── Partition 1
├── Partition 2
├── Partition 3
```

### Sharding

Splitting data across separate database instances/servers:

```text
             Application
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
      DB1        DB2        DB3
```

Learn this distinction carefully.

---

# Part 38 — CAP Theorem

When you enter distributed systems, you'll encounter:

```text
C = Consistency
A = Availability
P = Partition tolerance
```

The important intuition is:

> In the presence of a network partition, a distributed system has to make trade-offs between strong consistency and availability.

Don't oversimplify CAP as "you can only ever choose two." The theorem is specifically about behavior **when a partition occurs**.

---

# Part 39 — Eventual Consistency

Suppose:

```text
Primary
  ↓
Replica
```

A user updates their profile:

```text
name = Vikas
```

The replica may briefly still show:

```text
name = OldName
```

until replication catches up.

That's an example of:

**Eventual consistency.**

This is an important distributed-system trade-off.

---

# Part 40 — Database Architecture You Should Understand

Eventually you should be comfortable looking at something like:

```text
                     Users
                       │
                       ↓
                 Load Balancer
                       │
            ┌──────────┼──────────┐
            ↓          ↓          ↓
          App 1      App 2      App 3
            │          │          │
            └──────────┼──────────┘
                       ↓
                    Redis
                       │
                 Cache Miss
                       ↓
                 DB Connection
                    Pool
                       │
              ┌────────┴────────┐
              ↓                 ↓
          Primary DB       Read Replicas
              │
              ↓
          Backups
```

And separately:

```text
Application
    │
    ├── MySQL → structured data
    │
    ├── Redis → cache
    │
    ├── Object Storage → files
    │
    ├── Kafka → events
    │
    └── Data Warehouse → analytics
```

This is much closer to **real backend architecture**.

---

# Part 41 — More Topics You Should Learn

Since you asked for **"more concepts like this,"** here's the roadmap I'd recommend.

## A. Database Fundamentals

```text
1. Data types
2. NULL
3. Constraints
4. Primary keys
5. Foreign keys
6. Candidate keys
7. Composite keys
8. Surrogate keys
9. Normalization
10. Denormalization
```

---

## B. Storage Engineering

```text
11. Row size
12. Page/block concepts
13. Table size
14. Index size
15. Storage estimation
16. Data growth rate
17. Retention
18. Archiving
19. Compression
20. Replication storage
21. Backup storage
```

---

## C. Query Performance

```text
22. Indexes
23. Composite indexes
24. Covering indexes
25. Cardinality
26. Selectivity
27. EXPLAIN
28. Query plans
29. Full table scans
30. Slow queries
31. Query optimization
```

---

## D. Transaction Engineering

```text
32. Transactions
33. ACID
34. Isolation levels
35. Locks
36. Row-level locks
37. Table locks
38. Deadlocks
39. MVCC
40. Race conditions
```

---

## E. Application + Database

```text
41. Connection pooling
42. N+1 queries
43. ORM
44. Query builders
45. Prepared statements
46. SQL injection
47. Pagination
48. Cursor pagination
49. Batch processing
```

---

## F. Scaling

```text
50. Vertical scaling
51. Horizontal scaling
52. Read replicas
53. Replication
54. Partitioning
55. Sharding
56. Database routing
57. Load balancing
```

---

## G. Caching

```text
58. Redis
59. Cache-aside
60. Write-through
61. Write-back
62. TTL
63. LRU
64. LFU
65. Cache invalidation
66. Cache stampede
67. Cache hit ratio
```

---

## H. Reliability

```text
68. Backups
69. Disaster recovery
70. Failover
71. High availability
72. RPO
73. RTO
74. Replication lag
75. Health checks
76. Monitoring
77. Alerting
```

---

## I. Distributed Systems

```text
78. CAP theorem
79. Consistency models
80. Eventual consistency
81. Distributed transactions
82. Idempotency
83. Message queues
84. Kafka
85. Event-driven architecture
86. Rate limiting
87. Distributed locks
```

---

# Part 42 — And One More Important Area: System Estimation

This is particularly useful for **system-design interviews**.

You should learn how to estimate:

### Users

```text
Total users
DAU
MAU
Concurrent users
```

### Traffic

```text
RPS
QPS
Peak RPS
Read/write ratio
```

### Storage

```text
Rows/day
Bytes/row
GB/day
TB/year
Retention
```

### Network

```text
Requests/sec
×
Average response size
=
Bandwidth
```

### Memory

```text
Number of cached objects
×
Average object size
```

### Servers

```text
Traffic
÷
capacity/server
=
required servers
```

This is called **back-of-the-envelope estimation**.

---

# Part 43 — Example of Full System Estimation

Suppose you're designing a Twitter/X-like application.

You have:

```text
100 million registered users
```

Suppose:

```text
10% daily active
```

Then:

```text
100M × 10%
=
10M DAU
```

Each active user makes:

```text
20 requests/day
```

Therefore:

```text
10M × 20
=
200M requests/day
```

Average RPS:

```text
200M / 86,400
≈ 2,315 RPS
```

Suppose peak is 5× average:

```text
2,315 × 5
≈ 11,575 RPS
```

So you might design around:

**~12K peak RPS**, plus additional safety margin.

Now you've gone from:

```text
100M users
```

to:

```text
10M DAU
↓
200M requests/day
↓
2.3K average RPS
↓
~12K peak RPS
```

This is exactly the kind of reasoning used in system design.

---

# Part 44 — The Bigger Picture

Eventually, you should be able to take a vague requirement:

> "Build a social media application for 100 million users."

and immediately start asking:

```text
How many DAU?
        ↓
How many concurrent users?
        ↓
How many requests/sec?
        ↓
Read/write ratio?
        ↓
Average request size?
        ↓
Daily data generated?
        ↓
Yearly storage?
        ↓
Indexes?
        ↓
Backups?
        ↓
Replication?
        ↓
Cache?
        ↓
Database?
        ↓
Object storage?
        ↓
Partitioning?
        ↓
Sharding?
        ↓
Failure strategy?
        ↓
RPO/RTO?
```

That is **system-design thinking**.

---

# Your Learning Path From Here

Since you're currently learning MySQL, I recommend **not trying to memorize all 87 topics at once**.

Use this progression:

```text
SQL
 │
 ├── Data Types
 │
 ├── CRUD
 │
 ├── Filtering
 │
 ├── Aggregations
 │
 ├── JOINs
 │
 └── Subqueries
       ↓
Database Design
 │
 ├── Keys
 ├── Constraints
 ├── Normalization
 └── Relationships
       ↓
Performance
 │
 ├── Indexes
 ├── EXPLAIN
 ├── Query Plans
 └── Optimization
       ↓
Transactions
 │
 ├── ACID
 ├── Locks
 ├── Isolation
 └── Deadlocks
       ↓
Scaling
 │
 ├── Caching
 ├── Replication
 ├── Partitioning
 └── Sharding
       ↓
System Design
 │
 ├── Capacity Planning
 ├── RPS/QPS
 ├── Storage
 ├── Latency
 ├── Availability
 ├── RPO/RTO
 └── Distributed Systems
```

**The most valuable next exercise** would be to practice 10–15 real capacity-planning problems: social media, WhatsApp, e-commerce, banking, YouTube, URL shortener, food delivery, stock-trading platform, etc. Each problem can teach you a different concept—**storage → RPS → RAM → bandwidth → database sizing → caching → replication → scaling**.
