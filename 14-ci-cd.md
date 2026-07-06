# 14 — CI/CD Pipeline & Build Processes

This document explains the build pipeline, environment setups, and deploy paths for development and production environments.

---

## 🏗 Build Flow & Pipeline Stages

```mermaid
graph LR
    Code_Push["1. Code Commit"]
    Install_Deps["2. Install Packages (npm install / pip)"]
    Build_Frontend["3. NextJS Compiler (npm run build)"]
    Post_Build["4. Server Bundling (Production WSGI)"]
    Service_Deploy["5. Host Launch"]

    Code_Push --> Install_Deps
    Install_Deps --> Build_Frontend
    Build_Frontend --> Post_Build
    Post_Build --> Service_Deploy
```

### **1. Package Installation Stage**
- **Backend:** Installs requirements inside the virtual environment (`venv`).
- **Frontend:** Installs node modules.

### **2. Frontend Compilation Stage (`next build`)**
- Runs Next.js compiler optimizations.
- Performs static analysis of routes.
- Compiles TSX components into static HTML, CSS, and optimized JavaScript assets.
- Minimizes asset sizes to reduce load times on local network devices.

### **3. SSL Provisioning Stage**
- Generates self-signed certificates for local HTTPS configurations.
- For production subnets, trust chains can be registered using `mkcert` utilities:
  ```bash
  mkcert -install
  mkcert -key-file frontend/.cert/localhost-key.pem -cert-file frontend/.cert/localhost-cert.pem localhost 127.0.0.1 192.168.1.7
  ```

---

## 🚀 Deployment Strategies & Rollbacks

### **1. Local Host Deployments**
Deployments are managed via local git pulls and shell script executions:
```bash
# Pull the latest changes from the repository
git pull origin main

# Restart the production server
./start-production.sh
```

### **2. Rollback Steps**
If a bug is found in the current build:
1. **Stop Services:** Press `Ctrl+C` in the running terminal window or terminate the process IDs:
   ```bash
   lsof -ti :3000,8000 | xargs kill -9 2>/dev/null
   ```
2. **Revert Commit:** Revert the Git repository to the previous stable release tag:
   ```bash
   git reset --hard v1.4.0
   ```
3. **Re-build Frontend:** Force a re-build of the Next.js bundle:
   ```bash
   cd frontend && npm run build
   ```
4. **Restart Services:** Run the startup script to launch the application:
   ```bash
   ./start-production.sh
   ```
5. **Verify Version:** Check the system logs to confirm the previous stable build is active.
