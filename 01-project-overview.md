# 01 — Project Overview

The **Fest QR Scanner & Attendance System** (codenamed **Nirvaah**) is a custom-engineered, full-stack, enterprise-grade solution designed to handle massive college fests and large-scale multi-day events. It is built to facilitate seamless **attendee verification**, **QR-based entry checking**, and **live attendance tracking** over a Local Area Network (LAN).

---

## 🎯 Target Specifications

The application is tuned to meet the demanding requirements of physical events with the following parameters:

- **Attendee Capacity:** Optimized for 10,000+ concurrent registered attendees.
- **Scanning Volume:** Capable of validating and registering up to **1,000 scans per minute** during peak hours.
- **Latency Budget:** Total round-trip execution latency of **<100ms** per scan verification under local network conditions.
- **Concurrency Support:** Parallel scanning from multiple physical scanners utilizing shared device logins.
- **Integrity Guarantee:** Zero duplicate entries, secured at the database index layer using atomic operations.
- **Deployment Topology:** Works completely offline or on isolated LAN subnets over secure HTTPS protocols.

---

## 👥 System Roles & Permissions Matrix

The platform implements two primary user roles, strictly isolating access rights to protect data integrity:

| Role | Target UI View | Allowed API Access | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **ADMIN** | Full Sidebar Dashboard | Complete CRUD access on users, attendees, logs, and events | Import attendee data from Excel, configure active events, create scanner logins, audit system logs, and monitor attendance metrics. |
| **SCANNER** | Full-Screen Video UI | Limit to `/api/scanning/verify/` and login | Authenticate on mobile devices, capture attendee QR codes via camera, and verify ticket validity in real-time. |

---

## 🛠 Product Tech Stack Summary

The technical design reflects a careful selection of lightweight but highly concurrent frameworks:

- **Frontend Application Layer:** Next.js (version 16.1.6) utilizing the React 19 App Router paradigm for fast client state transitions.
- **Styling Architecture:** Tailwind CSS (version 4) coupled with modern primitive components from `shadcn/ui` (Radix Primitives).
- **Backend API Layer:** Django REST Framework (DRF) acting as a stateless API processor, bypassing the default Django SQL middleware.
- **Database Engine:** MongoDB, configured through the `MongoEngine` Object-Document Mapper (ODM), allowing flexible dynamic scaling.
- **Encryption Helpers:** `pycryptodome` for decrypting standard CryptoJS AES-256-CBC QR payloads.
- **Scanning Library:** `@zxing/browser` for robust camera hardware management and high-frequency decoding on mobile browsers.
