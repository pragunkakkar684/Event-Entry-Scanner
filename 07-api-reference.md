# 07 — API Endpoint Reference

All endpoints return JSON responses. If a request is authenticated, the client must include the JWT token in the headers as:
`Authorization: Bearer <access_token>`

---

## 🔐 Authentication Endpoints

### **1. User Login**
- **Endpoint:** `POST /api/auth/login/`
- **Authentication:** None
- **Permission:** Public
- **Request Body:**
  ```json
  {
    "username": "scanner1",
    "password": "Password123"
  }
  ```
- **Success Response (200 OK):**
  ```json
  {
    "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "username": "scanner1",
    "role": "SCANNER"
  }
  ```
- **Error Responses:**
  - `400 Bad Request` — `{"error": "Username and password required"}`
  - `401 Unauthorized` — `{"error": "Invalid credentials"}`

### **2. Create User**
- **Endpoint:** `POST /api/auth/admin/create-user/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Request Body:**
  ```json
  {
    "username": "scanner2",
    "password": "Password123",
    "role": "SCANNER",
    "admin_create_password": "YourAdminPassword123"
  }
  ```
- **Success Response (201 Created):**
  ```json
  {
    "message": "User created",
    "username": "scanner2",
    "role": "SCANNER"
  }
  ```
- **Error Responses:**
  - `400 Bad Request` — `{"detail": "Username and password required"}` or `{"detail": "User already exists"}`
  - `403 Forbidden` — `{"detail": "Invalid admin creation password"}`

---

## 🎟 Attendee Endpoints

### **1. Bulk Upload Excel**
- **Endpoint:** `POST /api/attendees/upload-excel/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Request Body:** Multipart Form Data containing a `.xlsx` file under the key `file`.
- **Success Response (201 Created):**
  ```json
  {
    "message": "Excel uploaded successfully",
    "event": "Day 1 Main Event",
    "uploaded": 150
  }
  ```
- **Error Responses:**
  - `400 Bad Request` — `{"error": "Valid .xlsx file required"}` or `{"error": "Invalid Excel headers"}` or `{"error": "Excel must contain exactly one event"}` or `{"error": "Event 'Day 1 Main Event' not found"}`

### **2. Quick Add Attendee**
- **Endpoint:** `POST /api/attendees/admin/create-attendee/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Request Body:**
  ```json
  {
    "name": "Jane Doe",
    "delegate_id": "DEL105",
    "mobile": "9876543210",
    "tickets_purchased": 2,
    "event_name": "Day 1 Main Event",
    "admin_create_password": "YourAdminPassword123"
  }
  ```
- **Success Response (201 Created):**
  ```json
  {
    "message": "Attendee created",
    "delegate_id": "DEL105",
    "event": "Day 1 Main Event"
  }
  ```
- **Error Responses:**
  - `400 Bad Request` — `{"detail": "All fields are required"}` or `{"detail": "Attendee already exists"}` or `{"detail": "Event not found"}`
  - `403 Forbidden` — `{"detail": "Invalid admin creation password"}`

### **3. List Attendees**
- **Endpoint:** `GET /api/attendees/`
- **Authentication:** Required
- **Permission:** `IsAuthenticated` (Admin / Scanner)
- **Parameters:**
  - `page` (Integer, default `1`)
  - `page_size` (Integer, default `100`, cap `500`)
- **Success Response (200 OK):**
  ```json
  {
    "count": 100,
    "total_count": 1050,
    "page": 1,
    "page_size": 100,
    "results": [
      {
        "delegate_id": "DEL105",
        "name": "Jane Doe",
        "mobile": "9876543210",
        "event": "Day 1 Main Event",
        "tickets_purchased": 2
      }
    ]
  }
  ```

---

## 📅 Event Endpoints

### **1. Create Event**
- **Endpoint:** `POST /api/events/create/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Request Body:**
  ```json
  {
    "name": "Day 1 Main Event",
    "description": "Opening ceremony event",
    "start_time": "2026-02-20T09:00:00",
    "end_time": "2026-02-20T18:00:00",
    "is_active": true
  }
  ```
- **Success Response (201 Created):**
  ```json
  {
    "message": "Event created successfully",
    "event": {
      "id": "65bfa100...",
      "name": "Day 1 Main Event",
      "start_time": "2026-02-20T09:00:00",
      "end_time": "2026-02-20T18:00:00",
      "is_active": true
    }
  }
  ```

### **2. Delete Event**
- **Endpoint:** `DELETE /api/events/delete/<event_id>/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Warning / Bug:** The URL router is configured to only match integers (`<int:event_id>`), whereas MongoDB uses hexadecimal object IDs.
- **Success Response (200 OK):**
  ```json
  {
    "message": "Event deleted successfully",
    "deleted_event": "Day 1 Main Event"
  }
  ```

### **3. List Events**
- **Endpoint:** `GET /api/events/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Success Response (200 OK):**
  ```json
  {
    "count": 1,
    "total_count": 1,
    "page": 1,
    "page_size": 100,
    "results": [
      {
        "id": "65bfa100...",
        "name": "Day 1 Main Event",
        "description": "Opening ceremony event",
        "is_active": true,
        "start_time": "2026-02-20T09:00:00",
        "end_time": "2026-02-20T18:00:00",
        "created_at": "2026-02-19T12:00:00"
      }
    ]
  }
  ```

---

## 📷 Scanning Endpoints

### **1. Verify QR Code**
- **Endpoint:** `POST /api/scanning/verify/`
- **Authentication:** Required
- **Permission:** `IsScannerOrAdmin`
- **Rate Limit / Throttle:** `1000/minute` (Authenticated Scanner)
- **Request Body:**
  ```json
  {
    "data": "U2FsdGVkX18ad3N2..."
  }
  ```
- **Success Response (200 OK):**
  ```json
  {
    "message": "QR verified",
    "delegate_id": "DEL105",
    "name": "Jane Doe",
    "event": "Day 1 Main Event",
    "tickets_purchased": 2
  }
  ```
- **Error Responses:**
  - `400 Bad Request` — `{"error": "Invalid QR"}` or `{"error": "Attendee not found"}` or `{"error": "Event inactive"}` or `{"error": "QR already scanned"}`
  - `429 Too Many Requests` — Triggered if throttle rates are exceeded.

### **2. List Scan Attendance**
- **Endpoint:** `GET /api/scanning/attendance/`
- **Authentication:** Required
- **Permission:** `IsAuthenticated`
- **Success Response (200 OK):** Returns paginated list of successful scans.

### **3. Admin Dashboard Statistics**
- **Endpoint:** `GET /api/scanning/dashboard/stats/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Success Response (200 OK):**
  ```json
  {
    "total_attendees": 1050,
    "total_scanned": 435
  }
  ```

---

## 📊 System Logs Endpoints

### **1. Scan Log History**
- **Endpoint:** `GET /api/logs/scans/?q=DEL105`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Parameters:**
  - `q` (Search query to match against delegate ID or name)
- **Success Response (200 OK):** Returns search-filtered list of scan attempts (`SCAN_SUCCESS`, `SCAN_FAIL`).

### **2. Management Action History**
- **Endpoint:** `GET /api/logs/management/`
- **Authentication:** Required
- **Permission:** `IsAdmin`
- **Success Response (200 OK):** Returns list of administrative actions (`USER_CREATED`, `ATTENDEE_CREATED`).
