# Awesome-Document-Oriented-Nosql-Database

## Top Document-Oriented NoSQL Database Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on JSON/BSON Document Stores, JSONB Relational-Document Hybrids, Multi-Model NoSQL Engines, Offline-First Sync & Embedded Document Databases*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Document-Oriented NoSQL Databases**. These systems store, index, and query semi-structured JSON, BSON, and YAML documents natively—supporting flexible schemas, nested array/object indexing, aggregation pipelines, ACID multi-document transactions, horizontal sharding, and hybrid relational/document (`JSONB`) querying.



**Examples** include MongoDB Atlas, PostgreSQL (Neon / Supabase JSONB), MySQL (PlanetScale JSON), Couchbase Capella, DataStax Astra DB (Cassandra), Amazon DynamoDB, Redis Cloud, CockroachDB, Fauna, and Google Cloud Firestore (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, truly open-source MongoDB-compatible proxies (FerretDB, DocumentDB), distributed JSON/NoSQL engines (Apache CouchDB, ArangoDB, RavenDB), JSONB-powered SQL databases (PostgreSQL, YugabyteDB), and local-first/embedded document stores (PouchDB, RxDB, SurrealDB) — ideal for backend engineers, full-stack developers, database architects, and mobile builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB](https://amazon.com)** | Fully managed serverless key-value and JSON document database delivering single-digit millisecond latency at any scale with global tables and DynamoDB Streams. | **$0.25/GB-mo** storage; **$1.25/1M** writes & **$0.25/1M** reads (On-Demand) or **$0.00065/WCU-hr** (Provisioned). | **Always Free:** 25 GB storage, 25 WCU, 25 RCU (Provisioned mode only), and 2.5M stream read requests/month. | **~$638B+ annual revenue** / ~$2.3T+ market cap (Amazon) |
| **[Google Cloud Firestore](https://google.com)** | Serverless NoSQL document database engineered for mobile and web applications with hierarchical collections, real-time listeners, and automatic offline client caching. | **$0.18/GiB-mo** storage; **$0.06/100K** reads, **$0.18/100K** writes, **$0.02/100K** deletes. | **Always Free:** 1 GiB storage, 50,000 reads/day, 20,000 writes/day, 20,000 deletes/day, 10 GiB egress/month (1 DB/project). | **~$350B+ annual revenue** / ~$2.3T+ market cap (Google / Alphabet) |
| **[MongoDB Atlas](https://mongodb.com)** | Flagship cloud document database platform storing rich BSON documents with expressive aggregation pipelines, multi-document ACID transactions, horizontal sharding, and integrated Atlas Search. | **~$8–$30/mo** (Flex tier for 5 GB) or **~$57/mo** (Dedicated M10+). | **Always Free (M0):** 512 MB storage, shared vCPU/RAM, 500 max connections, ~100 ops/sec, 10 GB/wk transfer, 1 cluster/project (pauses after 30 days inactivity). | **~$2.46B FY26 revenue** / ~$20B–$27B market cap (NASDAQ: MDB) |
| **[Supabase (Managed PostgreSQL JSONB)](https://supabase.com)** | Developer-first cloud PostgreSQL platform combining relational SQL with high-performance binary `JSONB` document storage, GIN indexing, auth, and edge functions. | **$25/mo** (Pro Plan, includes $10 compute credit, 8 GB DB, 100 GB storage). | **Always Free:** 2 active projects, 500 MB DB/project, 1 GB file storage, 50K MAUs, 5 GB egress/mo, 500K edge function invocations/mo (pauses after 7 days inactivity). | **$10.5B valuation** (Series F, June 2026) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Distributed SQL database offering PostgreSQL-compatible `JSONB` document columns, inverted indexes, and multi-region serializable ACID survivability. | **$0.18/hr** (Standard, 2 vCPUs) or **$0.60/hr** (Advanced, 4 vCPUs). | **Always Free (Basic):** 50M Request Units/mo, 10 GiB storage/mo ($15/mo credit), plus one-time $400 free trial credit. | **$5B peak valuation** (~$1.83B secondary; ~$120M–$160M est. revenue) |
| **[Redis Cloud (JSON & Query Engine)](https://redis.io)** | Managed in-memory data platform supporting native JSON document storage (`RedisJSON`), secondary indexing, and sub-millisecond document retrieval. | **$5/mo** (Essentials, 250 MB–100 GB) or **$200/mo min** (Pro, $0.014/hr+). | **Always Free:** 30 MB storage, 1 shared cloud database, best-effort SLA. | **$2B peak valuation** ($300M+ ARR) |
| **[DataStax Astra DB (Serverless Cassandra & JSON API)](https://datastax.com)** | Cloud-native, multi-region database built on Apache Cassandra featuring a MongoDB-compatible JSON Document API, vector search, and zero-ops scaling. | **$0/mo base** (Pay-as-you-go per read/write/storage unit beyond free credits). | **Always Free:** Monthly recurring credits (~20M–25M ops & tens of GB storage), up to 5 single-region serverless DBs (hibernates when credits exhaust). | **$1.6B peak valuation** (Acquired by IBM in May 2025) |
| **[Couchbase Capella](https://couchbase.com)** | Managed cloud NoSQL document database combining memory-first key-value caching, SQL++ (N1QL) declarative JSON querying, full-text/vector search, and mobile offline sync. | **$0.15/node-hr** (Basic, 1-node min) or **$0.35/node-hr** (Developer Pro, 3-node min). | **Always Free:** 1 node with ~8 GB RAM, SQL++, full-text/vector search, and App Services (remains active in perpetuity with regular use). | **~$1.3B–$1.4B valuation** (~$220M TTM revenue; taken private in 2025) |
| **[Neon (Managed PostgreSQL JSONB)](https://neon.tech)** | Serverless cloud PostgreSQL platform combining relational SQL with binary `JSONB` document storage, GIN indexing, and instant database branching. | **$0.106/CU-hr** compute + **$0.35/GB-mo** storage (Launch, $0/mo base). | **Always Free:** 100 projects, 100 CU-hours/project, 1 GB storage/project, 5 GB egress/mo (auto-suspends after 5 min inactivity). | **~$1B acquisition valuation** (Acquired by Databricks in May 2025) |
| **[PlanetScale (Managed MySQL / Vitess JSON)](https://planetscale.com)** | Cloud-native MySQL & PostgreSQL platform powered by Vitess supporting native `JSON` columns, functional indexes, non-blocking schema migrations, and horizontal sharding. | **$5/mo** (Single-node PS-5) or **$15/mo** (HA) / **$39/mo** (Vitess MySQL). | **No free tier or free trial** (legacy free hobby plan retired; minimum $5/mo entry). | **$1B valuation** (Series D, Oct 2025; ~$15M–$50M est. ARR) |
| **[Fauna](https://fauna.com)** | Serverless, globally distributed document-relational database featuring FQL querying, strict ACID consistency across regions, and native GraphQL APIs. | **Discontinued** (Managed cloud service shut down May 30, 2025). | **Discontinued** (No active free tier or trial; core tech open-sourced). | **Defunct** (Shut down May 30, 2025) |



## Open-Source GitHub Projects



- **[FerretDB](https://github.com)**  

  Truly open-source (Apache 2.0) MongoDB-compatible document database proxy that translates MongoDB wire protocol commands into SQL on top of PostgreSQL and SQLite.



- **[DocumentDB (Microsoft / Open-Source MongoDB Engine on Postgres)](https://github.com)**  

  Open-source (MIT-licensed) BSON document database engine built natively on PostgreSQL providing MongoDB-compatible CRUD, aggregation pipelines, and vector indexing.



- **[PostgreSQL (`JSONB` Engine)](https://github.com)**  

  World's most advanced open-source relational database featuring binary `JSONB` document storage, SQL/JSON path queries, and GIN/GiST indexes that rival standalone document stores.



- **[Apache CouchDB](https://github.com)**  

  Pioneering open-source JSON document database built in Erlang featuring an HTTP/REST API, MapReduce/Mango queries, multi-master replication, and seamless offline sync.



- **[ArangoDB (Community Edition)](https://github.com)**  

  Scalable open-source multi-model database natively uniting JSON document storage, graph traversals, and key-value access under a single declarative query language (AQL).



- **[SurrealDB](https://github.com)**  

  Modern, multi-model open-source cloud database written in Rust combining schemafull/schemaless documents, graph edges, and real-time WebSocket live queries.



- **[RavenDB (Community / Open Source)](https://github.com)**  

  High-performance open-source NoSQL document database written in C#/.NET featuring multi-document ACID transactions, automatic index creation, and multi-master replication.



- **[MongoDB Community Server (`mongodb/mongo`)](https://github.com)**  

  Source-available (SSPL) flagship document database featuring the WiredTiger storage engine, rich aggregation framework, replica sets, and sharded clusters.



- **[RethinkDB](https://github.com)**  

  Open-source distributed JSON document database built specifically for real-time web applications, pushing live JSON query updates directly to connected clients.



- **[OrientDB](https://github.com)**  

  Open-source multi-model NoSQL database written in Java supporting schema-less, schema-full, or schema-mixed JSON documents alongside graph relationships.



- **[PouchDB](https://github.com)**  

  Open-source in-browser JavaScript document database inspired by Apache CouchDB that stores JSON locally in IndexedDB and syncs bidirectionally when connectivity returns.



- **[RxDB](https://github.com)**  

  Fast, local-first, reactive JavaScript/TypeScript NoSQL document database for browsers, Electron, and mobile apps with pluggable replication for CouchDB, GraphQL, and PostgreSQL.



- **[Couchbase Server (Community Edition)](https://github.com)**  

  Distributed open-source NoSQL document database offering memory-first architecture, SQL++ JSON querying, and cross-datacenter replication.



- **[YugabyteDB](https://github.com)**  

  High-performance, Apache 2.0-licensed distributed SQL database supporting PostgreSQL-compatible `JSONB` documents, GIN indexes, and geo-distributed Raft replication.



- **[TiDB (PingCAP)](https://github.com)**  

  Open-source, MySQL-compatible distributed HTAP database supporting native `JSON` document columns, multi-valued indexes, and elastic horizontal scaling.



- **[Valkey / Redis with JSON Module (`valkey-io/valkey-json`)](https://github.com)**  

  Open-source high-speed in-memory key-value and JSON document store enabling atomic JSONPath reads and updates at sub-millisecond latency.



- **[LiteDB](https://github.com)**  

  Lightweight, serverless single-file embedded NoSQL document database written in C#/.NET with a MongoDB-like API and LINQ querying.



- **[TinyDB](https://github.com)**  

  Clean, lightweight, zero-dependency document-oriented database written in pure Python for small local apps, scripts, and CLI tools.



- **[LowDB](https://github.com)**  

  Simple, type-safe open-source local JSON database for Node.js, TypeScript, and browsers ideal for prototyping, CLI tools, and embedded storage.



- **[Marten (.NET Document DB on PostgreSQL)](https://github.com)**  

  Open-source .NET transactional document database and event store built on top of PostgreSQL's `JSONB` engine with rich LINQ querying.



### Additional Strong Open-Source Options



- **[Kuzzle](https://github.com)** — Open-source backend platform offering real-time pub/sub, geofencing, and JSON document storage backed by Elasticsearch and Redis.

- **[Typesense](https://github.com)** — Fast, open-source C++ JSON document search engine featuring typo-tolerant instant search and faceted filtering.

- **[Meilisearch](https://github.com)** — Lightning-fast open-source JSON document search database written in Rust with out-of-the-box relevance and hybrid vector retrieval.

- **[ejdb2](https://github.com)** — Embeddable C library implementing a fast JSON document database engine with a JQL query language and WebSocket/HTTP bindings.

- **[Nosqlclient / Compass Community (`mongodb-js/compass`)](https://github.com)** — Official open-source GUI for exploring JSON/BSON document schemas, building aggregation pipelines, and analyzing indexes.
