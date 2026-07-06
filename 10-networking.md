# 10 — Networking & LAN Configuration

The system is designed for deployment on local area networks (LANs), allowing scanner devices in the field to connect directly to a central host server. This setup enables offline event tracking without requiring an active internet connection.

---

## 🗺 Request Journey Diagram

```
[Mobile Device Browser]
          │
    (Local WiFi Subnet: 192.168.1.x)
          │
          ▼
[Host Server IP: 192.168.1.7]
   ├─ Inbound Firewall: Allows ports 3000 & 8000
   │
   ├─ Port 3001 ──► [Node.js HTTPS Next Server]
   └─ Port 8000 ──► [Django/Gunicorn API Server]
          │
          ▼
    [MongoDB Store]
```

Scanners connect to the local WiFi access point, which routes traffic directly to the host machine running the Next.js frontend and Django backend.

---

## 🔌 Host Configuration & Subnet Binding

To make the application services discoverable to other devices on the LAN, they must bind to the wildcard host IP `0.0.0.0` rather than the default `127.0.0.1` loopback address:

- **Backend binding:**
  ```bash
  python backend/server.py --host 0.0.0.0 --port 8000
  ```
- **Frontend binding (via `frontend/server.js`):**
  ```javascript
  const hostname = '0.0.0.0';
  const port = 3001;
  ```

---

## 🔒 SSL Certificate Setup for LAN Scanning

Mobile browsers restrict camera access APIs (`navigator.mediaDevices.getUserMedia`) to secure contexts (HTTPS or localhost). To run the scanner over a LAN, both the frontend and backend must be served over HTTPS.

### **1. Generating Multi-IP Certificates**
The startup scripts use self-signed certificates. To prevent client browsers from blocking connections, certificates should be generated with Subject Alternative Names (SANs) that include the server's local LAN IP:
```bash
mkcert -key-file localhost-key.pem -cert-file localhost-cert.pem localhost 127.0.0.1 192.168.1.7
```

### **2. Device Certificate Verification Warnings**
Because self-signed certificates are not signed by a public certificate authority, devices will display a security warning when first connecting. Users must manually accept this warning to load the scanner:

- **Safari (iOS):**
  1. Open the URL (e.g. `https://192.168.1.7:3000`).
  2. On the security warning page, tap **"Show Details"**.
  3. Select **"visit this website"** and confirm.
- **Chrome (Android):**
  1. Open the URL.
  2. Tap **"Advanced"**.
  3. Select **"Proceed to 192.168.1.7 (unsafe)"**.

---

## 🛡 Network Firewalls & Ports

To allow incoming connections, port forwarding rules must be added to the host OS firewall:

- **Next.js Web Interface:** Port `3001` (configured in Next.js Custom Server) or port `3000` (referenced in startup script banners).
- **Backend API:** Port `8000`.

### **Windows Defender Firewall Exceptions**
If the host server is running Windows, incoming traffic on these ports can be allowed by running these commands in PowerShell as Administrator:
```powershell
New-NetFirewallRule -DisplayName "Allow 8000" -Direction Inbound -LocalPort 8000 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "Allow 3000" -Direction Inbound -LocalPort 3000 -Protocol TCP -Action Allow
```

---

## ⚡ Cross-Origin Resource Sharing (CORS)

Because the frontend runs on port `3001` and communicates with the backend on port `8000`, the backend must be configured to allow cross-origin requests.

- **Development Mode:** Allowed origins can be opened to all connections:
  ```
  CORS_ALLOW_ALL_ORIGINS=True
  ```
- **Production Mode:** For production deployments, CORS should be locked down to the specific LAN IP address:
  ```
  CORS_ALLOW_ALL_ORIGINS=False
  CORS_ALLOWED_ORIGINS=https://192.168.1.7:3000,https://localhost:3000
  ```
- **Authorization Header Access:** CORS configurations must allow transmission of the HTTP `Authorization` header to accept JWT tokens:
  ```python
  CORS_ALLOW_HEADERS = list(default_headers) + ["authorization"]
  ```
