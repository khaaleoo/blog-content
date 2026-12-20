---
title: Introduction to CockroachDB Part 3 - Setup & First Steps
slug: cockroachdb-setup-and-first-steps
description: "A hands-on guide to setting up CockroachDB locally with Docker, connecting with a PostgreSQL client, and running your first distributed SQL queries."
date: 2026-05-30
status: published
tags: [CockroachDB, Distributed SQL Database]
series: cockroachdb-intro
seriesOrder: 3
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1780144845/cockroach-db-part3-5x1.png_unrk8c.png
---

# I. Overview

Enough theory — let's get our hands dirty. In this part, we'll set up CockroachDB locally using Docker, connect to it with a standard PostgreSQL client, and run some basic SQL to get a feel for how it works.

![](https://res.cloudinary.com/dl2s04kym/image/upload/v1780144845/cockroach-db-part3-16x9_h8b6ak.png)

# II. Local Setup with Docker

The fastest way to get started is with Docker. You don't need to install anything on your machine directly.

**Prerequisites:** Docker installed and running.

**Step 1 — Pull the CockroachDB image:**

```bash
docker pull cockroachdb/cockroach:latest
```

**Step 2 — Create a Docker network:**

```bash
docker network create -d bridge roachnet
```

**Step 3 — Start 3 nodes (simulating a real cluster):**

```bash
# Node 1
docker run -d \
  --name=roach1 \
  --hostname=roach1 \
  --net=roachnet \
  -p 26257:26257 -p 8080:8080 \
  cockroachdb/cockroach:latest start \
  --insecure \
  --join=roach1,roach2,roach3

# Node 2
docker run -d \
  --name=roach2 \
  --hostname=roach2 \
  --net=roachnet \
  cockroachdb/cockroach:latest start \
  --insecure \
  --join=roach1,roach2,roach3

# Node 3
docker run -d \
  --name=roach3 \
  --hostname=roach3 \
  --net=roachnet \
  cockroachdb/cockroach:latest start \
  --insecure \
  --join=roach1,roach2,roach3
```

**Step 4 — Initialize the cluster:**

```bash
docker exec -it roach1 ./cockroach init --insecure
```

**Step 5 — Verify the cluster is running:**

```bash
docker exec -it roach1 ./cockroach node status --insecure
```

You should see 3 nodes all with `is_available: true`.

> [!TIP]
> **Tip:** For quick testing, spin up a single-node cluster:
>
> ```bash
> docker run -d --name=roach-single -p 26257:26257 -p 8080:8080 \
> cockroachdb/cockroach:latest start-single-node --insecure
> ```

# III. CockroachDB Cloud (Free Tier — No Docker Needed)

Don't want to run Docker? CockroachDB Cloud offers a **free serverless tier** — no credit card required.

1. Go to [cockroachlabs.cloud](http://cockroachlabs.cloud)
2. Sign up and create a new **Serverless** cluster
3. Download the connection string — it looks like:
   ```javascript
   postgresql://username:password@free-tier.gcp-us-central1.cockroachlabs.cloud:26257/defaultdb?sslmode=verify-full
   ```

The free tier gives you **10 GiB storage and 50M RUs/month** — more than enough to learn and experiment.

# IV. Connect with a PostgreSQL Client

CockroachDB speaks the **PostgreSQL wire protocol**, so any PostgreSQL client works out of the box.

**Using the built-in SQL shell:**

```bash
# Docker local cluster
docker exec -it roach1 ./cockroach sql --insecure

# CockroachDB Cloud
cockroach sql --url="postgresql://..."
```

**Using psql:**

```bash
psql "postgresql://root@localhost:26257/defaultdb?sslmode=disable"
```

**Using any PostgreSQL GUI** (TablePlus, DBeaver, DataGrip) — point it to `localhost:26257`, username `root`, no password (insecure mode).

# V. Basic SQL Operations

Once connected, let's create a database and run some queries.

**Create a database and table:**

```sql
CREATE DATABASE demo;
USE demo;

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name STRING NOT NULL,
    email STRING UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

**Insert some data:**

```sql
INSERT INTO users (name, email) VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');
```

**Query the data:**

```sql
SELECT * FROM users ORDER BY created_at DESC;
```

**Check range distribution (CockroachDB-specific):**

```sql
SHOW RANGES FROM TABLE users;
```

This shows you exactly how your data is distributed across nodes — something you can't do in regular PostgreSQL.

# VI. The Admin UI

CockroachDB comes with a built-in dashboard. Open your browser at:

```javascript
http://localhost:8080
```

Here you can see:

- **Node status** — which nodes are up/down
- **SQL metrics** — QPS, latency, error rates
- **Range distribution** — how data is spread across the cluster
- **Active queries** — what's currently running

This is incredibly useful for understanding your cluster's health without any external monitoring setup.

# VII. Conclusion

In just a few commands, you have a fully functional 3-node distributed SQL cluster running locally. Notice how everything behaves exactly like PostgreSQL — the same SQL syntax, the same client tools — but with distributed superpowers underneath.

In [**Part 4**](/blog/cockroachdb-transactions-serializable-isolation), we'll explore one of the most powerful aspects of CockroachDB: transactions and serializable isolation.

Thank you for reading! 😊
