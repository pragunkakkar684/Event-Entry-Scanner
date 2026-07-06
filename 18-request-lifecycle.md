# 18 — Request Lifecycle & Execution Paths

This document maps the step-by-step path of requests through the network, web, application, and database layers of the system.

---

## 🎟 Scan Verification request path

The lifecycle of a verification request follows a strict path from the scanner device to the host server and back:

```
[Mobile Scanner Device]
          │
      (1. POST /api/scanning/verify/)
          │
          ▼
[Local Wifi Router]
          │
      (2. Forward HTTPS)
          │
          ▼
[Host Operating System]
          │
      (3. Firewall check)
          │
          ▼
[Gunicorn Server (Port 8000)]
          │
      (4. WSGI Pipeline)
          │
          ▼
[Django REST Framework]
          │
      (5. Auth, Rate Limiter)
          │
          ▼
[VerifyQRView Controller]
          │
      (6. Decrypt & Validate)
          │
          ▼
[MongoEngine ODM]
          │
      (7. BSON Write)
          │
          ▼
[MongoDB Database]
```

### **1. Client Request Generation**
- **Action:** Scanner captures a QR code, which trigger an API call.
- **Request:** Submits a POST request to `https://192.168.1.7:8000/api/scanning/verify/` containing the client's JWT token in the `Authorization` header.

### **2. Local Network Routing**
- **DNS:** Requests bypass public DNS lookups, routing directly via IP.
- **Firewall:** Host OS firewall matches rules for port `8000`, allowing TCP traffic.
- **TLS Handshake:** Gunicorn handles TLS handshakes, decrypting TLS packets using the server's certificate.

### **3. Django REST Framework Processing**
- **WSGI Entry:** The Gunicorn worker processes the request and forwards it to the WSGI application layer.
- **Authentication:** `MongoJWTAuthentication` extracts and validates the JWT token.
- **Throttling:** `QRVerifyThrottle` verifies rate limits for the scanner account.

### **4. Controller Processing**
- **Decryption:** The view runs the encrypted payload through the decryption utility.
- **Attendee Lookup:** Queries the MongoDB database to retrieve the attendee document.
- **State Check:** Verifies that the event is active.

### **5. Database Persistence**
- **Write Attempt:** The system attempts to save a new `ScanRecord`.
- **Constraint Check:** MongoDB evaluates unique indexes. If the payload exists, the write fails and throws a database exception.
- **Audit Logging:** An audit entry is written to record the scan status.

### **6. Response Generation**
- **Response:** The controller returns a response containing the verification status and attendee details.
- **Client Render:** The client browser displays the success or failure overlay and triggers device vibration patterns.

---

## 🔒 Session Access Request Path

```
[Client Browser] ──(POST /api/auth/login/)──► [Validate User] ──► [Generate Token] ──► [Return Response (200 OK)]
```

### **1. Submission**
- Client submits username and password to `/api/auth/login/`.

### **2. Verification**
- The backend queries MongoDB for the matching user record.
- Validates the password against the stored PBKDF2 hash.

### **3. Token Issuance**
- Generates a JWT containing role claims and expiration details.
- Signs the token using the system's `JWT_SECRET_KEY` and returns it to the client.
- The client stores the token in local storage for subsequent requests.
