<p align="center">
  <img src="assets/banner.svg" alt="Awesome Document-Oriented NoSQL Databases Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Document-Oriented-Nosql-Database/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Document-Oriented-Nosql-Database?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Document-Oriented-Nosql-Database/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Document-Oriented-Nosql-Database?style=flat-square&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📄 Awesome Document-Oriented NoSQL Databases

> **Curated Directory of Cloud SaaS Document Databases & Open-Source JSON/BSON NoSQL Engines**  
> *Focused on JSON/BSON Document Stores, PostgreSQL/MySQL `JSONB` Hybrids, Multi-Model NoSQL Engines, Offline-First Sync & Embedded Document Databases*  
> **Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Document-Oriented NoSQL Databases**. These systems store, index, and query semi-structured **JSON**, **BSON**, and **YAML** documents natively—supporting flexible schemas, nested array/object indexing, aggregation pipelines, ACID multi-document transactions, horizontal sharding, and hybrid relational/document (`JSONB`) querying.

Whether you are a backend engineer, full-stack developer, database architect, or mobile builder, this guide helps you compare **managed cloud document databases** (pricing, free tier limits, company scale) and **self-hosted open-source NoSQL engines** (ranked by GitHub_Stars).

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global **Document-Oriented NoSQL Database** market is estimated at **$10B–$15B+ in 2026** (within the broader ~$20B+ NoSQL market), growing at over 20% CAGR driven by AI/vector workloads, serverless architectures, and JSON-native web/mobile applications. The sector is **moderately concentrated at the top**—dominated by hyperscalers (AWS DynamoDB, Google Firestore) and MongoDB Atlas—while **fragmented across specialized niches** such as `JSONB` relational hybrids (Supabase, Neon), distributed SQL (CockroachDB, TiDB), and local-first/embedded engines (RxDB, PouchDB, LiteDB).

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Open-source, MySQL-compatible distributed HTAP database supporting native `JSON` document columns, multi-valued indexes, and elastic horizontal scaling.

- **[SurrealDB (`surrealdb/surrealdb`)](https://github.com/surrealdb/surrealdb)** [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Modern, multi-model open-source cloud database written in Rust combining schemafull/schemaless documents, graph edges, and real-time WebSocket live queries.

- **[MongoDB Community Server (`mongodb/mongo`)](https://github.com/mongodb/mongo)** [![GitHub_Stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers)  
  Source-available (SSPL) flagship document database featuring the WiredTiger storage engine, rich aggregation framework, replica sets, and sharded clusters.

- **[RethinkDB (`rethinkdb/rethinkdb`)](https://github.com/rethinkdb/rethinkdb)** [![GitHub_Stars](https://img.shields.io/github/stars/rethinkdb/rethinkdb?style=social&color=white)](https://github.com/rethinkdb/rethinkdb/stargazers)  
  Open-source distributed JSON document database built specifically for real-time web applications, pushing live JSON query updates directly to connected clients.

- **[RxDB (`pubkey/rxdb`)](https://github.com/pubkey/rxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers)  
  Fast, local-first, reactive JavaScript/TypeScript NoSQL document database for browsers, Electron, and mobile apps with pluggable replication for CouchDB, GraphQL, and PostgreSQL.

- **[PostgreSQL (`postgres/postgres`)](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  World's most advanced open-source relational database featuring binary `JSONB` document storage, SQL/JSON path queries, and GIN/GiST indexes that rival standalone document stores.

- **[LowDB (`typicode/lowdb`)](https://github.com/typicode/lowdb)** [![GitHub_Stars](https://img.shields.io/github/stars/typicode/lowdb?style=social&color=white)](https://github.com/typicode/lowdb/stargazers)  
  Simple, type-safe open-source local JSON database for Node.js, TypeScript, and browsers ideal for prototyping, CLI tools, and embedded storage.

- **[PouchDB (`pouchdb/pouchdb`)](https://github.com/pouchdb/pouchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white)](https://github.com/pouchdb/pouchdb/stargazers)  
  Open-source in-browser JavaScript document database inspired by Apache CouchDB that stores JSON locally in IndexedDB and syncs bidirectionally when connectivity returns.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  High-performance, low-latency C++ NoSQL database compatible with Apache Cassandra and Amazon DynamoDB APIs (Alternator) for high-throughput document and key-value workloads.

- **[ArangoDB (`arangodb/arangodb`)](https://github.com/arangodb/arangodb)** [![GitHub_Stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers)  
  Scalable open-source multi-model database natively uniting JSON document storage, graph traversals, and key-value access under a single declarative query language (AQL).

- **[WatermelonDB (`Nozbe/WatermelonDB`)](https://github.com/Nozbe/WatermelonDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Nozbe/WatermelonDB?style=social&color=white)](https://github.com/Nozbe/WatermelonDB/stargazers)  
  Reactive, lazy-loaded local-first database framework for React and React Native apps built on SQLite with offline sync capabilities.

- **[FerretDB (`ferretdb/FerretDB`)](https://github.com/ferretdb/FerretDB)** [![GitHub_Stars](https://img.shields.io/github/stars/ferretdb/FerretDB?style=social&color=white)](https://github.com/ferretdb/FerretDB/stargazers)  
  Truly open-source (Apache 2.0) MongoDB-compatible document database proxy that translates MongoDB wire protocol commands into SQL on top of PostgreSQL and SQLite.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance, Apache 2.0-licensed distributed SQL database supporting PostgreSQL-compatible `JSONB` documents, GIN indexes, and geo-distributed Raft replication.

- **[LiteDB (`litedb-org/LiteDB`)](https://github.com/litedb-org/LiteDB)** [![GitHub_Stars](https://img.shields.io/github/stars/litedb-org/LiteDB?style=social&color=white)](https://github.com/litedb-org/LiteDB/stargazers)  
  Lightweight, serverless single-file embedded NoSQL document database written in C#/.NET with a MongoDB-like API and LINQ querying.

- **[Apache CouchDB (`apache/couchdb`)](https://github.com/apache/couchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  Pioneering open-source JSON document database built in Erlang featuring an HTTP/REST API, MapReduce/Mango queries, multi-master replication, and seamless offline sync.

- **[OrientDB (`orientechnologies/orientdb`)](https://github.com/orientechnologies/orientdb)** [![GitHub_Stars](https://img.shields.io/github/stars/orientechnologies/orientdb?style=social&color=white)](https://github.com/orientechnologies/orientdb/stargazers)  
  Open-source multi-model NoSQL database written in Java supporting schema-less, schema-full, or schema-mixed JSON documents alongside graph relationships.

- **[RavenDB (`ravendb/ravendb`)](https://github.com/ravendb/ravendb)** [![GitHub_Stars](https://img.shields.io/github/stars/ravendb/ravendb?style=social&color=white)](https://github.com/ravendb/ravendb/stargazers)  
  High-performance open-source NoSQL document database written in C#/.NET featuring multi-document ACID transactions, automatic index creation, and multi-master replication.

- **[DocumentDB (`microsoft/documentdb`)](https://github.com/microsoft/documentdb)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/documentdb?style=social&color=white)](https://github.com/microsoft/documentdb/stargazers)  
  Open-source (MIT-licensed) BSON document database engine built natively on PostgreSQL providing MongoDB-compatible CRUD, aggregation pipelines, and vector indexing.

- **[Marten (`JasperFx/marten`)](https://github.com/JasperFx/marten)** [![GitHub_Stars](https://img.shields.io/github/stars/JasperFx/marten?style=social&color=white)](https://github.com/JasperFx/marten/stargazers)  
  Open-source .NET transactional document database and event store built on top of PostgreSQL's `JSONB` engine with rich LINQ querying.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Document-Oriented-Nosql-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Document-Oriented-Nosql-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Document-Oriented NoSQL Databases**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new databases
- 📢 **Share** it with your team, friends, and the developer community

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-%E2%98%95%20Buy%20me%20a%20coffee-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white" alt="Sponsor on GitHub" /></a>

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Document-Oriented-Nosql-Database&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Document-Oriented-Nosql-Database_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Document-Oriented-Nosql-Database_growth.svg">
  </picture>
</a>
