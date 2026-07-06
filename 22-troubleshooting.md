# 22 — Troubleshooting & Resolution Guide

This document lists common troubleshooting scenarios, error codes, and step-by-step resolution workflows for administrative and scanning teams.

---

## 💻 Mobile Device Connection Issues

### **Issue: "ERR_EMPTY_RESPONSE" or Connection Timeout**
- **Symptom:** Scanners see connection timeout errors when trying to load the application from mobile devices.
- **Possible Causes:**
  - The client and host are on different network subnets.
  - The host server firewall is blocking inbound ports.
  - The client is accessing the server over HTTP instead of HTTPS.
- **Resolution Steps:**
  1. **Check the Protocol:** Ensure you are using `https://` in the URL (e.g. `https://192.168.1.7:3000`).
  2. **Verify WiFi Connections:** Ensure the client and host are connected to the same local WiFi subnet.
  3. **Verify Server Binding:** Ensure the server is bound to the wildcard IP (`0.0.0.0`) rather than `127.0.0.1`.
  4. **Check Host Firewall Rules:** Ensure host firewall rules allow inbound traffic on ports `3000`/`3001` and `8000`.

### **Issue: "This Connection Is Not Private" SSL Warning**
- **Symptom:** Client devices display an SSL warning when first loading the application.
- **Cause:** The server uses self-signed SSL certificates.
- **Resolution:** Manually accept the warning to proceed. For production deployments, trusted certificates can be generated and installed using `mkcert`.

---

## 📷 Scanner Camera Failures

### **Issue: Camera Stream Fails to Load**
- **Symptom:** The scanning page loads, but the camera viewport remains blank.
- **Possible Causes:**
  - The browser blocked camera access permissions.
  - The page is loading over HTTP (browsers restrict camera access to secure HTTPS contexts).
  - The device has no rear-facing camera.
- **Resolution Steps:**
  1. **Verify HTTPS:** Ensure the page is served over HTTPS.
  2. **Check Browser Permissions:** Open browser site settings and allow camera access for the site.
  3. **Force Rear Camera:** Check the console log messages. If the autodetect engine fails to select the rear camera, select it manually in the scanner interface.

---

## 🗄 Database Errors

### **Issue: "Too Many Connections" Database Exception**
- **Symptom:** Backend application logs show MongoDB connection failures.
- **Cause:** The number of active connections exceeded the database host's limits.
- **Resolution:**
  - Increase the database configuration limits on the MongoDB host.
  - Optimize pool settings in `backend/settings.py` by reducing `maxPoolSize`:
    ```python
    maxPoolSize=40
    ```

---

## 🔌 Port Binding Conflicts

### **Issue: Port Already In Use (Error: EADDRINUSE)**
- **Symptom:** The Next.js or Django server fails to start, showing address-in-use errors.
- **Cause:** A stale process is still bound to port `3000`/`3001` or `8000`.
- **Resolution:**
  - Manually terminate the stale processes:
    ```bash
    lsof -ti :3000,3001,8000 | xargs kill -9 2>/dev/null
    ```
