# 13 — DevOps & Operations

This document outlines standard administration, system monitoring, and health-check workflows for operating the system during live events.

---

## 🔍 System Status Checks

To verify that the application services are running on the host machine, you can search the active process list:

```bash
# Search for active python servers, gunicorn processes, or node servers
ps aux | grep -E "runserver|node server|gunicorn" | grep -v grep
```

---

## 📊 Database Health Checks

To monitor database performance and active connections during check-in windows, run these commands on the MongoDB host:

### **1. Connection Pool Checks**
```bash
# Query the number of active and available connections in the pool
mongosh qr_scanner_prod --eval "db.serverStatus().connections"
```
**Expected Production Metrics:**
- **Active Connections:** Under 20 during typical usage.
- **Available Connections:** Should match the database limits (usually 800+).

### **2. Collection Counts**
```bash
# Count the total number of scan records in the database
mongosh qr_scanner_prod --eval "db.scan_records.countDocuments()"

# Count the total number of registered attendees
mongosh qr_scanner_prod --eval "db.attendees.countDocuments()"
```

---

## 📄 Logs Analysis

### **1. Gunicorn Console Output (Production Backend)**
Production API logs are routed to the terminal console:
```text
[gunicorn] [2026-07-06 16:40:02 +0530] [12345] [INFO] Booting worker with pid: 12346
  [gunicorn] 192.168.1.15 - - [06/Jul/2026:16:40:15 +0530] "POST /api/scanning/verify/ HTTP/1.1" 200 120
  [gunicorn] 192.168.1.18 - - [06/Jul/2026:16:40:17 +0530] "POST /api/scanning/verify/ HTTP/1.1" 400 45
```
- **`200` Success Codes:** Represents valid QR code check-ins.
- **`400` Bad Request Codes:** Represents duplicate scans, invalid QR formats, or inactive events.

### **2. Frontend Next.js Output**
```text
  [frontend] > Ready on https://localhost:3001
  [frontend] > Network: https://192.168.1.7:3001
  [frontend]  ▲ Next.js 16.1.6 (client-side compilation active)
```

---

## 💾 Database Backup & Disaster Recovery

Since the local database contains all event check-in records, backups should be taken periodically during the event:

### **1. Database Dump (Backup)**
```bash
# Export the database to a backup archive
mongodump --db=qr_scanner_prod --out=/opt/backups/scanner_backup_$(date +%F_%R)
```

### **2. Database Restore (Disaster Recovery)**
In the event of database corruption or hardware failure:
1. Re-install MongoDB on the host machine.
2. Restore the latest backup archive:
   ```bash
   mongorestore --db=qr_scanner_prod /opt/backups/scanner_backup_2026-07-06_16:40/qr_scanner_prod/
   ```
3. Restart the backend and frontend application servers.
