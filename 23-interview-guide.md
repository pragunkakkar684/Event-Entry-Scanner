# 23 — Interview Preparation Guide

This guide compiles common interview questions, design trade-offs, and technical rationale for engineers maintaining the system.

---

## ❓ Common Technical Questions & Answers

### **Q1: Why choose MongoDB and MongoEngine over relational databases (like PostgreSQL) for this system?**
- **Answer:** Event check-ins do not require complex relational queries or multi-table joins. They are simple key-value lookups (`delegate_id`) and writes. MongoDB's BSON structure offers faster write performance for this access pattern. Additionally, skipping Django's standard SQL engine allows bypassing relational database migration overhead.

### **Q2: How does the application guarantee zero duplicate scans under high concurrency?**
- **Answer:** Duplicate check validation is handled at the database level using a unique index on `qr_fingerprint` in the `scan_records` collection.
- **Workflow:** When a scan is verified, the system attempts to save a new `ScanRecord` where `qr_fingerprint` is set to the encrypted QR payload.
- **Race Condition Resolution:** If a duplicate scan occurs simultaneously, the database engine raises a `NotUniqueError` for the second write. The application intercepts this exception and rejects the request, preventing duplicate check-ins.

### **Q3: Why run a custom HTTPS Node.js server wrapper (`server.js`) on the frontend?**
- **Answer:** Browsers restrict camera APIs to secure contexts (HTTPS or localhost). Since scanners connect to the host server over a LAN WiFi subnet (using IP addresses like `192.168.1.7`), the connection must be encrypted. Running a custom HTTPS server allows serving the Next.js client over HTTPS using self-signed or local CA certificates.

---

## ⚖️ Key Architectural Trade-offs & Decisions

### **1. Client-Side Decryption vs. Server-Side Decryption**
- **Decision:** The system performs QR code decryption on the backend API server rather than the client browser.
- **Rationale:** Decrypting on the client would require exposing the symmetric `QR_SECRET_KEY` key in the frontend bundle. Storing the key on the server ensures cryptographic secrets remain secure.

### **2. Self-Signed Certificates vs. Public CA Certificates**
- **Decision:** The system uses self-signed SSL certificates for LAN-based deployments.
- **Rationale:** Public CAs (like Let's Encrypt) require valid public domains and DNS resolution. Local LAN setups typically use private IP subnets. Self-signed certificates allow running secure connections over LAN connections without external DNS dependencies.

### **3. Dummy SQL Engine Configuration**
- **Decision:** A dummy database engine is configured to satisfy Django's database requirements.
- **Rationale:** Prevents Django from attempting to verify local SQL server connections or run default migrations on startup, allowing the system to use MongoDB as its primary store.
