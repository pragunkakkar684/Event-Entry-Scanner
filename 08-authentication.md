# 08 — Authentication & Authorization Flow

The platform implements a stateless authentication pipeline using **JSON Web Tokens (JWT)**. The Django backend uses custom authentication middleware to decode tokens and authorize users against a MongoDB store, bypassing Django's built-in session middleware.

---

## 🔑 Login & Token Generation Workflow

```mermaid
sequenceDiagram
    actor Client as Client Browser
    participant LoginView as Django LoginView
    participant DB as MongoDB (users)
    participant JWT as PyJWT Engine

    Client->>LoginView: POST /api/auth/login/ (username & password)
    LoginView->>DB: Query User document by username
    DB-->>LoginView: Return User record (with PBKDF2 hash)
    LoginView->>LoginView: check_password(password, hashed_password)
    
    alt Credentials Invalid
        LoginView-->>Client: Return 401 Unauthorized ("Invalid credentials")
    end

    LoginView->>JWT: Generate claims (user_id, username, role, iat, exp)
    note over JWT: Signature derived using HMAC-SHA256 & JWT_SECRET_KEY
    JWT-->>LoginView: Return signed JWT string
    LoginView-->>Client: Return token + role metadata (200 OK)
```

### **JWT Claim Structure**
Tokens are signed using the `HS256` algorithm with the following claims:
- **`user_id`**: String representation of the User's MongoDB document ObjectID (`str(user.id)`).
- **`username`**: The authenticated username.
- **`role`**: Client access authorization scope (`ADMIN` or `SCANNER`).
- **`iat`**: Token generation timestamp (Epoch time).
- **`exp`**: Expiration timestamp (`iat + settings.JWT_EXP_HOURS`). Default expiration is **12 hours**.

---

## 🔒 Token Verification Pipeline: `MongoJWTAuthentication`

Every protected API request goes through the `MongoJWTAuthentication` verification pipeline:

```
[Incoming Request]
       │
       ▼
[Read Authorization Header] ──(Not Found)──► [Allow Anonymous Request]
       │
  (Token Found)
       ▼
[Split Header: Bearer <token>] ──(Malformed)──► [Throw AuthenticationFailed (401)]
       │
  (Valid Prefix)
       ▼
[Decode Token via PyJWT]
  ├─ Expired Signature ────────► [Throw Token Expired (401)]
  ├─ Invalid Key/Format ───────► [Throw Invalid Token (401)]
  └─ Decoded Successfully
       │
       ▼
[Query User Document from MongoDB] ──(Not Found/Disabled)──► [Throw AuthenticationFailed (401)]
       │
       ▼
[Assign request.user = User Document]
```

### **Key Implementation Details**
- **User Payload Injection:** DRF maps the authenticated MongoEngine user document directly to `request.user`.
- **Property Mocking:** Because DRF's authentication middleware relies on Django's default authentication fields, the custom `User` document mocks the `is_authenticated` property:
  ```python
  @property
  def is_authenticated(self):
      return True
  ```

---

## 🛡 Authorization Rules: Role-Based Access Control

Views enforce authorization rules using custom permission checks:

### **1. `IsAdmin` Permission**
Restricts endpoint access to administrators:
- **Rule:** Checks that `request.user` is authenticated and `user.role == "ADMIN"`.
- **Protected Endpoints:** Event creation/deletion, dashboard stats lookup, bulk Excel attendee imports, manual user creations.

### **2. `IsScannerOrAdmin` Permission**
Allows access for scanning roles:
- **Rule:** Checks that `request.user` is authenticated and `user.role` is either `ADMIN` or `SCANNER`.
- **Protected Endpoints:** `/api/scanning/verify/` for verification.
