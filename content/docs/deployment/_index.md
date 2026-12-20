---
title: "UnisonDB Deployment Topologies"
weight: 3
bookCollapseSection: false
images: ["/images/deployment_topologies.png"]
description: "Learn how to deploy UnisonDB — a log-native, real-time database for AI and Edge Computing — across single-server, primary-replica, hub-and-spoke, multi-hop, and hybrid topologies for distributed systems."
keywords: ["UnisonDB deployment", "Edge Computing database", "real-time replication", "distributed database", "primary replica topology", "hub and spoke architecture", "multi-hop replication", "edge AI data sync", "UnisonDB replica", "UnisonDB server"]
linkTitle: "Deployment Topologies"
---

# Deployment Topologies

> Scalable, resilient, and edge-ready — UnisonDB adapts to your deployment architecture.

<img src="/images/deployment_topologies.svg" alt="UnisonDB Deployment Topologies" style="max-width: 100%; height: auto;" />

Design your own [**data mesh**](https://en.wikipedia.org/wiki/Data_mesh) with UnisonDB’s log-native architecture.
Replicate, stream, and sync data effortlessly across edge and cloud environments.

---

## Overview

UnisonDB runs as one binary with three modes, chosen by subcommand:

- **`unisondb server`** – The primary for its namespaces. Accepts writes, serves reads, and streams its WAL to downstream nodes over gRPC.
- **`unisondb relay`** – Read-only. Replicates from an upstream and also serves downstream nodes over gRPC, for multi-hop trees.
- **`unisondb replica`** – Read-only leaf. Replicates from an upstream and serves local reads; it runs no gRPC server.

### Core Components
- **HTTP API** (`http_port`, default `4000`) – Reads and writes; health at `/healthz` and `/readyz`, metrics at `/metrics`
- **gRPC replication** (`[grpc_config]`, default port `4001`) – WAL streaming to relays and replicas. Only records already synced to disk on the primary are shipped
- **Watch API** (`[notifier_config.<namespace>]`) – ZeroMQ change notifications for local apps. Binds to `localhost` only and needs a build with `-tags zeromq`
- **Object-store replication** (`[blob_store_streaming]`) – Optionally publish the WAL to S3, GCS or Azure Blob for replicas to poll

Every node lists the namespaces it holds in `[storage_config] namespaces`, and a replica's `segment_size` must match its upstream's.

---

## 1. Single Server

Simplest deployment for development, testing, or small standalone applications.

```
┌──────────────────────────┐
│   UnisonDB Server        │
│  (Server Mode)           │
│                          │
│   • HTTP API :4000       │
│   • gRPC API :4001       │
│   • Watch API :5555      │
│                          │
│   Capabilities:          │
│   * Reads & Writes       │
│   * Local watch events   │
│   * No replication       │
│   * No high availability │
└──────────────────────────┘
```

### Configuration

**Server config** (`server.toml`):
```toml
http_port = 4000

[grpc_config]
port = 4001
allow_insecure = true   # development only; use TLS certificates in production

[storage_config]
base_dir = "./data"
namespaces = ["default"]
segment_size = "16MB"
wal_fsync_interval = "1s"

# Watch API for local apps (requires a build with -tags zeromq)
[notifier_config.default]
bind_port = 5555
high_water_mark = 10000
```

```bash
./unisondb server --config server.toml
```

### Monitoring

```bash
# Liveness and readiness
curl http://localhost:4000/healthz
curl http://localhost:4000/readyz

# Per-namespace statistics
curl http://localhost:4000/api/v1/default/stats

# Prometheus metrics
curl http://localhost:4000/metrics
```

---

## 2. Server + Read Replicas

The primary handles writes; replicas provide read scalability and geographic distribution.

```
       ┌─────────────────────┐
       │   Primary Server    │  (Server Mode)
       │   US-East           │
       │   • Writes          │
       │   • Reads           │
       └──────────┬──────────┘
                  │ gRPC replication (TLS)
         ┌────────┼────────┬────────┐
         ↓        ↓        ↓        ↓
    ┌────────┐┌────────┐┌────────┐┌────────┐
    │Replica ││Replica ││Replica ││Replica │
    │US-West ││Europe  ││Asia    ││Canada  │
    │        ││        ││        ││        │
    │Read-   ││Read-   ││Read-   ││Read-   │
    │only    ││only    ││only    ││only    │
    └────────┘└────────┘└────────┘└────────┘
```

### Configuration

**Primary server** (`primary.toml`):
```toml
http_port = 4000

[grpc_config]
port = 4001
cert_path = "/etc/unisondb/tls/server.crt"
key_path = "/etc/unisondb/tls/server.key"
ca_path = "/etc/unisondb/tls/ca.crt"

[storage_config]
base_dir = "/data/unisondb"
namespaces = ["default"]
segment_size = "16MB"

[notifier_config.default]
bind_port = 5555
high_water_mark = 10000
```

**Replica** (`replica-us-west.toml`):
```toml
http_port = 4000

[storage_config]
base_dir = "/data/unisondb"
namespaces = ["default"]
segment_size = "16MB"   # must match the upstream

[relayer_config.primary]
namespaces = ["default"]
upstream_address = "primary.us-east.example.com:4001"
cert_path = "/etc/unisondb/tls/client.crt"
key_path = "/etc/unisondb/tls/client.key"
ca_path = "/etc/unisondb/tls/ca.crt"

# Replicas can also publish local watch events
[notifier_config.default]
bind_port = 5555
high_water_mark = 10000
```

```bash
./unisondb server --config primary.toml           # US-East
./unisondb replica --config replica-us-west.toml  # each replica
```

---

## 3. Hub-and-Spoke (Edge Computing)

Central hub replicates to many edge nodes, each serving local applications.

```
                 ┌──────────────────┐
                 │   Central Hub    │  (Server Mode)
                 │   (Cloud/DC)     │
                 │   • All writes   │
                 └────────┬─────────┘
                          │ gRPC replication
         ┌────────────────┼────────────────┐
         ↓                ↓                ↓
    ┌─────────┐      ┌─────────┐      ┌─────────┐
    │ Edge 1  │      │ Edge 2  │      │ Edge 3  │  (Replicas)
    │ Store A │      │ Store B │      │ Store C │
    └────┬────┘      └────┬────┘      └────┬────┘
         │ Watch API      │ Watch API      │ Watch API
         ↓                ↓                ↓
    ┌─────────┐      ┌─────────┐      ┌─────────┐
    │ POS     │      │ POS     │      │ POS     │  Local apps
    │ Inv Mgmt│      │ Inv Mgmt│      │ Inv Mgmt│  (subscribers)
    │ Display │      │ Display │      │ Display │
    └─────────┘      └─────────┘      └─────────┘
```

### Configuration

**Hub (central server)**:
```toml
http_port = 4000

[grpc_config]
port = 4001
cert_path = "/etc/unisondb/tls/server.crt"
key_path = "/etc/unisondb/tls/server.key"
ca_path = "/etc/unisondb/tls/ca.crt"

[storage_config]
base_dir = "/data/unisondb"
# Different namespaces for different data types
namespaces = ["inventory", "orders", "analytics"]
segment_size = "16MB"
```

**Edge replica** (`edge-store-001.toml`):
```toml
listen_ip = "127.0.0.1"   # HTTP API for local apps only
http_port = 4000

[storage_config]
base_dir = "/data/unisondb"
namespaces = ["inventory", "orders"]   # only the namespaces this store needs
segment_size = "16MB"                  # must match the hub

[relayer_config.hub]
namespaces = ["inventory", "orders"]
upstream_address = "hub.central.example.com:4001"
cert_path = "/etc/unisondb/tls/client.crt"
key_path = "/etc/unisondb/tls/client.key"
ca_path = "/etc/unisondb/tls/ca.crt"

# Local watch events, one port per namespace
[notifier_config.inventory]
bind_port = 5555
high_water_mark = 5000

[notifier_config.orders]
bind_port = 5556
high_water_mark = 5000
```

A replica that loses its connection resumes from its last applied LSN when it reconnects.

---

## 4. Multi-Hop Relay (Deep Edge)

Hierarchical replication for deep edge deployments or bandwidth-constrained networks.

```
         ┌──────────────┐
         │   Primary    │  (Server Mode - Cloud)
         │   (Cloud)    │
         └──────┬───────┘
                │ gRPC
                ↓
         ┌──────────────┐
         │  Tier 1      │  (Replica - Regional DC)
         │  Regional    │
         └──────┬───────┘
                │ gRPC
        ┌───────┴────────┐
        ↓                ↓
   ┌─────────┐      ┌─────────┐
   │ Tier 2  │      │ Tier 2  │  (Replica - Edge Cluster)
   │ West    │      │ East    │
   └────┬────┘      └────┬────┘
        │                │
    ┌───┴───┐        ┌───┴───┐
    ↓       ↓        ↓       ↓
  Tier 3  Tier 3   Tier 3  Tier 3  (Replica - Leaf Nodes)
  Store1  Store2   Store3  Store4
    ↓       ↓        ↓       ↓
  Local   Local    Local   Local
  Apps    Apps     Apps    Apps
```

### Configuration

Middle tiers run `unisondb relay`: they replicate from upstream and serve downstream nodes over gRPC. Leaf nodes run `unisondb replica`.

**Tier 1 (regional relay)** – `./unisondb relay --config tier1.toml`:
```toml
http_port = 4000

[grpc_config]   # serves Tier 2
port = 4001
cert_path = "/etc/unisondb/tls/server.crt"
key_path = "/etc/unisondb/tls/server.key"
ca_path = "/etc/unisondb/tls/ca.crt"

[storage_config]
base_dir = "/data/unisondb"
namespaces = ["default"]
segment_size = "16MB"

[relayer_config.primary]
namespaces = ["default"]
upstream_address = "primary.cloud.example.com:4001"
cert_path = "/etc/unisondb/tls/client.crt"
key_path = "/etc/unisondb/tls/client.key"
ca_path = "/etc/unisondb/tls/ca.crt"
```

**Tier 2 (edge cluster relay)** – `./unisondb relay --config tier2.toml`: the same as Tier 1, with `upstream_address = "tier1-regional.example.com:4001"`.

**Tier 3 (leaf replica)** – `./unisondb replica --config tier3.toml`:
```toml
listen_ip = "127.0.0.1"
http_port = 4000

[storage_config]
base_dir = "/data/unisondb"
namespaces = ["default"]
segment_size = "16MB"

[relayer_config.tier2]
namespaces = ["default"]
upstream_address = "tier2-west.example.com:4001"
cert_path = "/etc/unisondb/tls/client.crt"
key_path = "/etc/unisondb/tls/client.key"
ca_path = "/etc/unisondb/tls/ca.crt"

[notifier_config.default]
bind_port = 5555
```

---

## 5. Hybrid: Replication + Local Events

Combines durable replication with local event-driven applications.

```
┌───────────────────────────────────┐
│        Primary Server             │
│        (Server Mode)              │
│                                   │
│   ┌───────────────────┐           │
│   │   Storage Engine  │           │
│   └─────────┬─────────┘           │
│             │                     │
│     ┌───────┴────────┐            │
│     ↓                ↓            │
│  [gRPC]          [Watch API]      │
│  :4001           :5555            │
└────┬──────────────────┬───────────┘
     │                  │
     │                  └──────┐
     ↓                         ↓
┌─────────┐            ┌─────────────┐
│ Remote  │            │ Local Apps  │
│Replicas │            │             │
└─────────┘            │ • Cache     │
                       │ • Analytics │
                       │ • Audit Log │
                       │ • Dashboard │
                       └─────────────┘
```

### Configuration

**Primary with both channels**:
```toml
http_port = 4000

# gRPC replication for remote relays and replicas
[grpc_config]
port = 4001
cert_path = "/etc/unisondb/tls/server.crt"
key_path = "/etc/unisondb/tls/server.key"
ca_path = "/etc/unisondb/tls/ca.crt"

[storage_config]
base_dir = "/data/unisondb"
namespaces = ["users", "sessions", "metrics"]
segment_size = "16MB"

# Watch API for local applications, one port per namespace
[notifier_config.users]
bind_port = 5555
high_water_mark = 10000

[notifier_config.sessions]
bind_port = 5556
high_water_mark = 20000  # high-frequency updates

[notifier_config.metrics]
bind_port = 5557
high_water_mark = 50000
```

---

**Watch API security:**
- The Watch API always binds to `localhost`, so only processes on the same host can subscribe.
- It is best-effort: events can be dropped if a subscriber falls behind. Use gRPC replication when every change must be delivered.

---

## Next Steps

- [Configuration Reference](../getting-started/configurations/) - Detailed config options
- [HTTP API](../api/http-api/) - API documentation
- [Architecture Overview](../architecture/) - Architecture Overview

