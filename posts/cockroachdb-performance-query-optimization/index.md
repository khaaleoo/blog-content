---
title: "Introduction to CockroachDB Part 6 - Performance & Query Optimization"
slug: cockroachdb-performance-query-optimization
description: "Master CockroachDB performance tuning: use EXPLAIN ANALYZE to diagnose slow queries, design effective indexes, avoid common migration pitfalls from PostgreSQL, and monitor your cluster."
date: 2026-06-02
status: published
tags: [CockroachDB, Distributed SQL Database, Scalability]
series: cockroachdb-intro
seriesOrder: 6
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1780414833/cockroach-db-part6-5x1_bb8p5b.png
---

# I. Overview

CockroachDB is powerful, but like any database, poor query patterns or schema design can bottleneck your application. In this final part of the series, we'll look at the tools and techniques for understanding and optimizing query performance.

![](https://res.cloudinary.com/dl2s04kym/image/upload/v1780128541/cockroach-db-part6-16x9_js8c9s.png)

# II. EXPLAIN & EXPLAIN ANALYZE

The starting point for any performance investigation is `EXPLAIN`.

**EXPLAIN** — Shows the query execution plan without running the query:

```sql
EXPLAIN SELECT * FROM users WHERE email = 'alice@example.com';
```

```javascript
    tree     |        field       |      description
-------------+--------------------+------------------------
             | distributed        | false
             | vectorized         | true
  index join |                    |
   │         | table              | users@primary
   └── scan  |                    |
             | table              | users@users_email_key
             | spans              | [/'alice@example.com']
```

**EXPLAIN ANALYZE** — Actually runs the query and shows real execution stats:

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123 AND status = 'pending';
```

```javascript
planning time: 1ms
execution time: 45ms

• filter
│ actual row count: 12
│ filter: status = 'pending'
│
└── • scan
      actual row count: 8,432
      KV rows read: 8,432    ← reading too many rows!
      table: orders@orders_user_idx
```

The output above shows a problem: we're scanning 8,432 rows to return 12. That's a sign we need a better index.

# III. Index Strategies

## Basic Composite Index

```sql
-- Without index: full table scan on status
CREATE INDEX ON orders (user_id, status);

-- Now the query above scans only 12 rows
```

## Covering Index (STORING)

Avoid going back to the primary index by storing needed columns in the index itself:

```sql
CREATE INDEX ON orders (user_id, status) STORING (total, created_at);

-- This query is served entirely from the index — no table lookup needed
SELECT total, created_at FROM orders WHERE user_id = 123 AND status = 'pending';
```

## Partial Index

Index only the rows that match a condition — smaller and faster:

```sql
-- Only index pending orders (much smaller than indexing all orders)
CREATE INDEX ON orders (user_id, created_at)
  WHERE status = 'pending';
```

## Hash-Sharded Indexes

A common CockroachDB-specific problem: **hotspot ranges**. If your primary key is sequential (like an auto-increment ID or timestamp), all inserts go to the same Range — creating a write hotspot.

```sql
-- Distribute inserts evenly across 8 shards
CREATE INDEX ON events (created_at) USING HASH WITH BUCKET_COUNT = 8;
```

# IV. Common Pitfalls When Migrating from PostgreSQL

If you're migrating an existing app from PostgreSQL to CockroachDB, watch out for these:

**1. Sequential Primary Keys — creates write hotspots**

```sql
-- ❌ Avoid: all inserts hit the same Range
CREATE TABLE orders (id SERIAL PRIMARY KEY, ...);

-- ✅ Better: distributes writes evenly
CREATE TABLE orders (id UUID PRIMARY KEY DEFAULT gen_random_uuid(), ...);
```

**2. Large Transactions — increases conflict chance**

```sql
-- ❌ Avoid: one giant transaction
DELETE FROM logs WHERE created_at < NOW() - INTERVAL '30 days';

-- ✅ Better: batch deletes in a loop
DELETE FROM logs WHERE created_at < NOW() - INTERVAL '30 days' LIMIT 1000;
```

**3. Schema Changes Are Online**

Unlike PostgreSQL, CockroachDB performs **all schema changes online** — adding a column, creating an index, or dropping a table never locks the table. You can safely run migrations in production without downtime.

**4. Large Imports**

CockroachDB's `IMPORT` command is much faster than `psql COPY` for large datasets:

```sql
IMPORT INTO users (id, name, email)
CSV DATA ('gs://my-bucket/users.csv');
```

# V. Monitoring Performance

Beyond `EXPLAIN ANALYZE`, CockroachDB provides several built-in tools:

**Statement Statistics** — See the slowest queries across your cluster:

```sql
SELECT query, mean_latency_seconds, execution_count
FROM crdb_internal.statement_statistics
ORDER BY mean_latency_seconds DESC
LIMIT 10;
```

**Admin UI** — The built-in dashboard at `:8080` shows:

- SQL Statement Fingerprints with P50/P90/P99 latency
- Hot ranges (ranges with disproportionate traffic)
- Index usage recommendations
- Network latency heatmap across nodes

# VI. Conclusion

Performance optimization in CockroachDB follows many of the same principles as PostgreSQL — good indexes, avoiding full table scans, batching large operations — but with a few distributed-specific considerations like hotspot avoidance and transaction retries.

This wraps up our CockroachDB series! Here's what we covered:

- [**Part 1**](/blog/cockroachdb-distributed-sql-database): What CockroachDB is and its core ACID guarantees
- [**Part 2**](/blog/cockroachdb-architecture-under-the-hood): Internal architecture — Ranges, Raft, Leaseholders, HLC
- [**Part 3**](/blog/cockroachdb-setup-and-first-steps): Getting started with a local cluster
- [**Part 4**](/blog/cockroachdb-transactions-serializable-isolation): Transactions and serializable isolation
- [**Part 5**](/blog/cockroachdb-geo-distribution-multi-region): Geo-distribution and multi-region deployments
- [**Part 6**](/blog/cockroachdb-performance-query-optimization): Performance and query optimization

I hope this series gives you a solid foundation for using CockroachDB in production. If you have questions or feedback, feel free to reach out!

Thank you! 🙌
