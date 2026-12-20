---
title: UnisonDB – Log-Native Database For AI And Edge Computing
description: Reactive, log-native database for AI agents and edge computing — delivering real-time replication over gRPC or object-store backed replication, local-first sync, and multimodal data storage.
images: ['/images/og-image.png']
layout: doc
keywords: [
  "UnisonDB",
  "unison db",
  "log-native database",
  "reactive database",
  "real-time database",
  "AI database",
  "AI agents",
  "edge AI",
  "edge computing",
  "local-first database",
  "distributed database",
  "streaming replication",
  "Go database",
  "real-time replication",
  "event-driven database",
  "multimodal data storage"
]
---

# UnisonDB – Log-Native, Real-Time Database for AI and Edge Computing

> **Replicates like a message bus. Acts like a database.**

<div style="text-align: center; margin: 2rem 0;">
  <img src="images/logo.svg" alt="UnisonDB Logo" width="300" />
</div>

## What is UnisonDB?

UnisonDB is an open-source database designed specifically for [**Edge AI**](https://www.ibm.com/think/topics/edge-ai) and [**Edge Computing**](https://en.wikipedia.org/wiki/Edge_computing).  

It is a **reactive**, [**log-native**](https://www.unisondb.io/docs/architecture/) and [**multi-model database**](https://en.wikipedia.org/wiki/Multi-model_database) built for real-time and edge-scale applications. UnisonDB combines a [**B+Tree storage engine**](https://en.wikipedia.org/wiki/B%2B_tree) with WAL-based ([**Write-Ahead Logging**](https://en.wikipedia.org/wiki/Write-ahead_logging)) replication over **gRPC** or **object-store backed replication**, enabling fan-out replication across many readers. Replicas only ever receive writes that are already on disk on the primary.


## Replication Model

Each namespace has a single write server (the primary). Read-only edge replicas and relays consume its WAL through either a live **gRPC** stream or **object-store backed replication**.

Replication ships only WAL records that are already synced to disk on the primary, so a crash of the primary never leaves a replica holding a write the primary lost. Replicas are eventually consistent and typically trail the primary by one WAL sync.

Blob-backed replication changes the fan-out model:

- The writer publishes WAL as immutable segment files plus bounded catalog metadata
- Any number of readers can poll and catch up directly from object storage
- Teams already running S3, MinIO, GCS, or Azure Blob do not need an always-on gRPC replication path for every replica

See [`cmd/examples/blobstore-minio`](https://github.com/ankur-anand/unisondb/tree/main/cmd/examples/blobstore-minio) for a local MinIO example using the same S3-compatible provider path.

## Key Features

UnisonDB brings together high-performance storage, real-time replication, and edge-native design to power AI and Edge Computing workloads.  

- **Crash-Safe Replication** – Replicas and object-store archives only receive WAL records already synced to disk on the primary, so a primary crash can never leave a replica ahead of it.
- **Streaming Replication** – WAL replication over **gRPC** or **object-store backed replication**, depending on how you want to ship WAL to replicas.  
- **Blob Fan-Out** – Publish WAL once into object storage and let any number of readers poll directly from S3, MinIO, GCS, or Azure-backed replication stores.  
- **Multi-Model Storage** – Supports [Key-Value](https://en.wikipedia.org/wiki/Key%E2%80%93value_database), [Wide-Column](https://en.wikipedia.org/wiki/Wide-column_store), and [Large Object (LOB)](https://en.wikipedia.org/wiki/Binary_large_object) data models — allowing flexible schema design for AI agents and edge systems.  
- **Durable & Fast** – Backed by a high-performance B+Tree storage engine with WAL-based durability for consistent and crash-safe writes.  
- **Edge-First Architecture** – Purpose-built for Edge Computing and local-first applications, ensuring near-device computation and reduced cloud dependency.  
- **Namespace Isolation** – Designed for multi-tenant environments, each namespace operates as an isolated database with independent replication streams and data consistency guarantees.


<section class="architecture-section">
  <h2>Architecture Highlights</h2>

UnisonDB’s architecture is built around a log-native core that unifies storage, streaming, and synchronization — eliminating the need for external message buses or CDC pipelines. 

</section>

<img src="images/unisondb_overview.png"  alt="UnisonDB Architecture Overview" />


UnisonDB is designed to push intelligence and data closer to where it’s needed — enabling real-time AI and analytics at the edge without sacrificing consistency or durability.

## Multi-Tenancy Architecture

UnisonDB is designed from the ground up for multi-tenant environments, where multiple teams, applications, or organizations can share the same infrastructure while maintaining strict data isolation and replication control.

Each tenant is represented by a **namespace** — an isolated logical database that includes:

- Its own Write-Ahead Log (WAL)  
- A dedicated MemTable (in-memory write buffer)  
- A persistent B+Tree storage tree  
- An independent replication stream  

This design allows a single UnisonDB instance to host hundreds of tenants efficiently, without resource contention or operational complexity.

<img src="images/unisondb_overview_namespace.png" alt="UnisonDB Multi-Tenancy Overview" width="800" />

### Key Advantages of UnisonDB’s Multi-Tenant Design

- **Complete Data Isolation** – Each namespace is a fully independent database, ensuring strong security and fault isolation across tenants.  
- **Selective Replication** – Tenants can choose which namespaces replicate to which edge nodes or hubs — perfect for geographically distributed workloads.  
- **Scalable Management** – Run many tenants within a single UnisonDB process, simplifying configuration, monitoring, and updates.  
- **Edge-Aware Deployment** – Deploy specific namespaces to particular regions or edge clusters, co-locating data with the AI agents or applications that need it.  

## Data Model

UnisonDB’s multi-model architecture lets you design data the way your application thinks.
Within a single instance, you can mix Key-Value, Wide-Column, and Large Object (LOB) storage models — all backed by the same WAL and B+Tree engine — without managing multiple systems.

* [**Key-Value**](https://en.wikipedia.org/wiki/Key%E2%80%93value_database): Stores and retrieves data by a single unique key — simple, fast, and ideal for lookups.
<img src="images/kv.png"  alt="kv model"  />
* [**Wide-Column**](https://en.wikipedia.org/wiki/Wide-column_store): Organizes data into rows with multiple named columns — great for structured, evolving entities.
<img src="images/wide_column.png"  alt="Wide Column model" />
* **Large Object (LOB)**: Manages large binary or text data in chunks — perfect for files, media, or backups.
<img src="images/chunk_kv.png"  alt="lob model" />

## Use Cases

UnisonDB is built for distributed edge-first architectures systems where data and computation must live close together — reducing network hops, minimizing latency, and enabling real-time responsiveness at scale.

By co-locating data with the services that use it, UnisonDB removes the traditional boundary between the database and the application layer.
Applications can react to local changes instantly, while UnisonDB’s WAL-based replication ensures eventual consistency across all replicas globally.

#### Edge AI Inference with Centralized State

Store user profiles, feature vectors, and model inputs in UnisonDB at a central or regional hub, then replicate that state out to edge nodes. Edge services perform inference locally against this replicated data, delivering low-latency responses without repeatedly calling back to the core database.

#### AI Agents with Shared, Ordered State

Use UnisonDB as the source of truth for AI agents operating across regions.  
Agents read from edge replicas that mirror a centrally written log, ensuring a consistent, ordered stream of events and decisions across the fleet.

#### Real-Time Feature and Policy Distribution for Edge AI

Maintain global models, risk scores, and policy rules centrally, then stream updates to all edge locations through UnisonDB’s WAL-based replication.  
Each edge node stays synchronized with the latest AI configurations and thresholds, enabling immediate, deterministic behavior changes close to users.

#### Event-Driven Microservices

Use UnisonDB as a reactive state store that behaves like both a database and a message bus. Services can subscribe to change streams to react instantly to updates without an external queue.

#### Globally Synced Cache

Deploy UnisonDB near your application servers as a fast, persistent local cache. Unlike Redis or Memcached, UnisonDB provides WAL-backed durability and asynchronous replication, ensuring that cached state can survive restarts and sync globally.

#### Real-Time Personalization

Keep user context and recommendation data local to the edge where requests occur. Updates replicate asynchronously to regional hubs — enabling fast, context-aware responses without waiting for a central database.

#### Multi-Region Replication

Replicate data across geographic regions with configurable consistency.

#### Real-Time Analytics at the Edge

Perform in-situ aggregation, filtering, and anomaly detection close to where data is produced. UnisonDB’s WAL-based replication lets you stream computed insights upward to central clusters without heavy data movement.

> In essence: UnisonDB is ideal for systems that demand reactivity, locality, and reliability — anywhere you need your data and compute to move together instead of apart.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/ankur-anand/unisondb
cd unisondb

# Build (CGO is required for LMDB)
CGO_ENABLED=1 go build -o unisondb ./cmd/unisondb

# Run in server mode (primary)
# See the Getting Started guide for a config.toml
./unisondb server --config config.toml

# Use the HTTP API
curl -X PUT http://localhost:4000/api/v1/default/kv/mykey \
  -H "Content-Type: application/json" \
  -d '{"value":"bXl2YWx1ZQ=="}'
```

## Learn More

- [Start with the Quick Install Guide](/docs/getting-started/) - Installation, configuration, and quick start
- [Explore UnisonDB’s Internal Architecture](/docs/architecture/) - Deep dive into UnisonDB internals
- [Browse the HTTP API Reference](/docs/api/http-api/) - REST API reference with examples
- [Use Cases and Examples](/docs/examples/) - Various Use Case Examples

## Community & Support

- GitHub: [github.com/ankur-anand/unisondb](https://github.com/ankur-anand/unisondb)
- Issues: [Report bugs or request features](https://github.com/ankur-anand/unisondb/issues)
- Discussions: [Join the conversation](https://github.com/ankur-anand/unisondb/discussions)

## License

UnisonDB is released under the Apache 2.0 License.
