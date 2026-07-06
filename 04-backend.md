# 04 — Backend Subsystem

The backend is a lightweight, high-performance REST API powered by **Django REST Framework (DRF)**. It is built to operate statelessly, mapping incoming API endpoints directly to a **MongoDB** document database using the **MongoEngine** Object-Document Mapper (ODM).

---

## 🏗 Django Setup and Custom Configuration

The server configuration deviates from default Django projects by bypassing relational databases and migrations:

### **1. Dummy Database Hook**
Because Django expects a default SQL engine, `backend/settings.py` declares a dummy connection:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.dummy'
    }
}
```
This configuration prevents Django from trying to verify local SQL server connections or run default migrations.

### **2. Disabled Migration Modules**
Database migration logging is completely disabled for local apps, since MongoEngine documents are schema-less:
```python
MIGRATION_MODULES = {
    "users": None,
    "events": None,
    "attendees": None,
    "scanning": None,
}
```

### **3. DRF Authentication Settings**
The authentication pipeline replaces standard Django session/token middlewares with custom token lookup logic:
```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": (
        "users.authentication.MongoJWTAuthentication",
    ),
    "DEFAULT_PERMISSION_CLASSES": (
        "rest_framework.permissions.IsAuthenticated",
    ),
    "UNAUTHENTICATED_USER": None,
    "UNAUTHENTICATED_TOKEN": None,
}
```

---

## 🗄 MongoEngine Configuration

The connection to MongoDB is initialized during setting load:
```python
connect(
    db=os.getenv("MONGO_DB_NAME"),
    host=os.getenv("MONGO_DB_URI"),
    maxPoolSize=50,
    minPoolSize=10,
    serverSelectionTimeoutMS=5000,
)
```

### **Connection Pool Optimization**
- **`maxPoolSize=50`:** Restricts database connections on the server, avoiding connection leaks during concurrent scans.
- **`minPoolSize=10`:** Keeps 10 database sockets open to handle sudden request spikes without connection overhead.

---

## 🚀 Core App Modules

### **1. `users` App**
Manages scanner and admin profiles. Includes the custom authentication backend that extracts the JWT token, decodes the signature, and matches the parsed `user_id` against MongoDB records.

### **2. `events` App**
Maintains the lifecycle of events. Contains endpoints to create, delete, and list events. Admin profiles toggle active events via the `is_active` flag.

### **3. `attendees` App**
Imports, validates, and manages attendee credentials. Contains the Excel parser engine, which processes `.xlsx` files row-by-row, validating structure and mapping data to attendees.

### **4. `scanning` App**
Contains the core business logic of the system.
- Decrypts scanned payloads using CryptoJS-compatible algorithms.
- Validates scanning rate limits.
- Evaluates the status of the event and attendee records.
- Records entries in the database.

### **5. `logs` App**
Maintains the event audit trail. Tracks creation of users, manual attendee registrations, bulk excel uploads, and successful/failed QR scans.

---

## 📦 Core Backend Dependencies

The project relies on a specific set of libraries to support security, database, and encryption features:

- **`Django (6.0.2)` & `djangorestframework (3.16.1)`**: Core API framework.
- **`mongoengine (0.29.1)`**: High-level python object mapping engine for MongoDB.
- **`pymongo (4.16.0)`**: Standard low-level Python driver for MongoDB.
- **`pycryptodome (3.23.0)`**: Provides cryptographically secure cipher utilities (specifically AES decryption) for parsing secure QR codes.
- **`PyJWT (2.11.0)`**: Signed token utility to generate and verify stateless web credentials.
- **`openpyxl (3.1.5)`**: Python parser for read/write access to Excel files.
- **`gunicorn (23.0.0)`**: UNIX HTTP server wrapper for high-concurrency production deployments.
