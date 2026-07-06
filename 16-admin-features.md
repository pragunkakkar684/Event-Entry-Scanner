# 16 — Administrative Console & Core Operations

The administrative dashboard provides tools for user management, attendee configuration, and event tracking. These endpoints are restricted to users with the `ADMIN` role.

---

## 📅 Event Administration

Admins manage the event lifecycle through the **Events Page** (`/dashboard/events`):

- **Event Creation:** Opens a form requiring an event name, description, start time, and end time. Submissions are saved to the `events` collection.
- **Event Active Toggle:** Sets the `is_active` flag to control whether ticket scanning is enabled for the event. Only one event is typically active at a time.
- **Event Deletion:** Allows removing events from the database. Note that parent event deletions do not cascade to attendee records, leaving associated scan logs intact.

---

## 👤 User Profile Provisioning

Admins can create new scanner or administrator accounts through the **User Page** (`/dashboard/users/create`):

- **Account Configuration:** Sets the username, password, and system role (`ADMIN` or `SCANNER`).
- **Master Authentication Check:** Requests require the admin's session JWT and a master `ADMIN_CREATE_PASSWORD` key to verify the action.
- **Audit Logging:** Successful additions are recorded in the audit trail:
  - **Action:** `USER_CREATED`

---

## 🎟 Manual Attendee Registrations (Rush Mode)

During check-in windows, admins can manually bypass scanning workflows using the **Quick Add Attendee** tool (`/dashboard/users/attendee`):

- **Registration Overrides:** Allows registering attendees manually by entering their name, delegate ID, mobile number, ticket count, and target event.
- **System Bypass:** Enforces the same database constraint validations (such as duplicate checks) as the API while bypassing camera scanning requirements.
- **Audit Trail Logging:** Manual additions are recorded in the audit logs:
  - **Action:** `ATTENDEE_CREATED`

---

## 📄 Audit Log Dashboards

The administrative interface provides two historical logs:

### **1. Scan Logs (`/dashboard/logs/scans`)**
Displays a filterable history of scan attempts:
- **Details:** Performance logs of successes (`SCAN_SUCCESS`) and failures (`SCAN_FAIL`).
- **Fields:** Displays scanner accounts, timestamps, delegate IDs, attendee names, and failure reasons.
- **Search:** Supports searching logs by delegate ID and attendee name.

### **2. Management Action Logs (`/dashboard/logs/management`)**
Tracks administrative and system changes:
- **Actions:** Displays user creation (`USER_CREATED`) and manual attendee registration (`ATTENDEE_CREATED`) events.
- **Audit Detail:** Shows the administrator who performed the action, timestamps, and target changes.
- **Discrepancy Note:** The backend view currently excludes bulk Excel upload logs (`ATTENDEE_BULK_UPLOAD`) from this view.
