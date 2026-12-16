# MediCare – API Documentation

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`  
**Local Base URL:** `http://localhost:8080` (`REST` endpoints under `/api/**`)

---

## General Conventions

- **Authentication Header:** Protected endpoints require `Authorization: Bearer <JWT_TOKEN>`.
- **Error Responses:** Services and controllers raise `ResponseStatusException` (plus Bean Validation `@Valid` returning `400 Bad Request` and Spring Security returning `401 Unauthorized` / `403 Forbidden`). Common error status codes observed across controllers/services:
  - `400 Bad Request` — Validation errors, malformed/invalid parameters, invalid status transitions, expired tokens/OTPs, file format/size violations.
  - `401 Unauthorized` — Missing, malformed, or expired JWT bearer token.
  - `403 Forbidden` — Insufficient role, IDOR ownership violation, deactivated account write block, or admin status modification attempt.
  - `404 Not Found` — Missing user, patient, doctor, appointment, prescription, document, specialization, message, or notification.
  - `405 Method Not Allowed` — Staged V2.1 `PUT /api/prescriptions/{id}` and `DELETE /api/prescriptions/{id}` immutability rejections.
  - `409 Conflict` — Duplicate email/license/specialization, scheduling interval conflict, expired booking hold, prescription already issued, or non-ISSUED amendment/revocation attempt.
  - `429 Too Many Requests` — Public prescription verification rate limit (`> 10` req/min per IP).

---

## 1. Health & Public Discovery APIs

### `HomeController` (`/`)
| Method | Endpoint | Auth | Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | `200 OK`: `{"project":"MediCare","message":"Healthcare Administration Console is running!","status":"UP"}` |

### `PublicStatsController` (`/api/public/stats`)
| Method | Endpoint | Auth | Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/public/stats` | Public | `200 OK`: `{"activeDoctorsCount", "activeSpecializationsCount", "completedAppointmentsCount", "registeredPatientsCount"}` |

### `PublicPrescriptionController` (`/api/public/prescriptions`)
| Method | Endpoint | Auth | Parameters | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/public/prescriptions/verify/{code}` | Public (Rate-limited) | Path: `code` | `200 OK` `PublicPrescriptionVerificationDTO` (`valid`, `verificationCode`, `prescribedDate`, `doctorName`, `doctorLicenseNumber`, `specializationName`, `hospitalName`, `status`, `disclaimer`, `message`, plus staged V2.1 `version`, `supersededByCode`, `revokedDate`, `advisoryNotice`); `429` if limit exceeded |
| `GET` | `/api/public/prescriptions/verify` | Public (Rate-limited) | Query: `code` (optional, default `""`) | Same as above |

---

## 2. Authentication & Password Reset APIs

### `AuthController` (`/api/auth`)
| Method | Endpoint | Auth | Request Payload (`@Valid`) | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | `RegisterRequestDTO`: `fullName` (required, max 150), `email` (required, valid email, max 150), `password` (required, 8–72 chars) | `201 Created`: `AuthResponseDTO` (`token`, `tokenType`, `userId`, `fullName`, `email`, `role`, `isActive`); `409` on duplicate email |
| `POST` | `/api/auth/login` | Public | `LoginRequestDTO`: `email` (required), `password` (required) | `200 OK`: `AuthResponseDTO`; `401` on invalid credentials |

### `PasswordResetController` (`/api/auth`)
| Method | Endpoint | Auth | Request Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/forgot-password` | Public | `{"email": "..."}` | `200 OK`: `"If the account exists, a password reset OTP has been sent to the registered email."` |
| `POST` | `/api/auth/verify-otp` | Public | `{"email": "...", "otp": "123456"}` | `200 OK`: `{"message": "...", "resetToken": "..."}` or `400 Bad Request` (`"Invalid or expired OTP."`) |
| `POST` | `/api/auth/reset-password` | Public | `{"email": "...", "resetToken": "...", "newPassword": "..."}` | `200 OK`: `"Password reset successfully..."` or `400 Bad Request` |

---

## 3. Users, Doctors, Patients & Specializations APIs

### `UserController` (`/api/users`)
| Method | Endpoint | Auth | Request Payload / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/users` | `ADMIN` | — | `200 OK`: `List<UserResponseDTO>` |
| `POST` | `/api/users/doctors` | `ADMIN` | `CreateDoctorAccountRequestDTO`: `fullName`, `email`, `password` (8–72) | `201 Created`: `UserResponseDTO`; `409` duplicate email |
| `PATCH` | `/api/users/{userId}/status` | `ADMIN` | `UpdateUserStatusRequestDTO`: `{"isActive": true\|false}` | `200 OK`: `UserResponseDTO`; `403` if targeting `ADMIN` |

### `SpecializationController` (`/api/specializations`)
| Method | Endpoint | Auth | Request Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/specializations` | Public | — | `200 OK`: `List<Specialization>` |
| `GET` | `/api/specializations/{id}` | Public | Path: `id` | `200 OK`: `Specialization` |
| `POST` | `/api/specializations` | `ADMIN` | `SpecializationDTO`: `specializationName` (2–100), `description` (max 500) | `201 Created`: `Specialization` |
| `PUT` | `/api/specializations/{id}` | `ADMIN` | `SpecializationDTO` | `200 OK`: `Specialization` |
| `DELETE` | `/api/specializations/{id}` | `ADMIN` | Path: `id` | `204 No Content`; `409` if assigned to doctors |

### `DoctorController` (`/api/doctors`)
| Method | Endpoint | Auth | Parameters / Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/doctors` | Public (Admin sees inactive optionally) | Query: `includeInactive` (`Boolean`, admin only) | `200 OK`: `List<PublicDoctorResponseDTO>` |
| `GET` | `/api/doctors/{doctorId}` | `ADMIN`, `DOCTOR`, `PATIENT` | Path: `doctorId` | `200 OK`: `PublicDoctorResponseDTO` (if patient) or `DoctorResponseDTO` |
| `GET` | `/api/doctors/me` | `DOCTOR` | — | `200 OK`: `DoctorResponseDTO` |
| `POST` | `/api/doctors` | `ADMIN` | `DoctorRequestDTO`: `userId`, `specializationId`, `licenseNumber`, `qualification`, `experienceYears`, `consultationFee` | `201 Created`: `DoctorResponseDTO` |
| `PUT` | `/api/doctors/{doctorId}` | `ADMIN`, `DOCTOR` | `DoctorRequestDTO` | `200 OK`: `DoctorResponseDTO` |
| `PUT` | `/api/doctors/{doctorId}/admin` | `ADMIN` | `AdminDoctorUpdateDTO`: `fullName`, `email`, `specializationId`, `licenseNumber`, `qualification`, `experienceYears`, `consultationFee` | `200 OK`: `DoctorResponseDTO` |
| `DELETE` | `/api/doctors/{doctorId}` | `ADMIN` | Path: `doctorId` | `204 No Content` |

### `DoctorAvailabilityController` (`/api/doctor-availability`)
| Method | Endpoint | Auth | Request Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/doctor-availability/my` | `DOCTOR` | — | `200 OK`: `List<DoctorAvailabilityResponseDTO>` |
| `PUT` | `/api/doctor-availability/my` | `DOCTOR` | `List<DoctorAvailabilityRequestDTO>` (`dayOfWeek`, `available`, `startTime`, `endTime`, `breakStart`, `breakEnd`, `consultationDuration`) | `200 OK`: `List<DoctorAvailabilityResponseDTO>` |

### `PatientController` (`/api/patients`)
| Method | Endpoint | Auth | Request Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/patients` | `ADMIN` | — | `200 OK`: `List<PatientResponseDTO>` |
| `GET` | `/api/patients/{patientId}` | `ADMIN` | Path: `patientId` | `200 OK`: `PatientResponseDTO` |
| `POST` | `/api/patients` | `ADMIN` | `PatientRequestDTO`: `userId`, `dateOfBirth`, `gender`, `phone`, `address`, `bloodGroup` | `201 Created`: `PatientResponseDTO` |
| `PUT` | `/api/patients/{patientId}` | `ADMIN` | `AdminPatientUpdateDTO` (`fullName`, `email`, `dateOfBirth`, `gender`, `phone`, `address`, `bloodGroup`) | `200 OK`: `PatientProfileResponseDTO` |
| `DELETE` | `/api/patients/{patientId}` | `ADMIN` | Path: `patientId` | `204 No Content` |
| `GET` | `/api/patients/my-profile` | `PATIENT` | — | `200 OK`: `PatientProfileResponseDTO` |
| `PUT` | `/api/patients/my-profile` | `PATIENT` | `PatientProfileUpdateDTO` | `200 OK`: `PatientProfileResponseDTO` |

---

## 4. Appointments APIs (`AppointmentController` — `/api/appointments`)

| Method | Endpoint | Auth | Parameters / Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/appointments/my` | `DOCTOR`, `PATIENT` | — | `200 OK`: `List<AppointmentResponseDTO>` (role-scoped) |
| `GET` | `/api/appointments` | `ADMIN` | — | `200 OK`: `List<AppointmentResponseDTO>` |
| `GET` | `/api/appointments/{appointmentId}` | `ADMIN` | Path: `appointmentId` | `200 OK`: `AppointmentResponseDTO` |
| `GET` | `/api/appointments/patient/{patientId}` | `ADMIN` | Path: `patientId` | `200 OK`: `List<AppointmentResponseDTO>` |
| `GET` | `/api/appointments/doctor/{doctorId}` | `ADMIN` | Path: `doctorId` | `200 OK`: `List<AppointmentResponseDTO>` |
| `GET` | `/api/appointments/my-patients` | `DOCTOR` | — | `200 OK`: `List<DoctorPatientResponseDTO>` |
| `GET` | `/api/appointments/available-slots` | Authenticated | Query: `doctorId` (Long), `date` (`YYYY-MM-DD`) | `200 OK`: `List<AvailableSlotDTO>` (`slotTime`, `endTime`, `available`, `reason`) |
| `POST` | `/api/appointments` | `PATIENT` | `AppointmentRequestDTO` (`doctorId`, `appointmentDate`, `appointmentTime`, `reason`; optional `patientId`) | `201 Created`: `AppointmentResponseDTO` (`PENDING` + 15-min `holdExpiresAt`); `409` on overlap |
| `PUT` | `/api/appointments/{appointmentId}` | `ADMIN` | `AppointmentRequestDTO` | `200 OK`: `AppointmentResponseDTO` |
| `PATCH` | `/api/appointments/{appointmentId}/status` | `ADMIN`, `DOCTOR` | Query `status` and/or body `AppointmentStatusUpdateDTO` (`status`, `cancellationReason`) | `200 OK`: `AppointmentResponseDTO` |
| `PATCH` | `/api/appointments/{appointmentId}/cancel` | `PATIENT` | Optional `AppointmentStatusUpdateDTO` (`cancellationReason`) | `200 OK`: `AppointmentResponseDTO` |
| `POST` | `/api/appointments/{appointmentId}/reschedule-request` | `PATIENT` | `RescheduleRequestDTO` (`requestedDate`, `requestedTime`, `reason`) | `200 OK`: `AppointmentResponseDTO` |
| `PATCH` | `/api/appointments/{appointmentId}/reschedule-approve` | `DOCTOR`, `ADMIN` | Path: `appointmentId` | `200 OK`: `AppointmentResponseDTO` |
| `PATCH` | `/api/appointments/{appointmentId}/reschedule-reject` | `DOCTOR`, `ADMIN` | Optional JSON `{"reason": "..."}` | `200 OK`: `AppointmentResponseDTO` |
| `DELETE` | `/api/appointments/{appointmentId}` | `ADMIN` | Path: `appointmentId` | `204 No Content` |

---

## 5. Prescriptions APIs (`PrescriptionController` — `/api/prescriptions`)

*(Includes staged V2.1 endpoints/updates in the `develop` working tree.)*

| Method | Endpoint | Auth | Parameters / Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/prescriptions/my` | `PATIENT` | — | `200 OK`: `List<PrescriptionResponseDTO>` |
| `GET` | `/api/prescriptions` | `ADMIN` | — | `200 OK`: `List<PrescriptionResponseDTO>` |
| `GET` | `/api/prescriptions/{prescriptionId}` | `ADMIN`, `DOCTOR`, `PATIENT` | Path: `prescriptionId` | `200 OK`: `PrescriptionResponseDTO` |
| `GET` | `/api/prescriptions/appointment/{appointmentId}` | `ADMIN`, `DOCTOR`, `PATIENT` | Path: `appointmentId` | `200 OK`: `PrescriptionResponseDTO` |
| `GET` | `/api/prescriptions/{prescriptionId}/history` | `ADMIN`, `DOCTOR`, `PATIENT` | Path: `prescriptionId` *(Staged V2.1)* | `200 OK`: `List<PrescriptionHistoryResponseDTO>` |
| `GET` | `/api/prescriptions/appointment/{appointmentId}/history` | `ADMIN`, `DOCTOR`, `PATIENT` | Path: `appointmentId` *(Staged V2.1)* | `200 OK`: `List<PrescriptionHistoryResponseDTO>` |
| `GET` | `/api/prescriptions/patient/{patientId}` | `ADMIN`, `DOCTOR` | Path: `patientId` | `200 OK`: `List<PrescriptionResponseDTO>` |
| `GET` | `/api/prescriptions/my-doctor` | `DOCTOR` | — | `200 OK`: `List<PrescriptionResponseDTO>` |
| `GET` | `/api/prescriptions/appointment/{appointmentId}/my` | `DOCTOR` | Path: `appointmentId` | `200 OK`: `Boolean` |
| `POST` | `/api/prescriptions` | `DOCTOR` | `PrescriptionRequestDTO`: `appointmentId`, `diagnosis`, `medications` (JSON string array), `instructions` | `201 Created`: `PrescriptionResponseDTO` |
| `POST` | `/api/prescriptions/{prescriptionId}/amend` | `DOCTOR` | `PrescriptionAmendmentRequestDTO`: `amendmentReason` (10–1000), `diagnosis`, `medications`, `instructions` *(Staged V2.1)* | `201 Created`: `PrescriptionResponseDTO` (`version + 1`, `ISSUED`) |
| `POST` | `/api/prescriptions/{prescriptionId}/revoke` | `ADMIN` | `PrescriptionRevocationRequestDTO`: `reason` (10–1000) *(Staged V2.1)* | `200 OK`: `PrescriptionResponseDTO` (`REVOKED`) |
| `PUT` *(Deprecated)* | `/api/prescriptions/{prescriptionId}` | `ADMIN` | `PrescriptionRequestDTO` | `405 Method Not Allowed` *(Staged V2.1 immutability enforcement)* |
| `DELETE` *(Deprecated)* | `/api/prescriptions/{prescriptionId}` | `ADMIN` | Path: `prescriptionId` | `405 Method Not Allowed` *(Staged V2.1 immutability enforcement)* |

---

## 6. Medical Records (EHR) & Medical History APIs

### `MedicalRecordController` (`/api/medical-records`)
| Method | Endpoint | Auth | Payload / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/medical-records/my` | `PATIENT` | — | `200 OK`: `PatientEhrSummaryResponseDTO` |
| `GET` | `/api/medical-records/patient/{patientId}` | `DOCTOR`, `ADMIN` | Path: `patientId` | `200 OK`: `PatientEhrSummaryResponseDTO` |
| `POST` | `/api/medical-records/consultations` | `DOCTOR` | `ConsultationRecordRequestDTO`: `appointmentId`, `patientId`, `symptoms`, `clinicalObservations`, `diagnosis`, `treatmentPlan`, `followUpRecommendation`, `consultationNotes` | `201 Created`: `ConsultationRecordResponseDTO` |
| `PUT` | `/api/medical-records/consultations/{recordId}` | `DOCTOR` | `ConsultationRecordRequestDTO` | `200 OK`: `ConsultationRecordResponseDTO` |
| `POST` | `/api/medical-records/vitals` | `PATIENT`, `DOCTOR`, `ADMIN` | `PatientVitalDTO` (`patientId`, vitals metrics, optional `appointmentId`) | `201 Created`: `PatientVitalDTO` |
| `DELETE` | `/api/medical-records/vitals/{vitalId}` | `PATIENT`, `DOCTOR`, `ADMIN` | Path: `vitalId` | `204 No Content` (soft delete) |
| `POST` | `/api/medical-records/conditions` | `PATIENT`, `DOCTOR`, `ADMIN` | `MedicalConditionAllergyDTO` (`patientId`, `type`, `name`, `severity`, `notes`, `diagnosedDate`) | `201 Created`: `MedicalConditionAllergyDTO` |
| `DELETE` | `/api/medical-records/conditions/{conditionId}` | `PATIENT`, `DOCTOR`, `ADMIN` | Path: `conditionId` | `204 No Content` (soft delete) |
| `POST` | `/api/medical-records/documents/upload` | `PATIENT`, `DOCTOR`, `ADMIN` | `multipart/form-data`: `patientId`, `appointmentId` (opt), `title`, `category` (default `OTHER`), `description` (opt), `file` (max 10MB: PDF/PNG/JPG/WebP) | `201 Created`: `MedicalDocumentDTO` |
| `GET` | `/api/medical-records/documents/{documentId}/download` | `PATIENT`, `DOCTOR`, `ADMIN` | Path: `documentId` | `200 OK`: binary `Resource` with `Content-Disposition: attachment` |
| `DELETE` | `/api/medical-records/documents/{documentId}` | `PATIENT`, `DOCTOR`, `ADMIN` | Path: `documentId` | `204 No Content` (soft delete) |

### `MedicalHistoryController` (`/api/medical-history`)
| Method | Endpoint | Auth | Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/medical-history/my` | `PATIENT` | `200 OK`: `List<MedicalHistoryResponseDTO>` |

---

## 7. Notifications, Admin Dashboard, Analytics, Audit Logs, Settings & Contact APIs

### Notifications (`NotificationController` `/api/notifications` & `AdminNotificationController` `/api/admin/notifications`)
| Method | User Endpoint (`PATIENT`,`DOCTOR`,`ADMIN`) | Admin Endpoint (`ADMIN`) | Params / Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/notifications/my` | `/api/admin/notifications` | Query: `category` (opt), `unreadOnly` (default `false`) -> `List<NotificationResponseDTO>` |
| `GET` | `/api/notifications/unread-count` | `/api/admin/notifications/unread-count` | `200 OK`: `Long` |
| `PATCH` | `/api/notifications/{notificationId}/read` | `/api/admin/notifications/{notificationId}/read` | `200 OK`: `NotificationResponseDTO` |
| `PATCH` | `/api/notifications/mark-all-read` | `/api/admin/notifications/mark-all-read` | `200 OK`: `Integer` count |
| `DELETE` | `/api/notifications/{notificationId}` | `/api/admin/notifications/{notificationId}` | `200 OK`: `NotificationResponseDTO` (archived) |
| `DELETE` | `/api/notifications/clear-all` | `/api/admin/notifications/clear-all` | `204 No Content` |
| `GET` | `/api/notifications/stream` | `/api/admin/notifications/stream` | `text/event-stream` `SseEmitter` |

### Admin Dashboard, Settings, Audit Logs & Analytics (All `ADMIN` only)
| Method | Endpoint | Params / Payload | Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard/summary` | — | `200 OK`: `AdminDashboardSummaryDTO` |
| `GET` | `/api/admin/settings/profile` | — | `200 OK`: `UserResponseDTO` |
| `PUT` | `/api/admin/settings/profile` | `AdminProfileUpdateRequestDTO` (`fullName`, `email`) | `200 OK`: `UserResponseDTO` |
| `PUT` | `/api/admin/settings/change-password` | `AdminChangePasswordRequestDTO` (`currentPassword`, `newPassword`, `confirmPassword`) | `200 OK`: `"Password changed successfully"` |
| `GET` | `/api/admin/settings/preferences` | — | `200 OK`: `AdminNotificationPreferenceDTO` |
| `PUT` | `/api/admin/settings/preferences` | `AdminNotificationPreferenceDTO` | `200 OK`: `AdminNotificationPreferenceDTO` |
| `GET` | `/api/admin/audit-logs` | — | `200 OK`: `List<AuditLogResponseDTO>` (latest 100) |
| `GET` | `/api/admin/audit-logs/{entityType}/{entityId}` | Path: `entityType`, `entityId` | `200 OK`: `List<AuditLogResponseDTO>` |
| `GET` | `/api/admin/analytics/dashboard` | Query: `filter` (`ALL_TIME`, `TODAY`, `LAST_7_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`, `CUSTOM`), `startDate`, `endDate` | `200 OK`: `AdminAnalyticsDashboardResponseDTO` |
| `GET` | `/api/admin/analytics/reports/appointments` | Query: `page` (0), `size` (20, clamped 1–100), `sortBy`, `direction`, `filter`, `startDate`, `endDate` | `200 OK`: `PaginatedResponseDTO<AppointmentReportItemDTO>` |
| `GET` | `/api/admin/analytics/reports/patients` | Same pagination/filter params (default `sortBy=patientId`, `direction=asc`) | `200 OK`: `PaginatedResponseDTO<PatientReportItemDTO>` |
| `GET` | `/api/admin/analytics/reports/doctors` | Query: `filter`, `startDate`, `endDate` | `200 OK`: `List<DoctorReportItemDTO>` |
| `GET` | `/api/admin/analytics/reports/specializations` | Query: `filter`, `startDate`, `endDate` | `200 OK`: `List<SpecializationReportItemDTO>` |
| `GET` | `/api/admin/analytics/export/{appointments\|patients\|doctors\|specializations}` | Query: `filter`, `startDate`, `endDate` | `200 OK`: `text/csv; charset=UTF-8` attachment |

### `ContactMessageController` (`/api/contact-messages`)
| Method | Endpoint | Auth | Payload | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/contact-messages` | Public | `ContactMessageRequestDTO`: `name`, `email`, `phone`, `subject`, `message` | `201 Created`: `ContactMessageResponseDTO` |
| `GET` | `/api/contact-messages` | `ADMIN` | — | `200 OK`: `List<ContactMessageResponseDTO>` |
| `GET` | `/api/contact-messages/{messageId}` | `ADMIN` | Path: `messageId` | `200 OK`: `ContactMessageResponseDTO` |
| `PATCH` | `/api/contact-messages/{messageId}/read` | `ADMIN` | Path: `messageId` | `200 OK`: `ContactMessageResponseDTO` |
| `DELETE` | `/api/contact-messages/{messageId}` | `ADMIN` | Path: `messageId` | `204 No Content` |
