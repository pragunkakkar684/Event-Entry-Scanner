# 20 — Performance & Optimizations

The system is configured to support high-throughput ticket scanning at large-scale venues, targeting sub-100ms verification response times over local area networks (LAN).

---

## ⚡ Performance Optimizations

```
   [Browser Captures Scan]
              │
          (LAN WiFi)
              │
              ▼
    [Gunicorn Thread Pool]
  (Bypasses SQL, checks cache)
              │
              ▼
     [MongoDB Connection]
      (5ms Query Lookup)
              │
              ▼
   [Atomic Write Operation]
(Unique Index prevents duplicates)
```

### **1. Lightweight Data Access (SQL Bypass)**
- **Relational Overhead:** Traditional SQL databases require migration logging, lock management, and ACID transaction checks that add overhead.
- **Dynamic ODM:** Using a dummy database engine bypasses the Django SQL middleware, routing queries directly through the MongoEngine ODM.

### **2. Pre-warmed Connection Pools**
- **Sizing:** The database connection pool is pre-warmed on start to avoid connection setup delays during peak times:
  - **`minPoolSize=10`:** Keeps 10 sockets open to handle requests immediately.
  - **`maxPoolSize=50`:** Restricts the database connection limit, protecting the database host from resource exhaustion.

### **3. Optimized Indexes**
- **Query Optimization:** Database indexes are created on high-frequency search fields, keeping collection scans to a minimum:
  - **`users` Collection:** Indexed on `username`.
  - **`attendees` Collection:** Compound index on `["event_name", "delegate_id"]` and single indexes on `delegate_id` and `event_name`.
  - **`scan_records` Collection:** Indexed on `delegate_id`, `event_name`, and `scanned_at`.

---

## 🚀 Stress Testing with Apache Bench

Administrators can simulate load on the system using Apache Bench (ab). The commands below simulate 100 concurrent scanners checking in 1,000 attendees:

```bash
# Verify the backend verify API under high load
ab -n 1000 -c 100 -H "Authorization: Bearer <access_token>" \
   https://localhost:8000/api/scanning/verify/
```

### **Expected Local Host Performance Metrics:**
- **Response Rates:** 200 to 500 requests per second.
- **Round-Trip Latency:** 5ms to 20ms.
- **Error Rates:** 0% (excluding expected duplicate warnings).
- **CPU Scaling:** Gunicorn distributes request loads evenly across CPU cores.
