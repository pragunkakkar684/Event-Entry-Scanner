# 03 — Folder Structure

The repository is structured as a monorepo consisting of distinct frontend and backend applications, accompanied by configuration wrappers and environment files.

---

## 📁 Repository Directory Tree

Below is the directory mapping of the project root:

```text
fest-qr-scanner/
├── backend/                  # Django REST API (Stateless backend app)
│   ├── attendees/            # Manage attendee database documents
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py         # Attendee document model (MongoEngine)
│   │   ├── serializers.py    # Unused DRF ModelSerializers
│   │   ├── urls.py           # /api/attendees/* routes
│   │   └── views.py          # Excel Upload & manual entry endpoints
│   ├── backend/              # Central Django config & core middleware
│   │   ├── asgi.py
│   │   ├── settings.py       # MongoDB setup, DRF configuration, Rates
│   │   ├── urls.py           # Core route dispatcher
│   │   └── wsgi.py           # Production WSGI application entry point
│   ├── events/               # Event lifecycle app
│   │   ├── models.py         # Event document definition
│   │   ├── urls.py           # /api/events/* routes
│   │   └── views.py          # Event CRUD controllers (Admin only)
│   ├── logs/                 # Audit logging app
│   │   ├── models.py         # Immutable AuditLog model
│   │   ├── urls.py           # /api/logs/* routes
│   │   └── views.py          # Scan & management logs endpoints
│   ├── scanning/             # Core scanning and QR verification app
│   │   ├── models.py         # ScanRecord document model
│   │   ├── urls.py           # /api/scanning/* routes
│   │   ├── utils.py          # CryptoJS AES-256-CBC Decrypt utility
│   │   └── views.py          # Verify QR POST & dashboard stats views
│   ├── users/                # Custom User schema & JWT authentication
│   │   ├── authentication.py # MongoJWTAuthentication class
│   │   ├── models.py         # User document definition
│   │   ├── permissions.py    # IsAdmin, IsScannerOrAdmin permission checks
│   │   ├── urls.py           # Auth API routes (/api/auth/*)
│   │   └── views.py          # Login & Admin Create-User views
│   ├── create_superuser.py   # Script to bootstrap Admin accounts
│   ├── seed_users.py         # Script to seed default Admin/Scanner accounts
│   ├── server.py             # Custom Multi-threaded HTTPS dev server
│   ├── requirements.txt      # Python backend packages listing
│   └── manage.py             # Django admin CLI wrapper
│
├── frontend/                 # Next.js Application (Port 3001)
│   ├── app/                  # Next.js App Router folders
│   │   ├── dashboard/        # Authenticated dashboard views
│   │   │   ├── attendance/   # /dashboard/attendance page
│   │   │   ├── attendees/    # /dashboard/attendees page
│   │   │   ├── events/       # /dashboard/events page
│   │   │   ├── logs/         # /dashboard/logs/scans & management
│   │   │   ├── scanner/      # /dashboard/scanner (Zxing Camera)
│   │   │   ├── users/        # /dashboard/users/create & attendee add
│   │   │   ├── layout.tsx    # Dashboard sidebar and layout
│   │   │   └── page.tsx      # Dashboard Home (role routing)
│   │   ├── login/            # /login page components
│   │   ├── globals.css       # Tailwind base configuration
│   │   ├── layout.tsx        # App root layout
│   │   └── page.tsx          # Root route redirector (/ -> /login)
│   ├── components/           # Reusable client layouts (shadcn UI)
│   │   └── ui/               # Button, Badge, Card, Input, etc.
│   ├── lib/                  # Frontend libraries and hooks
│   │   ├── api.ts            # Axios configuration & Bearer Interceptor
│   │   ├── auth.ts           # LocalStorage JWT token management
│   │   ├── types.ts          # Typings for Event, Attendee, Stats
│   │   └── utils.ts          # Classnames compiler helper (cn)
│   ├── public/               # Static browser files
│   ├── .cert/                # Dev SSL Certs (localhost-key, localhost-cert)
│   ├── server.js             # Custom Next.js HTTPS runner (Port 3001)
│   ├── package.json          # Dependencies & package scripts
│   ├── tsconfig.json         # TypeScript compiler rules
│   └── next.config.ts        # Next.js build setup
│
├── docs/                     # System documentation folder
├── start.sh                  # Shell script for development startup
├── start-production.sh       # Shell script for production Gunicorn setup
├── utils-Revels2026.txt      # Local dev configuration values checklist
└── .gitignore                # Untracked files selector
```
