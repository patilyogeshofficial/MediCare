# MediCare – Backend Documentation

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`  
**Backend Root:** `backend/medicare-backend/`

---

## 1. Spring Boot Architecture

The backend is a **Spring Boot `4.1.2`** modular monolith built on **Java `21`**. The entry point `MedicareBackendApplication.java` enables Spring Boot auto-configuration (`@SpringBootApplication`) and background task scheduling (`@EnableScheduling`).

### Package Structure (`com.medicare.backend`)
- `config/` — `SecurityConfig` (filter chain, CORS, BCrypt `PasswordEncoder`, `AuthenticationManager`, `FilterRegistrationBean`)
- `controller/` — 22 `@RestController` classes exposing `/api/**` and `/`
- `dto/` & `dto/analytics/` — Request validation payloads and response transfer objects
- `entity/` — 18 JPA entities + `PrescriptionStatus` enum (staged V2.1)
- `enums/` — `Role` (`ADMIN`, `DOCTOR`, `PATIENT`)
- `repository/` — 18 Spring Data JPA repository interfaces
- `scheduler/` — `AppointmentReminderScheduler` (`@Scheduled(cron = "0 0 * * * *")`)
- `security/` — `JwtAuthenticationFilter`, `JwtService`, `CustomUserDetailsService`, `RateLimiterService`, `VerificationCodeGenerator`
- `service/` — 21 `@Service` classes enforcing business rules, `@Transactional` boundaries, locking, auditing, email, and SSE

---

## 2. Controllers (22 Verified Controllers)

| Controller | Base Route | Primary Responsibility |
| :--- | :--- | :--- |
| `HomeController` | `/` | Service health/welcome metadata (`status: "UP"`) |
| `AuthController` | `/api/auth` | Patient registration (`/register`) and login (`/login`) |
| `PasswordResetController` | `/api/auth` | 3-step OTP password recovery (`/forgot-password`, `/verify-otp`, `/reset-password`) |
| `PublicStatsController` | `/api/public/stats` | Live public hospital counters |
| `PublicPrescriptionController` | `/api/public/prescriptions` | Public rate-limited prescription verification (`/verify/{code}`, `/verify`) |
| `UserController` | `/api/users` | Admin user listing, doctor account creation, activate/deactivate toggle |
| `AdminDashboardController` | `/api/admin/dashboard` | Admin dashboard KPI summary (`/summary`) |
| `AdminAnalyticsController` | `/api/admin/analytics` | Multi-horizon analytics, paginated reports, CSV exports |
| `AdminSettingsController` | `/api/admin/settings` | Admin profile view/update and password change |
| `AdminNotificationPreferenceController` | `/api/admin/settings/preferences` | Admin alert category preference toggle |
| `AdminNotificationController` | `/api/admin/notifications` | Admin notifications CRUD, mark-read, archive, SSE `/stream` |
| `AuditLogController` | `/api/admin/audit-logs` | Recent security audit trail and per-entity audit lookup |
| `DoctorController` | `/api/doctors` | Public/admin doctor directory, doctor profile creation/update/delete, `/me` |
| `DoctorAvailabilityController` | `/api/doctor-availability` | Doctor 7-day schedule, break windows, slot duration (`/my`) |
| `PatientController` | `/api/patients` | Admin patient CRUD and patient self-profile (`/my-profile`) |
| `SpecializationController` | `/api/specializations` | Public department read + Admin CRUD |
| `AppointmentController` | `/api/appointments` | Dynamic slots, 15-min hold booking, status workflow, rescheduling, `/my`, `/my-patients` |
| `PrescriptionController` | `/api/prescriptions` | Prescription creation, queries; V2.1 staged `/amend`, `/revoke`, `/history`, HTTP 405 on PUT/DELETE |
| `MedicalRecordController` | `/api/medical-records` | Patient/doctor EHR summary, consultations, vitals, allergies/conditions, document upload/download/delete |
| `MedicalHistoryController` | `/api/medical-history` | Patient legacy consultation + prescription summary (`/my`) |
| `NotificationController` | `/api/notifications` | User notifications list, unread count, mark-read, archive/clear, SSE `/stream` |
| `ContactMessageController` | `/api/contact-messages` | Public contact form submission (`POST`) and Admin management |

---

## 3. Services and Schedulers

### Business Services (21 `@Service` classes)
- **`AuthService`**: Handles `PATIENT` registration (auto-creates `Patient` profile, notifies admins, issues JWT) and `AuthenticationManager` login.
- **`PasswordResetService`**: Generates 6-digit `SecureRandom` OTPs (BCrypt-hashed, 5-min expiry, 60s cooldown, max 5 req/hr, max 5 verification attempts), issues SHA-256-hashed single-use reset tokens (10-min expiry), and updates passwords using row-level locks (`findByEmailForUpdate`, `findByTokenHashForUpdate`).
- **`EmailService`**: Sends password reset OTP messages via Spring Boot `JavaMailSender` (Gmail SMTP).
- **`AppointmentService`**: Coordinates `pg_advisory_xact_lock` serialization (doctor+date and patient+date), expired hold cleanup, interval overlap detection against custom doctor availability/breaks, 15-minute `PENDING` slot holds, sequential `queueNumber` assignment, strict status transition rules, and reschedule request/approval/rejection workflows.
- **`PrescriptionService`**: Issues prescriptions for `COMPLETED` appointments with `RX-YYYY-XXXX-XXXX` codes (`VerificationCodeGenerator`), enforces rate-limited public verification (`RateLimiterService`), and in staged V2.1 implements `amendPrescription()` (5-step atomic lifecycle), `revokePrescription()`, revision history retrieval with IDOR verification, `AuditLogService.logMandatory()`, and `TransactionSynchronization` post-commit notifications, while returning `405 Method Not Allowed` for deprecated `PUT`/`DELETE`.
- **`MedicalRecordService`**: Manages full EHR access checks (`validatePatientAccess`), consultation notes, vitals (with automatic BMI calculation rounded to 1 decimal), allergies/conditions, timeline aggregation, and hybrid disk + PostgreSQL `BYTEA` document upload/download/soft-deletion.
- **`MedicalHistoryService`**: Aggregates completed appointments and active/latest prescriptions for patients.
- **`AdminAnalyticsService` & `AdminDashboardService` & `PublicStatsService`**: Aggregates KPIs across `TODAY`, `LAST_7_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`, `ALL_TIME`, and `CUSTOM` windows, computes estimated consultation revenue from completed consultations and doctor fees, and formats CSV exports excluding clinical notes/symptoms.
- **`UserService`, `DoctorService`, `PatientService`, `SpecializationService`, `DoctorAvailabilityService`, `ContactMessageService`, `AdminSettingsService`, `AdminNotificationPreferenceService`**: Core domain CRUD, active-account checks, duplicate email/license/specialization collision guards, and dependency checks (blocking specialization deletion when linked doctors exist).
- **`NotificationService` & `SseNotificationService`**: Persists notifications, enforces `REQUIRES_NEW` safe delivery with `dedup_key` duplicate handling, and pushes real-time `NOTIFICATION` events over active `SseEmitter` streams with 25-second `HEARTBEAT` pings.
- **`AuditLogService`**: Writes append-only audit trails via `log()` (`Propagation.REQUIRES_NEW`, non-fatal on failure) and staged V2.1 `logMandatory()` (`Propagation.REQUIRED`, rolls back enclosing transaction on failure).

### Scheduled Tasks
- **`AppointmentReminderScheduler`**: Annotated with `@Scheduled(cron = "0 0 * * * *")` (hourly); creates idempotent `APPOINTMENT_REMINDER` notifications for `CONFIRMED` appointments occurring today and tomorrow using schedule-specific `dedup_key`s (`REMINDER:APPT:{id}:DATE:{date}:TIME:{time}:USER:{userId}`).

---

## 4. Repositories (18 Interfaces)

All 18 tables are backed by dedicated `JpaRepository` interfaces in `com.medicare.backend.repository`:
`AdminNotificationPreferenceRepository`, `AppointmentRepository`, `AuditLogRepository`, `ConsultationRecordRepository`, `ContactMessageRepository`, `DoctorAvailabilityRepository`, `DoctorRepository`, `MedicalConditionAllergyRepository`, `MedicalDocumentContentRepository`, `MedicalDocumentRepository`, `NotificationRepository`, `PasswordResetOtpRepository`, `PasswordResetTokenRepository`, `PatientRepository`, `PatientVitalRepository`, `PrescriptionRepository`, `SpecializationRepository`, `UserRepository`.

Notable repository techniques:
- **PostgreSQL Advisory Locks:** `AppointmentRepository.acquireAdvisoryLock(String lockKey)` calls `SELECT pg_advisory_xact_lock(('x' || substr(md5(?1), 1, 16))::bit(64)::bigint)`.
- **Pessimistic Row Locks (`@Lock(LockModeType.PESSIMISTIC_WRITE)`):** Used in `PrescriptionRepository` (`findByIdForUpdate`, `findActiveByAppointmentIdForUpdate`), `UserRepository` (`findByEmailForUpdate`), `PasswordResetOtpRepository`, and `PasswordResetTokenRepository`.
- **Server-Side Pagination & Native Date Aggregations:** Implemented in `AppointmentRepository`, `PatientRepository`, and `PrescriptionRepository` for `AdminAnalyticsService`.

---

## 5. Entities and Enums (18 Entities, 2 Enums)

- **Core Entities:** `User`, `Patient`, `Doctor`, `Specialization`, `DoctorAvailability`, `Appointment`, `Prescription`, `Notification`, `ContactMessage`, `AdminNotificationPreference`, `PasswordResetOtp`, `PasswordResetToken`.
- **V2.0 Module Extensions:** `AuditLog`, `MedicalConditionAllergy`, `ConsultationRecord`, `PatientVital`, `MedicalDocument`, `MedicalDocumentContent`.
- **Enums:** `Role` (`ADMIN`, `DOCTOR`, `PATIENT`) and staged V2.1 `PrescriptionStatus` (`ISSUED`, `SUPERSEDED`, `REVOKED`, `DRAFT_AMENDMENT`).

---

## 6. DTOs

MediCare strictly decouples persistence entities from API contracts using dedicated request and response DTOs in `com.medicare.backend.dto` (and `dto.analytics`):
- **Authentication:** `RegisterRequestDTO`, `LoginRequestDTO`, `AuthResponseDTO` (+ inner request/response DTOs in `PasswordResetController`).
- **Clinical & Prescriptions:** `PrescriptionRequestDTO`, `PrescriptionResponseDTO`, `PublicPrescriptionVerificationDTO`, plus staged V2.1 `PrescriptionAmendmentRequestDTO`, `PrescriptionRevocationRequestDTO`, `PrescriptionHistoryResponseDTO`.
- **EHR & Scheduling:** `AppointmentRequestDTO`, `AppointmentResponseDTO`, `AppointmentStatusUpdateDTO`, `AvailableSlotDTO`, `RescheduleRequestDTO`, `DoctorAvailabilityRequestDTO`, `DoctorAvailabilityResponseDTO`, `ConsultationRecordRequestDTO`, `ConsultationRecordResponseDTO`, `PatientVitalDTO`, `MedicalConditionAllergyDTO`, `MedicalDocumentDTO`, `MedicalRecordTimelineItemDTO`, `PatientEhrSummaryResponseDTO`, `MedicalHistoryResponseDTO`.
- **Administration & Analytics:** `AdminDashboardSummaryDTO`, `UserResponseDTO`, `CreateDoctorAccountRequestDTO`, `UpdateUserStatusRequestDTO`, `DoctorRequestDTO`, `DoctorResponseDTO`, `PublicDoctorResponseDTO`, `AdminDoctorUpdateDTO`, `PatientRequestDTO`, `PatientResponseDTO`, `PatientProfileResponseDTO`, `PatientProfileUpdateDTO`, `AdminPatientUpdateDTO`, `SpecializationDTO`, `NotificationResponseDTO`, `AdminNotificationPreferenceDTO`, `ContactMessageRequestDTO`, `ContactMessageResponseDTO`, `AuditLogResponseDTO`, `PublicStatsDTO`, `DoctorPatientResponseDTO`, and `analytics/*` (`AdminAnalyticsDashboardResponseDTO`, `AdminAnalyticsOverviewDTO`, `PaginatedResponseDTO<T>`, report item DTOs, distribution/trend DTOs).

---

## 7. Dependency Injection

- Controllers and services predominantly use **constructor-based dependency injection** (single constructors without requiring `@Autowired`, promoting immutability via `private final` fields and straightforward Mockito unit testing).
- **Verified Exception:** `EmailService.java` uses field injection (`@Autowired private JavaMailSender mailSender;`), and `AdminDashboardController` / services inject collaborators via constructors.

---

## 8. Exception Handling

Inspecting `com.medicare.backend` confirms the **actual** exception-handling pattern currently implemented:
- **No Global `@RestControllerAdvice`:** There is no centralized `@ControllerAdvice` / `@RestControllerAdvice` exception handler class in the backend.
- **`ResponseStatusException`:** Controllers and services throw `org.springframework.web.server.ResponseStatusException` directly with explicit HTTP statuses (`400 Bad Request`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `429 Too Many Requests`) and descriptive messages, serialized by Spring Boot's default `BasicErrorController` error response format (`timestamp`, `status`, `error`, `message`, `path` depending on server error properties).
- **Bean Validation (`@Valid`):** Invalid DTO payloads trigger Spring MVC's `MethodArgumentNotValidException` mapped to `400 Bad Request`.
- **Security Filter Failures:** `SecurityConfig` configures `new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)` for unauthenticated requests, while `JwtAuthenticationFilter` calls `response.sendError(HttpServletResponse.SC_UNAUTHORIZED, ...)` on invalid/expired JWTs.
- **Database Integrity Fallbacks:** `AppointmentService` catches `DataIntegrityViolationException` where race-condition fallback handling is needed, and `NotificationService.createNotificationSafely` catches duplicate `dedup_key` constraint violations idempotently.
