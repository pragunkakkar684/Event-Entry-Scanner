# 17 — Data Flow Architecture

This document describes the flow of data through the system, from initial capture by scanner devices to backend processing and database persistence.

---

## 🎟 Scan Verification Data Flow

```
[Attendee QR Code]
       │
  (Camera Capture)
       │
       ▼
[Encrypted Text String] ────► [Client API Request] ────► [Backend API View]
                                                            │
                                                     (AES Decrypt)
                                                            │
                                                            ▼
                                                     [Delegate ID]
                                                            │
                                                    (Query Validation)
                                                            │
                                                            ▼
                                                     [Attendee Name]
                                                            │
                                                     (Unique Check)
                                                            │
                                                            ▼
                                                    [Persisted Scan]
```

### **1. Acquisition & Submission**
- **Format:** The client's camera decodes a QR code into a Base64-encoded encrypted string.
- **Payload:** The payload is sent as JSON in a POST request to `/api/scanning/verify/` with the key `"data"`.

### **2. Cryptographic Normalization**
- **Base64 Repair:** The backend normalizes the Base64 string, replacing URL-safe characters and restoring any missing padding.
- **Key Derivation:** Derives decryption keys from the system password using `EVP_BytesToKey`.
- **Decryption:** Decrypts the ciphertext using AES-256-CBC and strips PKCS#7 padding to extract the `delegate_id` string.

### **3. Database Validation**
- **Attendee Verification:** Queries MongoDB for the attendee document matching the decoded `delegate_id`.
- **Event Check:** Verifies that the attendee's parent event is active (`is_active = True`).
- **Audit Logging:** If any check fails, the backend writes a `SCAN_FAIL` event to the `audit_logs` collection and returns an error response.

### **4. Atomic Persistence & Logging**
- **Unique Validation:** Attempts to save a new `ScanRecord` containing the raw encrypted payload as `qr_fingerprint`.
- **Conflict Resolution:** If the save fails with a duplicate key exception, the transaction is aborted, a failure log is created, and an error response is returned.
- **Success Log:** On a successful save, a `SCAN_SUCCESS` entry is added to the `audit_logs` collection, and a confirmation response is returned to the scanner client.

---

## 📁 Excel Upload Data Flow

```
[Worksheet Upload] ──► [Normalize Headers] ──► [Extract Row Fields]
                                                      │
                                             (Single Event Check)
                                                      │
                                                      ▼
                                            [Query Event Record]
                                                      │
                                             (Overwrites Exist)
                                                      │
                                                      ▼
                                            [Save Attendees List]
```

### **1. File Parsing**
- **Input:** Admin uploads an Excel file (`.xlsx`) via the dashboard interface.
- **Normalization:** The system normalizes worksheet headers, converting labels to lowercase and replacing spaces with underscores.

### **2. Row Processing**
- **Validation:** Loops through worksheet rows, skipping empty cells or malformed columns.
- **Deduplication:** Adds unique delegate IDs to a tracking set to prevent duplicate entries within the file:
  ```python
  seen_ids = set()
  ```

### **3. Integrity Checks**
- **Single Event Check:** Verifies that all rows in the spreadsheet are associated with the **same event name**. Mismatched event names cause the upload to fail.
- **Event Lookup:** Queries MongoDB for the matching event record. If the event does not exist, the upload fails.

### **4. State Synchronization**
- **Collection Cleanup:** Deletes existing attendee records associated with the event:
  ```python
  Attendee.objects(event=event).delete()
  ```
- **Bulk Save:** Iterates and saves the new attendee records to MongoDB.
- **Audit Log:** Writes an audit log entry (`ATTENDEE_BULK_UPLOAD`) containing the upload summary.
