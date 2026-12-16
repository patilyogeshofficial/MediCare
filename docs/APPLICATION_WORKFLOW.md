# MediCare – Application Workflow

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`

---

## 1. Admin Workflow

Administrators authenticate via `/login` (`ROLE_ADMIN`) and land on `/admin/dashboard`, which provides sidebar-driven access to 10 operational modules (`AdminDashboard.jsx`):

```text
Login (/login)
  │
  ▼
Admin Dashboard (/admin/dashboard)
  ├── Dashboard Overview ──────► Summary KPIs (/api/admin/dashboard/summary) + Appointments table
  ├── Analytics & Reports ─────► Multi-horizon KPIs, paginated reports, CSV exports
  ├── Appointments ────────────► Global appointment tracking, status updates, reschedule approvals/rejections, delete
  ├── Patients ────────────────► Patient registry, profile updates, account activation/deactivation, EHR summary view
  ├── Doctors ─────────────────► Create doctor user + profile, edit doctor details/fees, activate/deactivate, delete
  ├── Specializations ─────────► Create, edit, and delete hospital departments (blocked if linked to doctors)
  ├── Prescriptions ───────────► View all prescriptions, revision histories, and (V2.1 staged) revoke active RX
  ├── Contact Messages ────────► Review public inquiries, mark as read, delete messages
  ├── Notifications ───────────► Admin activity feed (SSE live updates), filter/read/archive/clear-all
  └── Settings ────────────────► Update admin profile, change password, configure notification preferences
```

### Key Admin Operations
1. **Doctor Onboarding Flow:** Admin first creates a `DOCTOR` user account (`POST /api/users/doctors`), then creates the clinical doctor profile linking `userId`, `specializationId`, `licenseNumber`, `qualification`, `experienceYears`, and `consultationFee` (`POST /api/doctors`).
2. **Account Governance (`isActive`):** Admin toggles `isActive` for patients or doctors (`PATCH /api/users/{userId}/status`). Changing an `ADMIN` account's status is explicitly rejected (`403 Forbidden`).
3. **Analytics & Auditing:** Admin selects preset horizons (`ALL_TIME`, `TODAY`, `LAST_7_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`, `CUSTOM`) in `AdminAnalytics.jsx`, exports privacy-safe CSV reports, and can inspect platform audit trails via `/api/admin/audit-logs`.
4. **Prescription Safety Withdrawal (V2.1 Staged):** Instead of deleting prescriptions (`DELETE` returns `405 Method Not Allowed`), admins open `PrescriptionRevocationModal.jsx` and submit a mandatory reason (`>= 10` chars) to revoke an active `ISSUED` prescription (`POST /api/prescriptions/{id}/revoke`), triggering notifications to both the doctor and patient.

---

## 2. Doctor Workflow

Doctors log in via `/login` (`ROLE_DOCTOR`) and access `/doctor/dashboard` with five integrated workspace sections (`DoctorDashboard.jsx`):

```text
Login (/login)
  │
  ▼
Doctor Dashboard (/doctor/dashboard)
  ├── Dashboard ─────────► Today's schedule overview, confirmed queue, quick actions
  ├── My Appointments ───► Filter appointments, Confirm/Reject/Cancel/Complete, Reschedule review,
  │                        Consultation Notes, Prescriptions (Issue & V2.1 Amend), History modal
  ├── My Patients ───────► Assigned patient directory, full EHR drawer (Allergies/Conditions,
  │                        Vitals + BMI, Consultation Notes, Medical Documents, Prescriptions/Amendments)
  ├── Availability ──────► Configure 7-day schedule (start/end time, recess break, slot duration)
  └── My Profile ────────► View/update clinical profile details (qualification, experience, fee, etc.)
  (+ Notifications access via DoctorNotifications)
```

### Key Doctor Operations
1. **Schedule Configuration:** Doctor configures working days (`MONDAY`–`SUNDAY`), active toggle, shift hours (`startTime`–`endTime`), optional break window (`breakStart`–`breakEnd`), and `consultationDuration` (`PUT /api/doctor-availability/my`). If unconfigured, the system falls back to `09:00–17:00` Mon–Sat (30-min slots, `13:00–14:00` break, closed Sunday).
2. **Appointment Lifecycle Management:**
   - Reviews `PENDING` bookings and transitions them to `CONFIRMED` or `REJECTED` (or `CANCELLED`).
   - Confirming a valid non-expired hold assigns a sequential `queueNumber` for that doctor and date.
   - Marks `CONFIRMED` consultations as `COMPLETED`. Once `COMPLETED` (and especially once a prescription is issued), status transitions are locked.
3. **Consultation EHR & Prescribing:**
   - On `CONFIRMED` or `COMPLETED` appointments, records clinical consultation notes (`POST /api/medical-records/consultations`), patient vitals (`POST /api/medical-records/vitals`), allergies/conditions (`POST /api/medical-records/conditions`), and diagnostic documents (`POST /api/medical-records/documents/upload`).
   - On `COMPLETED` appointments, creates the initial prescription (`POST /api/prescriptions`) containing `diagnosis`, structured `medications` JSON array, and `instructions`, generating a unique `RX-YYYY-XXXX-XXXX` verification code.
4. **Prescription Amendment (V2.1 Staged):** If an active `ISSUED` prescription needs clinical correction, the doctor uses `PrescriptionAmendmentModal.jsx` (`POST /api/prescriptions/{id}/amend`) with a mandatory justification (`>= 10` chars), producing a new `ISSUED` version (`v+1`) while preserving and linking the prior version as `SUPERSEDED`.

---

## 3. Patient Workflow

Patients self-register via `/register` or sign in via `/login` (`ROLE_PATIENT`), landing on `/patient/dashboard` (plus dedicated `/patient/appointments/book` route):

```text
Register (/register) or Login (/login)
  │
  ▼
Patient Portal (/patient/dashboard & /patient/appointments/book)
  ├── Dashboard ─────────► Account status banner, upcoming/recent appointments, SSE notifications bell
  ├── Find Doctors ──────► Browse/search active specialists & fees -> navigate to slot booking
  ├── Book Appointment ──► Pick doctor & date -> GET /api/appointments/available-slots -> POST /api/appointments (15-min HOLD)
  ├── My Appointments ───► Track queue #, cancel PENDING/CONFIRMED, or submit reschedule request
  ├── My Prescriptions ──► View prescription cards, status badges, printable layout, open History modal
  ├── Medical History ───► Legacy consultation summary + EHR Tabs (Timeline, Allergies/Conditions,
  │                        Vitals with self-entry, Medical Documents with upload/download/delete)
  └── My Profile ────────► Update name, DOB, gender, phone, address, blood group
```

### Password Recovery Flow (Unauthenticated)
1. **Request OTP:** User submits email on `/forgot-password` (`POST /api/auth/forgot-password`). Backend enforces 60s cooldown and max 5 OTP requests/hour, stores a BCrypt-hashed 6-digit OTP valid for 5 minutes, and emails it via Gmail SMTP.
2. **Verify OTP:** User submits email + 6-digit OTP on `/verify-otp` (`POST /api/auth/verify-otp`), receiving a single-use `resetToken` (valid 10 minutes; stored as SHA-256 hash).
3. **Reset Password:** User submits email, `resetToken`, and new password (8–72 bytes) on `/reset-password` (`POST /api/auth/reset-password`). Password is BCrypt-encoded and the token is marked `isUsed = true`.

---

## 4. Important Application Processes

### 4.1 Two-Tier Concurrency & 15-Minute Hold Appointment Process
```text
Patient clicks "Book Slot"
  │
  ▼
AppointmentService.createAppointment()
  ├─ 1. pg_advisory_xact_lock("doc_<doctorId>_<date>") & lock("pat_<patientId>_<date>")
  ├─ 2. cleanupExpiredHolds(): cancel expired PENDING rows (hold_expires_at < now)
  ├─ 3. validateIntervalConflict(): verify no overlap against CONFIRMED or active holds
  ├─ 4. Save Appointment with status="PENDING", holdExpiresAt = now + 15 min
  └─ 5. Log APPOINTMENT_HOLD_CREATED + notify Patient, Doctor, and Admins
         │
         ▼
Doctor/Admin confirms within 15 minutes
  ├─ Reject with 409 CONFLICT if hold expired
  ├─ Compute MAX(queue_number) + 1 for doctor+date
  ├─ Set status="CONFIRMED", queueNumber, holdExpiresAt=null
  └─ Enforce DB partial unique indexes:
       - uq_appointments_doctor_date_queue
       - uq_appointments_doctor_date_time_confirmed
```

### 4.2 V2.1 Staged Prescription Amendment & Revocation Lifecycle
1. **Immutability Rule:** Once created, `PUT /api/prescriptions/{id}` and `DELETE /api/prescriptions/{id}` return `405 Method Not Allowed`. Clinical fields (`diagnosis`, `medications`, `instructions`, `verificationCode`, `appointmentId`, `version`, `parentPrescriptionId`) carry `updatable = false` in JPA and are protected by triggers in the staged V2.1 SQL migration.
2. **5-Step Atomic Amendment (`PrescriptionService.amendPrescription`):**
   - Acquires `PESSIMISTIC_WRITE` row lock (`findByIdForUpdate`) on the active `ISSUED` prescription.
   - Verifies doctor owns the appointment (`doctorId` match; otherwise logs `UNAUTHORIZED_AMENDMENT_ATTEMPT` and throws `403`).
   - Inserts replacement row in transient `DRAFT_AMENDMENT` status (`version = old.version + 1`, `parentPrescriptionId = old.id`) and flushes to obtain ID.
   - Transitions previous row to `SUPERSEDED` pointing `supersededById = replacement.id` and flushes.
   - Transitions replacement row from `DRAFT_AMENDMENT` to `ISSUED`, refreshes DB timestamps, writes mandatory transactional audit log (`AuditLogService.logMandatory`), and sends post-commit notifications.
3. **Revocation (`PrescriptionService.revokePrescription`):** Admin acquires `PESSIMISTIC_WRITE` lock on `ISSUED` prescription, sets `status = REVOKED`, `revocationReason`, and `revokedBy`, refreshes `revoked_at` assigned by the database trigger (`clock_timestamp()`), logs mandatory audit record, and notifies doctor/patient post-commit.

### 4.3 Hybrid EHR Document Storage Process
When uploading a medical document (`POST /api/medical-records/documents/upload`):
1. Validates non-empty file, `<= 10 MB`, and MIME allowlist (`application/pdf`, `image/png`, `image/jpeg`, `image/jpg`, `image/webp`).
2. Writes file to `${UPLOAD_DIR}/{patientId}/{uuid}_{safeName}` on local disk.
3. Saves metadata row in `medical_documents` and raw binary payload (`byte[]`) in `medical_document_contents` inside the same database transaction.
4. On download (`GET /api/medical-records/documents/{id}/download`), reads from `medical_document_contents` if present (or local filesystem fallback), logs `DOCUMENT_DOWNLOADED`, and streams the file with `Content-Disposition: attachment`.
5. On delete (`DELETE /api/medical-records/documents/{id}`), performs **soft deletion** (`isActive = false`, `deletedAt`, `deletedBy`) while preserving physical metadata and binary content.

### 4.4 Public Prescription Verification Process
- Public callers submit a verification code via landing widget (`VerifyPrescriptionSection.jsx`) or `/verify-prescription`.
- `PrescriptionService.verifyPrescriptionPublic()` applies `RateLimiterService` (10 requests/minute per socket IP; throws `429 Too Many Requests` if exceeded).
- Looks up normalized uppercase code (`DRAFT_AMENDMENT` treated as not found), records audit log (`PUBLIC_VERIFICATION_ATTEMPT`), and returns `PublicPrescriptionVerificationDTO` containing authenticity validity, date, doctor name/license, specialization, status (`ISSUED`, `SUPERSEDED`, `REVOKED`), version, replacement code (if superseded), and advisory notice—strictly omitting patient name, diagnosis, and medications.

### 4.5 Account Deactivation Policy (`isActive = false`)
- Deactivated `DOCTOR` or `PATIENT` users can still log in (`CustomUserDetailsService` leaves `enabled = true`) and inspect historical appointments, EHR summaries, and prescriptions in read-only mode.
- Service-layer write operations (booking, cancelling, rescheduling, profile edits, availability updates, issuing/amending prescriptions, EHR uploads/deletions, password resets) explicitly check `user.getIsActive()` / `doctor.getIsActive()` and reject deactivated callers with `403 Forbidden`.
