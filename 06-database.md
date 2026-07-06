# 06 — Database Schema & ODM Layer

The database is built on **MongoDB**, which maps to Python class representations in the backend using the **MongoEngine ODM** (Object-Document Mapper). Rather than using foreign key relations like SQL tables, the architecture stores data as flexible document models.

---

## 📊 Collection Schema Mapping

The database schema is organized into five collections:

### **1. `users` Collection**
Stores user profiles and login credentials.
- **`username`** (String, required, unique, indexed): The user's account name.
- **`password`** (String, required): PBKDF2-hashed password string.
- **`role`** (String, default `SCANNER`): Restricted to `ADMIN` or `SCANNER`.
- **`is_enabled`** (Boolean, default `True`): Toggles login permissions.

### **2. `events` Collection**
Maintains the master list of events.
- **`name`** (String, required, unique, indexed): The event identifier.
- **`description`** (String, optional): Description of the event.
- **`start_time`** (DateTime, required): Event start timestamp.
- **`end_time`** (DateTime, required): Event end timestamp.
- **`is_active`** (Boolean, default `False`): Toggles whether scanners can verify tickets for this event.
- **`created_at`** (DateTime, defaults to current time): Timestamp when the record was created.
- **`updated_at`** (DateTime, defaults to current time): Timestamp when the record was last modified.

### **3. `attendees` Collection**
Contains records of imported/registered attendees.
- **`event`** (ReferenceField to Event, nulls allowed): References the parent event document.
- **`event_name`** (String, required, indexed): Snapshot copy of the event's name.
- **`delegate_id`** (String, required, indexed): Unique ticket identifier.
- **`name`** (String, required): Attendee name.
- **`mobile`** (String, required): Contact number.
- **`tickets_purchased`** (Integer, required, minimum 1): Total number of tickets linked to this QR profile.
- **`created_at`** (DateTime, defaults to current time): Record creation timestamp.

### **4. `scan_records` Collection**
Maintains the scan and attendance log.
- **`attendee`** (ReferenceField to Attendee, nulls allowed): References the attendee document.
- **`event`** (ReferenceField to Event, nulls allowed): References the event document.
- **`delegate_id`** (String, required, indexed): Attendee's ID.
- **`attendee_name`** (String, required): Attendee's name.
- **`attendee_mobile`** (String, required): Contact number.
- **`event_name`** (String, required, indexed): Event identifier.
- **`qr_fingerprint`** (String, required, unique): Holds the raw encrypted QR ciphertext.
- **`tickets_used`** (Integer, required, minimum 1): Number of tickets validated.
- **`scanned_at`** (DateTime, defaults to current time, indexed): Timestamp when scanned.

### **5. `audit_logs` Collection**
An immutable system log that tracks administrative and scanning actions.
- **`action`** (String, required, indexed): Restricted to `SCAN_SUCCESS`, `SCAN_FAIL`, `USER_CREATED`, `ATTENDEE_CREATED`, `ATTENDEE_BULK_UPLOAD`.
- **`performed_by_username`** (String, required, indexed): Username of the operator.
- **`performed_by_role`** (String, required): Operator's role (`ADMIN` or `SCANNER`).
- **`metadata`** (Dict): Flexible metadata map storing event contexts.
- **`created_at`** (DateTime, defaults to current time, indexed): Timestamp of the action.

---

## 🔒 Unique Index Constraints & Duplicate Scan Prevention

MongoDB enforces constraints at the engine layer:

### **1. Unique Attendee Registration**
In the `attendees` collection, MongoEngine registers a compound index:
```python
meta = {
    "collection": "attendees",
    "indexes": [
        {"fields": ["event_name", "delegate_id"], "unique": True},
    ],
}
```
This constraint ensures a `delegate_id` can only be registered once for a given event, preventing duplicate ticket uploads.

### **2. Atomic Single-Entry Enforcement**
Duplicate scans are blocked at the database level by the `qr_fingerprint` field in the `scan_records` collection:
- **Index:** `qr_fingerprint` is marked as a unique index.
- **Mechanism:** When a scanner verifies a QR code, the system attempts to save a new `ScanRecord` where `qr_fingerprint` is set to the raw encrypted QR ciphertext.
- **Race Condition Resolution:** If the same QR code is scanned simultaneously by multiple scanners, the database will raise a `NotUniqueError` for the second write attempt. The backend intercepts this exception and rejects the second request, preventing duplicate entries.

---

## 🔄 Relationships Mapping

```mermaid
erDiagram
    EVENT ||--o{ ATTENDEE : "contains"
    ATTENDEE ||--o{ SCAN_RECORD : "belongs to"
    EVENT ||--o{ SCAN_RECORD : "scanned in"
```

- **`ReferenceField` (Soft Constraints):** Unlike SQL constraints, MongoEngine's `ReferenceField` references are resolved in memory. If a referenced `Event` or `Attendee` document is deleted, the referencing fields are set to `null` to prevent data loss in the scan and audit logs.
- **Immutable Log Backups:** The `audit_logs` collection does not use `ReferenceField` relationships. It stores usernames and roles as static string snapshots, ensuring the audit history remains intact even if the associated user or attendee records are deleted.
