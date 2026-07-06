# 19 — System Sequence Diagrams

This document contains Mermaid sequence diagrams detailing the interactions between clients, backend controllers, and the database.

---

## 🎟 1. Scan Verification Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Scanner as Scanner (Client)
    participant DRF as DRF Middleware
    participant Controller as VerifyQRView
    participant DB as MongoDB Database

    Scanner->>DRF: POST /api/scanning/verify/ (JSON + JWT)
    DRF->>DRF: authenticate() -> MongoJWTAuthentication
    
    alt JWT Token Invalid
        DRF-->>Scanner: 401 Unauthorized
    end

    DRF->>DRF: check_throttles() -> QRVerifyThrottle
    
    alt Rate Limit Exceeded
        DRF-->>Scanner: 429 Too Many Requests
    end

    DRF->>Controller: Dispatch request
    Controller->>Controller: Decrypt QR ciphertext (AES-256-CBC)
    
    alt Decryption Fails (Decrypted ID is None)
        Controller->>DB: Save AuditLog (SCAN_FAIL, reason: Invalid QR)
        Controller-->>Scanner: 400 Bad Request ("Invalid QR")
    end

    Controller->>DB: Query Attendee by delegate_id
    DB-->>Controller: Attendee Record (or None)
    
    alt Attendee not found
        Controller->>DB: Save AuditLog (SCAN_FAIL, reason: Attendee not found)
        Controller-->>Scanner: 400 Bad Request ("Attendee not found")
    end

    Controller->>Controller: Check event is active
    
    alt Event is inactive
        Controller->>DB: Save AuditLog (SCAN_FAIL, reason: Event inactive)
        Controller-->>Scanner: 400 Bad Request ("Event inactive")
    end

    Controller->>DB: Save ScanRecord (qr_fingerprint = payload)
    
    alt Database duplicate key error (NotUniqueError)
        DB-->>Controller: Write failure (Constraint Violation)
        Controller->>DB: Save AuditLog (SCAN_FAIL, reason: QR already scanned)
        Controller-->>Scanner: 400 Bad Request ("QR already scanned")
    end

    DB-->>Controller: Write success (Saved)
    Controller->>DB: Save AuditLog (SCAN_SUCCESS)
    Controller-->>Scanner: 200 OK (Verification Confirmed)
```

---

## 🔑 2. Login Authentication Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as Client User
    participant View as LoginView
    participant DB as MongoDB (users collection)

    User->>View: POST /api/auth/login/ (username, password)
    
    alt Credentials missing
        View-->>User: 400 Bad Request
    end

    View->>DB: Query User document by username
    DB-->>View: User object (or None)
    
    alt User not found or password check_password() fails
        View-->>User: 401 Unauthorized
    end

    View->>View: Generate JWT claims (user_id, role, expiry)
    View->>View: Encode token using JWT_SECRET_KEY
    View-->>User: 200 OK (access_token + role metadata)
```

---

## 📁 3. Excel Bulk Upload Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Client
    participant Upload as ExcelUploadView
    participant DB as MongoDB Database

    Admin->>Upload: POST /api/attendees/upload-excel/ (Multipart File)
    
    alt Extension is not .xlsx
        Upload-->>Admin: 400 Bad Request
    end

    Upload->>Upload: load_workbook() & validate column headers
    
    alt Expected headers missing
        Upload-->>Admin: 400 Bad Request
    end

    Upload->>Upload: Parse row values & validate event consistency
    
    alt Event names not uniform
        Upload-->>Admin: 400 Bad Request
    end

    Upload->>DB: Query Event matching event_name
    DB-->>Upload: Event object (or None)
    
    alt Event not found in DB
        Upload-->>Admin: 400 Bad Request
    end

    Upload->>DB: Clear existing event attendees (Attendee.objects(event=event).delete())
    DB-->>Upload: Deleted
    
    loop Save Loop
        Upload->>DB: Save Attendee record
    end
    
    Upload->>DB: Save AuditLog (ATTENDEE_BULK_UPLOAD)
    Upload-->>Admin: 201 Created (Upload Summary)
```
