# Fest QR Scanner & Attendance System — Enterprise Documentation

> **Confidentiality Notice**
>
> The **Fest QR Scanner & Attendance System (Nirvaah)** is a **production-deployed, actively used enterprise application** that supports real-world event operations and attendee management. The platform is currently in active use and continues to receive maintenance and feature updates.
>
> Due to the application's production status and the sensitive nature of its implementation—including authentication mechanisms, QR verification logic, deployment infrastructure, networking configuration, security controls, administrative workflows, and operational architecture—the complete source code is maintained as a **private repository** and is **not publicly accessible**.
>
> Making the implementation public would unnecessarily expose internal system design, deployment strategies, infrastructure configuration, and security mechanisms that are intentionally kept confidential to preserve the integrity, reliability, and security of the production environment.
>
> To provide transparency into the engineering effort while maintaining appropriate security boundaries, this documentation has been prepared as a comprehensive technical reference. It reverse-engineers and explains the system's architecture, workflows, networking, deployment, security model, implementation decisions, and operational behavior in extensive detail, enabling reviewers, recruiters, collaborators, and technical interviewers to understand the project without requiring direct access to the proprietary source code.
>
> **No sensitive information**—including credentials, secrets, API keys, environment variables, certificates, private keys, or confidential infrastructure identifiers—is included within this documentation.

---

Welcome to the official, enterprise-grade system documentation for the **Fest QR Scanner & Attendance System** (internally codenamed **Nirvaah**).

This documentation provides an exhaustive, security-audited, reverse-engineered mapping of the system's architecture, layers, networking, and deployment configuration. It is designed to allow engineers, architects, reviewers, and technical auditors to understand, maintain, scale, deploy, and evaluate the platform without requiring access to the private implementation.

---

## 📂 Documentation Directory Map

### **Core Overviews & Architecture**
- [01 Project Overview](01-project-overview.md) — Product purpose, roles, core specs, and capabilities.
- [02 System Architecture](02-system-architecture.md) — High-level architecture, sub-components, and module flow.
- [03 Folder Structure](03-folder-structure.md) — Tree map of backend and frontend directories and files.

### **Subsystem Deep Dives**
- [04 Backend](04-backend.md) — Django application structure, MongoEngine ODM configuration, and libraries.
- [05 Frontend](05-frontend.md) — Next.js routing, App Router structures, scanner engine, and page layers.
- [06 Database](06-database.md) — MongoDB schema collections, indexes, unique constraints, and ER mapping.
- [07 API Reference](07-api-reference.md) — REST endpoints, payloads, HTTP responses, errors, and rates.

### **Security, Auth, & Networking**
- [08 Authentication](08-authentication.md) — Login flows, custom JWT verification layer, and permission schemes.
- [09 Security](09-security.md) — Security headers, XSS, CSRF, rate limits, and cryptographic QR signature details.
- [10 Networking](10-networking.md) — LAN setups, mobile-to-computer routing, SSL bypass, and host network binding.
- [11 Operating System Integration](11-operating-system-integration.md) — Windows Firewall setups, PowerShell operations, and secure execution.

### **Ops, Deployment, & Pipelines**
- [12 Deployment](12-deployment.md) — Dev vs. production runners, Gunicorn thread calculations, and configuration.
- [13 DevOps](13-devops.md) — Process cleanup, resource monitoring, and log analysis.
- [14 CI/CD](14-ci-cd.md) — Build optimizations, deployment scripts, and deployment strategies.

### **Workflows & Features**
- [15 Feature Breakdown](15-feature-breakdown.md) — Technical details of QR scanning, Excel parsing, and duplicate checks.
- [16 Admin Features](16-admin-features.md) — User creation, quick attendee overrides, and log viewing.
- [17 Data Flow](17-data-flow.md) — Lifecycle of data from client camera to database state.
- [18 Request Lifecycle](18-request-lifecycle.md) — Browser DNS, SSL negotiation, proxy forwarding, and database response steps.
- [19 Sequence Diagrams](19-sequence-diagrams.md) — Visual sequence workflows for verify, login, and upload.

### **Performance, Scale, & Reference Guides**
- [20 Performance](20-performance.md) — Sub-100ms request times, atomic database operations, and benchmark parameters.
- [21 Scalability](21-scalability.md) — Horizontal scaling, sharding, caching, and 50,000+ attendee configurations.
- [22 Troubleshooting](22-troubleshooting.md) — SSL warning steps, AP isolation, camera failures, and port conflicts.
- [23 Interview Guide](23-interview-guide.md) — Technical questions, architectural decisions, and engineering trade-offs.
- [24 Future Improvements](24-future-improvements.md) — Planned enhancements, architectural roadmap, and identified improvements.
- [25 Glossary](25-glossary.md) — Definitions of technical terminology used throughout the documentation.

---

## 📊 High-Level Component Relationship

```mermaid
graph TD
    Client["Client Device (Mobile Camera / Web)"]
    HTTPS["HTTPS Layer (Self-Signed / mkcert)"]
    FE["Next.js UI (Node Server - Port 3001)"]
    BE["DRF API (Port 8000)"]
    DB["MongoDB Instance"]

    Client -->|HTTPS Port 3001| FE
    Client -->|HTTPS Port 8000| BE
    FE -->|API Call| BE
    BE -->|MongoEngine ODM| DB
```