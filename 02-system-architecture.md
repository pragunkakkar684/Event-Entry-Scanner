# 02 — System Architecture

The Fest QR Scanner & Attendance System is built using a decoupled **client-server architecture**. Both components communicate over standard HTTPS REST endpoints. Since the application is designed to be run locally at the event venue via a LAN WiFi access point, the system architecture optimizes for high availability, raw network throughput, and ease of installation.

---

## 🏛 High-Level System Overview

```mermaid
graph TD
    %% Roles
    Scanner["Scanner Phone"]
    Admin["Admin Laptop"]

    %% App boundaries
    subgraph Host ["Venues Host Server Machine"]
        subgraph FE_Server ["Frontend Next.js"]
            FE_UI["Next.js Server (Port 3001)"]
        end

        subgraph BE_Server ["Backend Django API"]
            BE_WSGI["WSGI Server (Port 8000)"]
            BE_Logic["DRF + MongoEngine Core"]
        end

        subgraph DB_Store ["Database"]
            DB_Mongo[("MongoDB Engine")]
        end
    end

    %% Network flows
    Scanner -->|HTTPS Request| FE_UI
    Scanner -->|API Call + JWT| BE_WSGI
    Admin -->|HTTPS Request| FE_UI
    Admin -->|API Call + JWT| BE_WSGI
    BE_WSGI --> BE_Logic
    BE_Logic --> DB_Mongo
```

The system components reside on a central Host Machine located at the college venue. Scanner and admin client devices connect to this machine over the local WiFi subnet.

---

## 🐍 Backend Architecture (Stateless REST API)

The backend is built around **Django REST Framework (DRF)**. However, to optimize for speed and concurrent read/writes, it bypasses standard Django SQL dependencies:
- **Stateless Operation:** The API layer does not use Django sessions. Every request is verified using a stateless JSON Web Token (JWT) sent in the request's HTTP `Authorization: Bearer <token>` header.
- **MongoDB Direct ODM:** Rather than mapping views to traditional databases, Django integrates directly with MongoDB via **MongoEngine ODM**. This eliminates SQL migration layers and supports dynamic data structures.
- **Threaded/Process Concurrency:** In production, Django is wrapped by the **Gunicorn** WSGI runner. It is configured to run multiple process workers (default 4) and threads (default 4) per worker to handle blocking network operations efficiently.
- **Decrypted Operations:** Cryptographic QR codes are parsed dynamically in memory using AES keys configured at runtime, avoiding expensive external decryption calls.

---

## ⚛️ Frontend Architecture (Single Page Application Client)

The frontend is a compilation of Next.js static layouts and dynamic client-side React 19 pages:
- **Next.js App Router:** Employs standard layout boundaries (`layout.tsx`) and views (`page.tsx`) to split Admin and Scanner role views.
- **Unified Auth Middleware:** Inside the layout wrapper, the system inspects client-side state via `lib/auth.ts`. If the user is unauthenticated, they are immediately redirected to `/login`.
- **Role-Based Views Split:** 
  - If a user holds the `SCANNER` role, the layout strips away all margins, headers, and navigation options, presenting a clean, full-screen viewport.
  - If a user holds the `ADMIN` role, the sidebar navigation and dashboards are rendered.
- **Camera Stream Decoders:** The scanning module hooks into the client device camera using the `@zxing/browser` package. Frames are captured and processed directly inside the client's web browser, submitting only raw decrypted text strings to the API.

---

## 💾 Storage Architecture

Data persistence is managed entirely by MongoDB:
- **Unstructured Performance:** Because attendee profiles, events, and audit logs do not require complex relational queries (like joins), MongoDB's BSON structure offers faster write performance.
- **Indexed Lookups:** Query indexes are defined on fields like `delegate_id`, `event_name`, and `username` to keep read queries optimized below 5ms.
- **Atomic Double-Scan Protection:** Duplicate checks are not handled in backend view logic (which could create race conditions). Instead, MongoDB uses a unique index on `qr_fingerprint` in the `scan_records` collection. Any attempt to write a duplicate scan triggers an immediate database exception, which is caught and returned as a client error.
