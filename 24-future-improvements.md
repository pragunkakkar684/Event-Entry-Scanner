# 24 — Technical Debt & Future Roadmap

This document analyzes technical discrepancies, bugs, and technical debt identified during the repository audit, outlining resolution steps for future updates.

---

## 🐛 Identified Discrepancies & Bugs

### **1. Event Deletion Endpoint Router Conflict**
- **Location:** `backend/events/urls.py`
- **Issue:** The router path is configured to only match integer patterns:
  ```python
  path("delete/<int:event_id>/", EventDeleteView.as_view(), name="event-delete")
  ```
  However, MongoDB documents use 24-character hexadecimal object IDs (e.g. `65bfa100...`). Deletion requests containing hexadecimal IDs will fail to match the pattern and return a 404 router mismatch error.
- **Remediation:** Update the router type definition to accept string values:
  ```python
  path("delete/<str:event_id>/", EventDeleteView.as_view(), name="event-delete")
  ```

### **2. Management Audit Logs Filter Omission**
- **Location:** `backend/logs/views.py`
- **Issue:** The `ManagementLogsView` filters the logs list to only show `USER_CREATED` and `ATTENDEE_CREATED` actions:
  ```python
  filters = Q(action__in=["USER_CREATED", "ATTENDEE_CREATED"])
  ```
  This filter omits bulk Excel upload actions (`ATTENDEE_BULK_UPLOAD`) from the audit logs view in the admin interface.
- **Remediation:** Add `ATTENDEE_BULK_UPLOAD` to the log filter list:
  ```python
  filters = Q(action__in=["USER_CREATED", "ATTENDEE_CREATED", "ATTENDEE_BULK_UPLOAD"])
  ```

### **3. Local Host Port Configuration Mismatches**
- **Location:** `start.sh`, `start-production.sh`, and `frontend/server.js`
- **Issue:** The startup scripts announce that the frontend is active on port `3000`. However, the Next.js server configuration in `server.js` binds to port `3001`:
  ```javascript
  const port = 3001;
  ```
  Clients attempting to access the application on the announced port (`3000`) will get connection timeout errors.
- **Remediation:** Update the environment and startup configuration parameters to use a single port configuration.

### **4. Verify API Documentation Mismatch**
- **Location:** `PRODUCTION_DEPLOYMENT.md`
- **Issue:** The performance guide instructs administrators to run benchmark stress tests against the following path:
  ```bash
  https://localhost:8000/api/scanning/verify-qr/
  ```
  However, the endpoint configured in `scanning/urls.py` binds the view to:
  ```python
  path("verify/", VerifyQRView.as_view(), name="verify-qr")
  ```
  This creates a path mismatch, causing benchmark tests to return 404 errors.
- **Remediation:** Update the documentation references to use the correct API path `/api/scanning/verify/`.
