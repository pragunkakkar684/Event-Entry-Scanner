# 15 — Core Feature Audit & Breakdown

This document provides a technical audit of the core operations of the application, analyzing processing steps, validation logic, failure cases, and dependencies.

---

## 🎟 Feature 1: QR Verification & Check-in

### **1. Description and Objective**
Automates attendee check-in by scanning encrypted QR codes via client browser cameras, validating profiles, and logging successful check-ins.

### **2. Technical Workflow**
1. **QR Scan:** The scanner app captures an encrypted QR code using the client device camera.
2. **REST POST:** The client submits a POST request to `/api/scanning/verify/` containing the encrypted payload.
3. **Decryption:** The backend decrypts the payload using its configured AES key. If decryption fails, the check-in is rejected:
   - **Reason:** Invalid QR.
   - **Status:** 400 Bad Request.
4. **Attendee Validation:** Queries the database for the attendee record by `delegate_id`. If not found, the request is rejected:
   - **Reason:** Attendee not found.
5. **Event Active Validation:** Verifies that the attendee's parent event is active (`is_active = True`). If inactive, the request is rejected:
   - **Reason:** Event inactive.
6. **Double-Scan Protection:** Checks for existing scans by writing the encrypted payload to the unique `qr_fingerprint` index in the `scan_records` collection.
   - If the save succeeds, the check-in is confirmed and an audit log is written.
   - If the save fails with a duplicate key error, the check-in is rejected:
     - **Reason:** QR already scanned.

### **3. Failure Scenarios & Edge Cases**
- **Offline Subnets:** If client devices lose network connectivity, request submissions fail. Scanners must remain within WiFi range.
- **Clock Drift:** If host and database server clocks drift, log timestamps will mismatch. Servers should sync with network time protocols (NTP).

---

## 📁 Feature 2: Excel Bulk Attendee Import

### **1. Description and Objective**
Enables admins to seed the attendee database by uploading Excel worksheets, reducing manual data entry overhead.

### **2. Technical Workflow**
1. **Upload Request:** Admin uploads an Excel file (`.xlsx`) via the dashboard interface.
2. **Format Validation:** The API validates that the file has a `.xlsx` extension.
3. **Header Check:** Checks that the sheet contains the expected headers:
   - `name`
   - `delegate_id`
   - `mobile_number`
   - `number_of_tickets_purchased`
   - `event_day`
4. **Parser Processing:** The script normalizes values and maps rows to attendee models. Empty cells or malformed rows are skipped.
5. **Event Matching:** Ensures all rows in the spreadsheet are associated with the **same event name**. If mismatching event names are found, the upload is rejected.
6. **Overwrite Database state:** Finds the matching event, deletes existing attendee records associated with it, and saves the new list:
   - **Cleanup:** `Attendee.objects(event=event).delete()`
   - **Saves:** Iterates and saves new attendee models.
7. **Audit Log:** Creates an audit log entry for the bulk upload:
   - **Action:** `ATTENDEE_BULK_UPLOAD`

### **3. Failure Scenarios & Edge Cases**
- **Event Mismatches:** If the event name specified in the Excel sheet does not exist in MongoDB, the upload will fail.
- **Large Dataset Timeouts:** Large Excel files (5,000+ rows) can block execution threads and trigger gateway timeouts.
  - **Workaround:** Split large attendee lists into smaller batches.
- **Corrupt File Uploads:** Uploading empty spreadsheets or files with missing columns will fail validation checks.
