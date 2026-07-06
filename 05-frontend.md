# 05 — Frontend Subsystem

The frontend is a web-based client application built using **Next.js** (version 16.1.6) and structured with the **App Router** framework. It provides a dashboard interface for administrators and a responsive, high-frequency camera-scanning viewport for devices in the field.

---

## 📱 Page & Layout Hierarchies

The frontend layout routing isolates user workspaces based on their authenticated role:

### **1. Public Workspace**
- **`/login` ([page.tsx](file:///c:/Users/kakka/OneDrive/Desktop/MIT%20Projects/scannernew/frontend/app/login/page.tsx)):** A minimal input card form that collects username/password, clears stale tokens, requests authentication from the backend, and registers JWT details in local storage.

### **2. Authenticated Workspace (`/dashboard/`)**
The root dashboard layout acts as a gatekeeper using React's `useEffect` hooks:
```typescript
useEffect(() => {
  if (!isAuthenticated()) {
    router.push("/login");
    return;
  }
  const role = getRole();
  setRole(role);
}, [router]);
```

- **Scanner Workspace:**
  If the authenticated user's role is `SCANNER`, the dashboard layout completely bypasses the navigation sidebar, footer, and margins. It renders the viewport in a fullscreen container, optimized for mobile devices.
- **Admin Workspace:**
  If the role is `ADMIN`, the layout displays a left sidebar containing links to all event management, data import, user creation, and audit logging views.

---

## 📷 Scanner Engine: `@zxing/browser` Integration

The camera module in `/dashboard/scanner` coordinates live QR captures:

### **1. Back Camera Autodetect**
The scanner queries the device's camera hardware, filtering for rear-facing lenses (often labeled "back", "rear", or "environment") to override front-facing selfie lenses:
```typescript
const backCamera = videoDevices.find(device => 
  device.label.toLowerCase().includes('back') ||
  device.label.toLowerCase().includes('rear') ||
  device.label.toLowerCase().includes('environment')
) || videoDevices[videoDevices.length - 1];
```

### **2. Continuous Decoding Loop**
Using the `BrowserQRCodeReader` instance, the app binds the camera stream to a standard `<video>` tag. A loop decodes frames continuously in a background process:
```typescript
await codeReader.decodeFromVideoDevice(
  backCamera.deviceId,
  videoRef.current!,
  (result, error) => {
    if (result && isScanningRef.current) {
      const qrData = result.getText();
      handleScan(qrData);
    }
  }
);
```

### **3. Mobile Vibration Notifications**
To give immediate physical feedback to the user on physical scanner devices, the app calls the browser's hardware **Vibration API**:
- **Initial Detect:** `100ms` quick pulse.
- **Success Verification:** `300ms` single long vibration.
- **Verification Error / Already Scanned:** `[200, 100, 200]` double vibration pulse.

---

## 🛠 Reusable Components & UI Architecture

The UI uses Tailwind CSS (version 4) utility styling coupled with **shadcn/ui** components. 
- **`badge.tsx`**: Used to display roles (e.g. `ADMIN` or `SCANNER`).
- **`button.tsx`**: Custom-styled interactive buttons featuring hover transition styles.
- **`card.tsx`**: Panel wrapper used to organize forms and layout sections.
- **`input.tsx`**: Native form input wrappers with consistent ring-border focus styles.
- **`table.tsx`**: Standard tabular list wrapper featuring header rows and cell padding configurations.

---

## 📦 Core Frontend Dependencies

The package definitions in `package.json` list the client dependencies:

- **`next (16.1.6)`**: Core Next.js React framework.
- **`react (19.2.3)` & `react-dom (19.2.3)`**: UI renderer library.
- **`@zxing/browser (0.1.5)` & `@zxing/library (0.21.3)`**: Zebra Crossing multi-format QR/barcode scanning engine.
- **`axios (1.13.4)`**: Promise-based HTTP client.
- **`lucide-react (0.563.0)`**: Clean SVG icons pack.
- **`class-variance-authority (0.7.1)` & `clsx (2.1.1)`**: CSS class compilers.
- **`tailwind-merge (3.4.0)`**: Resolves Tailwind utility conflicts.
