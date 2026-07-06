# 11 — Operating System Integration

The system runs on the host OS layer, using standard OS-level scripts and configurations to manage process lifecycles, network access, and background workers.

---

## 🛡 Host Firewall Configurations

For client devices to connect to the host server, the host operating system's firewall must allow inbound TCP traffic on ports `3000`/`3001` (frontend) and `8000` (backend).

### **1. Windows Defender Firewall (PowerShell)**
On Windows hosts, firewall exceptions can be created by running these commands in PowerShell as Administrator:
```powershell
# Open inbound port 8000 for Django/Gunicorn API
New-NetFirewallRule -DisplayName "Allow 8000" -Direction Inbound -LocalPort 8000 -Protocol TCP -Action Allow

# Open inbound port 3000 for Next.js Web UI
New-NetFirewallRule -DisplayName "Allow 3000" -Direction Inbound -LocalPort 3000 -Protocol TCP -Action Allow
```

### **2. Linux Firewall (UFW / iptables)**
On Linux hosts, port exceptions can be added using the Uncomplicated Firewall (UFW) CLI:
```bash
# Allow backend API traffic
sudo ufw allow 8000/tcp comment 'Django Backend'

# Allow frontend web interface traffic
sudo ufw allow 3001/tcp comment 'NextJS Frontend'

# Reload rules
sudo ufw reload
```

---

## 🔄 Host Process Lifecycles

The start scripts handle process lifecycle tasks, such as resolving port conflicts and cleaning up stale processes, before launching the servers.

### **1. Terminating Stale Port Connections (Linux)**
On start, the script runs `lsof` to find and terminate processes currently bound to the app ports, preventing startup errors:
```bash
# Force-terminate processes running on frontend and backend ports
lsof -ti :3000 | xargs kill -9 2>/dev/null || true
lsof -ti :8000 | xargs kill -9 2>/dev/null || true

# Remove Next.js dev lockfile
rm -f frontend/.next/dev/lock 2>/dev/null || true
```

### **2. Process Cleanup on Exit**
The startup scripts catch system interrupt signals (`SIGINT`, `SIGTERM`, and `EXIT`) to ensure that sub-processes are terminated cleanly when the server is stopped:
```bash
# Catch shutdown signals
trap cleanup EXIT INT TERM

cleanup() {
    echo "Shutting down..."
    [ -n "$BACKEND_PID" ] && kill $BACKEND_PID 2>/dev/null
    [ -n "$FRONTEND_PID" ] && kill $FRONTEND_PID 2>/dev/null
    wait 2>/dev/null
    exit 0
}
```

---

## 🐍 Python Virtual Environment Integration

The scripts automate virtual environment setup and dependency checks, helping maintain consistent execution environments across host machines:

1. **Virtual Environment Detection:** Checks for a Python virtual environment at `venv/bin/python`. If missing, the script initializes a new one:
   ```bash
   python3 -m venv venv
   ```
2. **Dynamic Dependency Checks:** Verifies import paths for libraries like `django` and `gunicorn` inside the environment, installing any missing packages listed in `requirements.txt`:
   ```bash
   venv/bin/pip install -r backend/requirements.txt
   ```
3. **Internal Path Resolution:** `backend/server.py` dynamically appends the project root to `sys.path` to ensure absolute imports resolve correctly regardless of the host execution path:
   ```python
   sys.path.insert(0, os.path.dirname(__file__))
   os.environ.setdefault("DJANGO_SETTINGS_MODULE", "backend.settings")
   ```
