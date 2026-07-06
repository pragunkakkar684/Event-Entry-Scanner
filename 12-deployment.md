# 12 — Deployment & Runtime Configurations

The application supports two run-time profiles: **Development** (for local debugging) and **Production** (optimized to support high scan concurrency during live events).

---

## 🛠 Local Development Mode (`./start.sh`)

In development, the services are launched in the foreground over HTTPS:

```bash
# Make script executable
chmod +x start.sh

# Run development server
./start.sh
```

### **Development Execution Flow**
1. **IP Auto-Discovery:** Detects the host's LAN network IP address.
2. **Virtual Environment Setup:** Validates the python `venv` folder and backend dependencies.
3. **SSL Certificate Creation:** Generates self-signed developer SSL certificates using `openssl`.
4. **Environment Generation:** Creates `frontend/.env.local` pointing `NEXT_PUBLIC_API_BASE` to the backend LAN URL.
5. **Port Conflict Cleanup:** Resolves port conflicts by killing stale processes on ports `3000`/`8000`.
6. **Next.js & Django Run:** Starts the custom Node.js HTTPS server and Django's multithreaded `server.py` in the background.

---

## 🚀 Production Mode (`./start-production.sh`)

For high-volume live events (10,000+ attendees), the system launches with an optimized production build:

```bash
# Make script executable
chmod +x start-production.sh

# Run production server
./start-production.sh
```

### **Production Performance Optimizations**
1. **Frontend Production Builds:** Compiles Next.js routes and packages dependencies into an optimized production bundle before start.
2. **Gunicorn WSGI Execution:** Backend operations run through the Gunicorn server, configuring concurrent process workers and execution threads.
3. **Process Recycling:** Workers are recycled after handling a set number of requests to prevent memory leaks during long-running events.

---

## ⚡ Gunicorn Worker Configuration

The Gunicorn setup in `start-production.sh` is configured with the following worker settings:
- **`workers = 4`**: Number of concurrent worker processes. Typically configured to match the host machine's CPU core count.
- **`threads = 4`**: Number of threads per worker process.
- **`worker-class = gthread`**: Enables Gunicorn's multi-threaded worker engine.
- **`max-requests = 1000`**: Restarts worker processes after 1,000 requests to reclaim leaked memory.
- **`max-requests-jitter = 50`**: Adds a random offset of up to 50 requests to worker recycles, preventing all workers from restarting at the same time.
- **`timeout = 120`**: Terminate and restart unresponsive worker threads after 120 seconds.

$$\text{Total Concurrent Requests} = \text{Workers} \times \text{Threads} = 4 \times 4 = 16$$

This formula yields **16 concurrent request threads**, allowing the server to handle overlapping scanner requests on multi-core systems.

---

## 📝 Production Environment Variables

### **Backend (`backend/.env`)**
```ini
DJANGO_SECRET_KEY=PLACEHOLDER_KEY  # Django security signing key
DJANGO_DEBUG=False                 # Disable debug mode in production
DJANGO_ALLOWED_HOSTS=192.168.1.7   # Bind to local server LAN IP

# MongoDB Connections
MONGO_DB_NAME=qr_scanner_prod      # MongoDB database name
MONGO_DB_URI=mongodb://localhost:27017/qr_scanner_prod

# JWT Signature Cryptography
JWT_SECRET_KEY=PLACEHOLDER_JWT_KEY # Signed token generation key
JWT_EXP_HOURS=12                   # Token expiration timeframe

# CORS Security Rules
CORS_ALLOW_ALL_ORIGINS=False
CORS_ALLOWED_ORIGINS=https://192.168.1.7:3000

# Cryptography Passphrase
QR_SECRET_KEY=PLACEHOLDER_AES_KEY  # Symmetric AES key matching QR codes

# Admin Configuration
ADMIN_CREATE_PASSWORD=PLACEHOLDER_PASS  # Master override key for creations
```

### **Frontend (`frontend/.env.local`)**
```ini
NEXT_PUBLIC_API_BASE=https://192.168.1.7:8000/api
NODE_ENV=production
```
