# Awesome-Document-Oriented-Nosql-Database

# Top Document-Oriented NoSQL Database Ecosystem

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

- **[MongoDB Atlas](https://mongodb.com)**  
  Flagship cloud document database platform storing rich BSON documents with expressive aggregation pipelines, multi-document ACID transactions, horizontal sharding, and integrated Atlas Search.

- **[Neon & Supabase (Managed PostgreSQL JSONB)](https://neon.tech)**  
  Serverless and developer-first cloud PostgreSQL platforms combining relational SQL with high-performance binary `JSONB` document storage, GIN indexing, and instant branching.

- **[PlanetScale (Managed MySQL / Vitess JSON)](https://planetscale.com)**  
  Cloud-native MySQL platform powered by Vitess supporting native `JSON` columns, functional indexes, non-blocking schema migrations, and horizontal sharding.

- **[Couchbase Capella](https://couchbase.com)**  
  Managed cloud NoSQL document database combining memory-first key-value caching, SQL++ (N1QL) declarative JSON querying, full-text/vector search, and mobile offline sync.

- **[DataStax Astra DB (Serverless Cassandra & JSON API)](https://datastax.com)**  
  Cloud-native, multi-region database built on Apache Cassandra featuring a MongoDB-compatible JSON Document API, vector search, and zero-ops scaling.

- **[Amazon DynamoDB](https://amazon.com)**  
  Fully managed serverless key-value and JSON document database delivering single-digit millisecond latency at any scale with global tables and DynamoDB Streams.

- **[Redis Cloud (JSON & Query Engine)](https://redis.io)**  
  Managed in-memory data platform supporting native JSON document storage (`RedisJSON`), secondary indexing, and sub-millisecond document retrieval.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Distributed SQL database offering PostgreSQL-compatible `JSONB` document columns, inverted indexes, and multi-region serializable ACID survivability.

- **[Fauna](https://fauna.com)**  
  Serverless, globally distributed document-relational database featuring FQL querying, strict ACID consistency across regions, and native GraphQL APIs.

- **[Google Cloud Firestore](https://google.com)**  
  Serverless NoSQL document database engineered for mobile and web applications with hierarchical collections, real-time listeners, and automatic offline client caching.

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
