# MediCare – Frontend Documentation

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`  
**Frontend Root:** `frontend/`

---

## 1. React Project Structure

The frontend application is built with **React `19.3.1`**, **Vite `8.3.5`**, **Tailwind CSS `4.3.4`** (`@tailwindcss/vite`), **React Router `7.18.5`**, and **Axios `1.21.0`**:

```text
frontend/
├── index.html
├── package.json
├── vite.config.js                      # @vitejs/plugin-react + @tailwindcss/vite
├── vercel.json                         # SPA rewrite rule: /(.*) -> /index.html
├── .oxlintrc.json                      # Oxlint configuration
├── public/                             # Static brand icons & favicon assets
└── src/
    ├── main.jsx                        # Entry point: BrowserRouter -> AuthProvider -> App
    ├── App.jsx                         # Route tree + Skip Link + Toaster + ScrollToTop
    ├── App.css
    ├── index.css                       # @import "tailwindcss", WCAG 2.2 AA focus & print styles
    ├── assets/                         # Hero & vector assets
    ├── context/
    │   └── AuthContext.jsx             # AuthProvider + useAuth() backed by localStorage
    ├── data/
    │   ├── doctors.js                  # Static showcase doctor fallback metadata
    │   └── services.js                 # Healthcare & medical service details metadata
    ├── services/
    │   ├── api.js                      # Axios instance + Bearer JWT request interceptor
    │   └── notificationStream.js       # Fetch-based SSE client with exponential backoff
    ├── components/
    │   ├── Navbar.jsx                  # Responsive public header & role dashboard link
    │   ├── Footer.jsx                  # Site footer
    │   ├── ProtectedRoute.jsx          # Role-guarded React Router Outlet wrapper
    │   ├── ScrollToTop.jsx             # Route-change scroll reset
    │   ├── ui/
    │   │   ├── AccessibleModal.jsx     # Focus-trapping modal (ARIA, Escape, restore focus)
    │   │   ├── ConfirmationDialog.jsx  # Reusable destructive/confirm prompt modal
    │   │   ├── EmptyState.jsx          # Standardized empty collection state
    │   │   ├── SkeletonLoader.jsx      # Animated loading placeholders
    │   │   └── StatusBadge.jsx         # Status pill styling helper
    │   └── prescriptions/              # V2.1 staged prescription workflow modals & badge
    │       ├── PrescriptionAmendmentModal.jsx
    │       ├── PrescriptionHistoryModal.jsx
    │       ├── PrescriptionRevocationModal.jsx
    │       └── PrescriptionStatusBadge.jsx
    ├── sections/                       # 13 landing-page sections rendered by HomePage.jsx
    │   ├── Hero.jsx
    │   ├── StatsCounter.jsx
    │   ├── About.jsx
    │   ├── Specialities.jsx
    │   ├── Doctors.jsx
    │   ├── VerifyPrescriptionSection.jsx
    │   ├── HealthcareServices.jsx
    │   ├── WhyChooseUs.jsx
    │   ├── MedicalTeam.jsx
    │   ├── HowItWorks.jsx
    │   ├── Testimonials.jsx
    │   ├── FAQ.jsx
    │   └── Contact.jsx
    └── pages/                          # 29 route pages & dashboard portal modules
```

---

## 2. Components and Pages

### 2.1 Reusable & Domain Components (`src/components/`)
- **Layout & Navigation:** `Navbar.jsx` (smooth section scrolling on `/` or cross-route navigation, role-aware dashboard link, logout trigger), `Footer.jsx`, `ScrollToTop.jsx`, `ProtectedRoute.jsx`.
- **Accessibility & UI Primitives (`src/components/ui/`):**
  - `AccessibleModal.jsx`: Implements dialog ARIA roles, `Tab` / `Shift+Tab` keyboard focus trapping, `Escape` dismissal, stable callback refs (`onCloseRef`), and focus restoration to the triggering element.
  - `ConfirmationDialog.jsx`: Accessible confirmation dialog used across administrative and clinical actions.
  - `StatusBadge.jsx`, `SkeletonLoader.jsx`, `EmptyState.jsx`: Consistent status indicators, cold-start loading skeletons, and empty states.
- **Prescription V2.1 Components (`src/components/prescriptions/`):**
  - `PrescriptionStatusBadge.jsx`: Renders status badges (`ISSUED`, `SUPERSEDED`, `REVOKED`) alongside version tags.
  - `PrescriptionAmendmentModal.jsx`: Doctor modal pre-populating diagnosis/medications/instructions and enforcing mandatory amendment reason (`>= 10` chars).
  - `PrescriptionRevocationModal.jsx`: Admin modal enforcing mandatory revocation reason (`>= 10` chars) to replace hard deletes.
  - `PrescriptionHistoryModal.jsx`: Displays chronological multi-version lineage, reasons, timestamps, doctor info, and verification codes.

### 2.2 Pages Inventory (`src/pages/` — 29 files)

#### Public & Authentication Pages (12 pages)
- `HomePage.jsx`: Redirects already-authenticated users to their role dashboard; otherwise loads `/public/stats` and renders the 13 modular sections inside `<main id="main-content">`.
- `Login.jsx`: Email/password authentication with `location.state?.from` redirect preservation and role-based routing.
- `Register.jsx`: Patient self-registration form.
- `ForgotPassword.jsx`, `VerifyOtp.jsx`, `ResetPassword.jsx`: 3-step email OTP password recovery flow.
- `AllDoctors.jsx`: Searchable/filterable public doctor directory backed by `GET /api/doctors`.
- `AllServices.jsx`, `ServiceDetails.jsx`, `HealthcareServiceDetails.jsx`: Clinical service showcase pages.
- `PrescriptionVerification.jsx`: Standalone public lookup page for verifying `RX-YYYY-XXXX-XXXX` codes (including V2.1 `ISSUED`, `SUPERSEDED`, and `REVOKED` advisory banners).

#### Admin Portal Pages (`AdminDashboard.jsx` shell + 9 sub-pages)
- `AdminDashboard.jsx`: Executive dashboard summary, sidebar state (`activeMenu`), SSE admin notifications, and switcher across:
  - `AdminAnalytics.jsx`: KPI dashboard, date filters (`ALL_TIME`, `TODAY`, `LAST_7_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`, `CUSTOM`), paginated tables, CSV export triggers.
  - `AdminAppointments.jsx`: Global appointment registry, status overrides, reschedule approvals/rejections, and deletion.
  - `AdminPatients.jsx`: Patient directory, profile editing, activation/deactivation, and EHR inspection.
  - `AdminDoctors.jsx`: Doctor account + profile onboarding, profile editing, activation/deactivation, and deletion.
  - `AdminSpecializations.jsx`: Department CRUD with guardrails against deleting specializations assigned to doctors.
  - `AdminPrescriptions.jsx`: Global prescription oversight with search, status badges, `PrescriptionHistoryModal`, and V2.1 `PrescriptionRevocationModal`.
  - `AdminContactMessages.jsx`: Public inquiry inbox, read tracking, and deletion.
  - `AdminNotifications.jsx`: Categorized admin alerts with unread/archive controls.
  - `AdminSettings.jsx`: Admin profile edit, password change, and notification preference toggles.

#### Doctor Portal Pages (`DoctorDashboard.jsx` shell + 5 sub-pages)
- `DoctorDashboard.jsx`: Clinical overview + sidebar tabs (`Dashboard`, `My Appointments`, `My Patients`, `My Profile`, `Availability`, notifications):
  - `DoctorAppointments.jsx`: Confirmed queue & appointment table, Confirm/Reject/Cancel/Complete controls, consultation notes modal, prescription creation/view modal, V2.1 `PrescriptionAmendmentModal`, and `PrescriptionHistoryModal`.
  - `DoctorPatients.jsx`: Assigned patient list and full EHR workspace (allergies/conditions, vitals + BMI, consultation notes, persistent document upload/download/delete, prescription issue/amend/history).
  - `DoctorAvailability.jsx`: Weekly schedule, recess break, and slot duration editor.
  - `DoctorProfile.jsx`: Doctor profile editor.
  - `DoctorNotifications.jsx`: Real-time alerts & notification management.

#### Patient Portal Pages (2 route pages)
- `PatientDashboard.jsx`: Multi-section portal (`Dashboard`, `My Appointments`, `Find Doctors`, `My Prescriptions`, `Medical History`, `My Profile`), inactive account banner, printable prescription receipts, EHR timeline + self-recorded vitals/conditions/documents, SSE notifications, and V2.1 `PrescriptionStatusBadge` / `PrescriptionHistoryModal`.
- `AppointmentBooking.jsx`: Dedicated interactive slot booking workflow fetching live `/appointments/available-slots` and reserving 15-minute `PENDING` holds.

---

## 3. Routing

Routing is wrapped in `<BrowserRouter>` inside `frontend/src/main.jsx` and declared in `frontend/src/App.jsx`:

| Route Path | Component | Access Rule |
| :--- | :--- | :--- |
| `/` | `HomePage` | Public (auto-redirects authenticated users to role dashboard) |
| `/login` | `Login` | Public |
| `/register` | `Register` | Public |
| `/forgot-password` | `ForgotPassword` | Public |
| `/verify-otp` | `VerifyOtp` | Public |
| `/reset-password` | `ResetPassword` | Public |
| `/doctors` | `AllDoctors` | Public |
| `/verify-prescription` | `PrescriptionVerification` | Public |
| `/services/:serviceSlug` | `ServiceDetails` | Public |
| `/healthcare-services` | `AllServices` | Public |
| `/healthcare-services/:serviceSlug` | `HealthcareServiceDetails` | Public |
| `/admin/dashboard` | `AdminDashboard` | `ProtectedRoute` (`allowedRoles={["ADMIN"]}`) |
| `/doctor/dashboard` | `DoctorDashboard` | `ProtectedRoute` (`allowedRoles={["DOCTOR"]}`) |
| `/patient/dashboard` | `PatientDashboard` | `ProtectedRoute` (`allowedRoles={["PATIENT"]}`) |
| `/patient/appointments/book` | `AppointmentBooking` | `ProtectedRoute` (`allowedRoles={["PATIENT"]}`) |

`ProtectedRoute.jsx` checks `useAuth().isAuthenticated` (redirecting unauthenticated users to `/login` with `state={{ from: location }}`) and verifies `allowedRoles.includes(user?.role)` (redirecting mismatched roles to `/`). Vercel SPA fallback is configured in `frontend/vercel.json` to rewrite all paths to `/index.html`.

---

## 4. State and Context Management

- **Global Authentication State (`src/context/AuthContext.jsx`):**
  - Persists `{ token, tokenType, user: { userId, fullName, email, role, isActive } }` in `localStorage` under the key `"medicare_auth"`.
  - Exposes `user`, `token`, `isAuthenticated`, `login(credentials)`, `register(userData)`, `logout()`, and `updateUser(updatedUser)` via `useAuth()`.
  - Safely resets malformed `localStorage` payloads inside `getStoredAuth()`.
- **Portal & Component State:** Each role shell (`AdminDashboard`, `DoctorDashboard`, `PatientDashboard`) manages navigation tabs (`activeMenu`), fetched collections, loading/error states, and modal selections with React hooks (`useState`, `useEffect`, `useMemo`, `useRef`). Notice there is no Redux or external global store.

---

## 5. Axios Configuration (`frontend/src/services/api.js`)

```javascript
const apiBaseUrl = (
  import.meta.env.VITE_API_BASE_URL || "http://localhost:8080/api"
).replace(/\/+$/, "");

const api = axios.create({
  baseURL: apiBaseUrl,
  headers: {
    "Content-Type": "application/json",
  },
});
```

- **Request Interceptor:** Reads `localStorage.getItem("medicare_auth")`, parses JSON, and sets `config.headers.Authorization = "Bearer " + authData.token` on every request; clears corrupted JSON on parse error.
- **Observed Code Characteristics:**
  - `api.js` does **not** define a global response interceptor (HTTP `401`/`403` responses are handled in individual page/component `catch` blocks such as `Login.jsx`).
  - `api.js` does **not** specify a custom `timeout` property on `axios.create`.

---

## 6. API Integration

- **Standard JSON Endpoints:** Pages call `api.get()`, `api.post()`, `api.put()`, `api.patch()`, and `api.delete()` using relative resource paths (e.g., `/appointments/my`, `/prescriptions/${id}/amend`).
- **Multipart File Upload & Binary Download:** EHR document uploads send `FormData` with `multipart/form-data`, and downloads use `responseType: "blob"` to stream binary files stored in `medical_document_contents`.
- **CSV Analytics Export:** `AdminAnalytics.jsx` requests `GET /admin/analytics/export/*` as blob data for client-side download.
- **SSE Live Notifications (`notificationStream.js`):** Connects to `/notifications/stream` or `/admin/notifications/stream` via native `fetch()`, parses `CONNECT`, `NOTIFICATION`, and `HEARTBEAT` SSE events from `response.body.getReader()`, and reconnects with `1.5x` exponential backoff (`3s` to `30s` max).
