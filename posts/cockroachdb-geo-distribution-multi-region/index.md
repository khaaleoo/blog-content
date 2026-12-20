---
title: Introduction to CockroachDB Part 5 - Geo-Distribution & Multi-Region
slug: cockroachdb-geo-distribution-multi-region
description: "Learn how CockroachDB's native geo-distribution works: multi-region setup, REGIONAL BY ROW, GLOBAL tables, survival goals, and latency trade-offs for global applications."
date: 2026-06-02
status: published
tags: [CockroachDB, Distributed SQL Database, Geo-Replication, Scalability]
series: cockroachdb-intro
seriesOrder: 5
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1780128524/cockroach-db-part5-5x1_pdelfk.png
---

# I. Overview

One of the most powerful — and unique — capabilities of CockroachDB is **native geo-distribution**. Instead of complex replication setups or region-specific database instances, CockroachDB lets you declare data locality as part of your schema. Your database handles the rest.

In this part, we'll explore how multi-region clusters work, the different table locality types, and the latency trade-offs involved.

![](https://res.cloudinary.com/dl2s04kym/image/upload/v1780128533/cockroach-db-part5-16x9_duufzx.png)

# II. Why Geo-Distribution Matters

For applications with a global user base, the challenge is familiar: data stored in `us-east-1` has high latency for users in Southeast Asia or Europe. Traditional solutions involve:

- Running separate database instances per region (complex, hard to keep consistent)
- Caching aggressively (stale data risk)
- Accepting high latency (bad user experience)

CockroachDB offers a fourth option: a **single logical database** that stores data close to where it's needed, automatically.

# III. Setting Up a Multi-Region Cluster

Adding regions to a CockroachDB database is a simple SQL statement:

```sql
ALTER DATABASE myapp ADD REGION "us-east1";
ALTER DATABASE myapp ADD REGION "europe-west1";
ALTER DATABASE myapp ADD REGION "asia-southeast1";

-- Set a primary region
ALTER DATABASE myapp PRIMARY REGION "us-east1";
```

Each region maps to a set of CockroachDB nodes deployed in that geography. The cluster automatically replicates data according to the locality rules you define.

# IV. Table Locality Types

CockroachDB gives you three ways to declare where a table's data should live:

## 🌍 REGIONAL BY TABLE

All data in the table lives in one specific region. Best for tables with a clear "home" region.

```sql
ALTER TABLE configs SET LOCALITY REGIONAL BY TABLE IN "us-east1";
```

Reads and writes from that region are fast. Other regions pay higher latency.

## 🌐 GLOBAL

Data is replicated to all regions. Best for read-heavy reference data that needs to be fast everywhere.

```sql
ALTER TABLE currencies SET LOCALITY GLOBAL;
```

Reads are fast from any region. Writes are slower (must achieve global consensus). Use this for data that rarely changes: country lists, currency codes, feature flags.

## 👤 REGIONAL BY ROW

The most powerful option — **each row** can belong to a different region. CockroachDB automatically routes each row to its home region.

```sql
ALTER TABLE users SET LOCALITY REGIONAL BY ROW;
```

CockroachDB automatically adds a hidden `crdb_region` column:

```sql
-- User in Asia
INSERT INTO users (name, email, crdb_region)
VALUES ('Nguyen Van A', 'a@example.com', 'asia-southeast1');

-- User in Europe
INSERT INTO users (name, email, crdb_region)
VALUES ('Jean Dupont', 'jean@example.com', 'europe-west1');
```

When a user in Asia reads their own profile, CockroachDB routes the read to the Asia region — low latency. When the US reads that same row, it may pay cross-region latency, but that's expected and acceptable.

# V. Latency Trade-offs

Understanding the latency model is crucial for making the right locality decisions:

| Scenario | Approximate Latency |
| --- | --- |
| Read/Write in home region (REGIONAL BY ROW) | \~2ms |
| Read GLOBAL table from any region | \~2ms |
| Write GLOBAL table | \~100–200ms (global consensus) |
| Read cross-region row (REGIONAL BY ROW) | \~60–150ms |
| Write to non-home region | \~100–200ms |

**Rule of thumb:**

- User profiles, user-generated content → `REGIONAL BY ROW`
- Lookup tables, feature flags, config → `GLOBAL`
- Internal admin data → `REGIONAL BY TABLE` in your primary region

> [!TIP]
> **Key Takeaway:** REGIONAL BY ROW is the most powerful feature because it lets your database be smart about where each user's data lives — without any application-level routing logic.

# VI. Survival Goals

CockroachDB also lets you declare how your cluster should survive failures:

```sql
-- Survive the loss of any single zone (default)
ALTER DATABASE myapp SURVIVE ZONE FAILURE;

-- Survive the loss of an entire region
ALTER DATABASE myapp SURVIVE REGION FAILURE;
```

Region survival requires at least 3 regions and uses more replicas — which increases storage cost and write latency slightly, but gives you true regional fault tolerance.

# VII. Conclusion

Geo-distribution in CockroachDB is a first-class feature built into the SQL layer — not an afterthought or a complex operational setup. With a few `ALTER TABLE` statements, you can turn a single-region database into a globally distributed system that keeps data close to users.

In [**Part 6**](/blog/cockroachdb-performance-query-optimization), the final part, we'll look at performance optimization: how to use `EXPLAIN ANALYZE`, design effective indexes, and avoid common pitfalls when migrating from PostgreSQL.

Thank you for reading! 😊
