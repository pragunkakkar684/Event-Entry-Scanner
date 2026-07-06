# 21 — Scalability Architecture

This document describes options and configurations for scaling the system to support massive events with 50,000+ attendees.

---

## 📈 Scaled Architecture Overview

```
                          [Multiple Clients]
                                  │
                                  ▼
                          [Load Balancer]
                     (Nginx / Round-Robin SSL)
                                  │
          ┌───────────────────────┼───────────────────────┐
          ▼                       ▼                       ▼
   [Server Node 1]         [Server Node 2]         [Server Node 3]
  (Django/Gunicorn)       (Django/Gunicorn)       (Django/Gunicorn)
          │                       │                       │
          └───────────────────────┼───────────────────────┘
                                  ▼
                          [Redis Cache Cluster]
                       (Caches Attendee Records)
                                  │
                                  ▼
                        [MongoDB Replica Set]
                       (Primary & Secondary)
```

For large deployments, the single-host server model should be expanded into a load-balanced cluster with dedicated caching and database replication.

---

## ⚖️ Load Balancing Backend Nodes

For high-volume deployments, incoming requests can be distributed across multiple backend application servers using an Nginx load balancer:

- **Topology:** Configured as a reverse proxy using round-robin distribution to route traffic to the backend nodes.
- **SSL Termination:** Nginx handles SSL negotiation, reducing the cryptographic processing load on the backend application nodes.
- **Upstream Configuration Example:**
  ```nginx
  upstream backend_nodes {
      server 192.168.1.10:8000;
      server 192.168.1.11:8000;
      server 192.168.1.12:8000;
  }
  ```

---

## 🚀 Memory Caching with Redis

Database read volumes can be reduced by caching attendee profile records in a Redis cache cluster:

- **Workflow:** When a QR code is verified, the system checks Redis before querying MongoDB.
  - **Cache Hit:** The system processes the check-in immediately, avoiding a database read.
  - **Cache Miss:** The system queries MongoDB and caches the retrieved profile in Redis.
- **Cache Eviction:** Cache records use a 12-hour expiration matching the event check-in window.

---

## 💾 MongoDB Replica Sets & Sharding

To prevent database write bottlenecks during large check-in windows, MongoDB can be scaled horizontally:

- **Replica Sets:** Deploy a primary node to handle write operations, with secondary nodes replication data to handle read requests (such as admin dashboard queries).
- **Sharding Configuration:** Distribute the `scan_records` collection across multiple physical database shards.
- **Shard Key:** The collection should be sharded using the `delegate_id` field to distribute write operations evenly across the cluster.
