# MediCare – Security Documentation

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`

---

## 1. Spring Security Configuration (`SecurityConfig.java`)

`com.medicare.backend.config.SecurityConfig` is annotated with `@Configuration`, `@EnableWebSecurity`, and `@EnableMethodSecurity`:

- **Stateless Session Policy:** `SessionCreationPolicy.STATELESS` (no server-side HTTP session state).
- **CSRF Disabled:** `csrf.disable()`, appropriate for stateless `Authorization: Bearer` JWT requests (cookies are not used for authentication; `corsConfigurationSource()` sets `allowCredentials(false)`).
- **CORS Configuration:** Splits `${cors.allowed-origins:http://localhost:5173}` on commas (`*` maps to `allowedOriginPatterns`, otherwise `allowedOrigins`). Permits `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, request headers `Authorization` and `Content-Type`, and exposes `Content-Disposition`.
- **Authentication Entry Point:** Uses `new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)` so unauthenticated requests to protected routes return HTTP `401`.
- **Double-Filter Prevention:** Registers `FilterRegistrationBean<JwtAuthenticationFilter>` with `registration.setEnabled(false)` so the servlet container executes `JwtAuthenticationFilter` only inside the Spring Security filter chain (`addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`).

---

## 2. JWT Authentication (`JwtService.java` & `JwtAuthenticationFilter.java`)

### 2.1 Token Generation & Signing (`JwtService`)
- Uses **JJWT `0.12.6`** (`Jwts.builder()` and `Jwts.parser()`).
- **Subject & Claims:** Stores `userDetails.getUsername()` (canonical email) as `sub`, plus `iat` and `exp`.
- **Expiration:** Injected from `jwt.expiration=86400000` (24 hours).
- **Key Derivation (`getSigningKey()`):**
  - Reads `${JWT_SECRET}` (throws `IllegalStateException` if null/blank).
  - Attempts Base64 decoding; falls back to UTF-8 bytes if not valid Base64.
  - If key length is `< 32` bytes (256 bits), derives a 32-byte key via `SHA-256` and constructs an HMAC key via `Keys.hmacShaKeyFor(keyBytes)`. JJWT chooses the HMAC-SHA algorithm based on key length (e.g., HS256 for 32 bytes, HS384/HS512 for longer keys).

### 2.2 Filter Validation (`JwtAuthenticationFilter`)
- Extends `OncePerRequestFilter`.
- Requests without `Authorization: Bearer ...` pass through to `authorizeHttpRequests` (`permitAll` endpoints succeed; protected endpoints trigger `HttpStatusEntryPoint` `401`).
- For Bearer tokens:
  1. Extracts username via `jwtService.extractUsername(jwt)`.
  2. Loads `UserDetails` from `CustomUserDetailsService.loadUserByUsername(userEmail)`.
  3. Checks `userDetails.isEnabled()` and `jwtService.isTokenValid(jwt, userDetails)`.
  4. Populates `SecurityContextHolder` with `UsernamePasswordAuthenticationToken` containing the user's `ROLE_*` authority.
  5. Clears `SecurityContextHolder` and returns HTTP `401` on `AuthenticationException` or invalid/expired tokens.

---

## 3. Password Hashing (`BCrypt`)

- Configured as a `@Bean` in `SecurityConfig`: `new BCryptPasswordEncoder()` (default cost factor 10).
- Used for:
  - **User registration & doctor account creation:** `AuthService.register()`, `UserService.createDoctorAccount()`, `AdminSettingsService.changeAdminPassword()`.
  - **Authentication verification:** `DaoAuthenticationProvider` matches login password against `users.password_hash`.
  - **Password reset OTP hashing:** `PasswordResetService` hashes 6-digit OTPs with `BCryptPasswordEncoder` before persisting in `password_reset_otps.otp_hash`.

---

## 4. Role-Based Authorization & Account Deactivation Policy

### 4.1 Role Model & `@PreAuthorize`
- Defined in `com.medicare.backend.enums.Role`: `ADMIN`, `DOCTOR`, `PATIENT`.
- `CustomUserDetailsService` maps `user.getRole().name()` via `.roles(...)` (yielding `ROLE_ADMIN`, `ROLE_DOCTOR`, `ROLE_PATIENT`).
- Controllers combine route authentication with `@PreAuthorize` annotations:
  - `@PreAuthorize("hasRole('ADMIN')")` — Admin analytics, dashboard summary, user governance, specialization CRUD, audit logs, contact inbox management, admin settings, and staged V2.1 prescription revocation.
  - `@PreAuthorize("hasRole('DOCTOR')")` — Doctor availability, `/appointments/my-patients`, issuing prescriptions, creating/updating consultation notes, and staged V2.1 prescription amendments.
  - `@PreAuthorize("hasRole('PATIENT')")` — Appointment booking, patient cancel, reschedule request, `/medical-history/my`, `/patients/my-profile`, `/prescriptions/my`.
  - `@PreAuthorize("hasAnyRole(...)")` — Shared endpoints with service-layer ownership checks.

### 4.2 Service-Layer Ownership & IDOR Prevention
- **Appointments (`AppointmentService`):** Verifies patient ownership for cancellations/reschedule requests and assigned doctor ownership (`appointment.getDoctorId()`) for doctor status completions or reschedule decisions.
- **Medical Records / EHR (`MedicalRecordService`):** `validatePatientAccess()` permits patients only for their own `patientId`, doctors only if they have at least one appointment with the patient, and admins globally; consultation updates and document/vital/condition deletions perform ownership checks.
- **Prescriptions & Revision History (`PrescriptionService`):** `verifyAppointmentAccess()` verifies both Spring Security authority and database `Role` + active profile + appointment ownership; doctors attempting to amend another physician's prescription log `UNAUTHORIZED_AMENDMENT_ATTEMPT` and receive `403 Forbidden`.

### 4.3 Deactivated Accounts (`isActive = false`)
- In `CustomUserDetailsService`, `.disabled(...)` is **not** set on the `UserDetails` builder, so `isEnabled()` returns `true`. As a result, deactivated doctors and patients **can log in** and inspect historical records/prescriptions in read-only mode.
- Mutation methods across services (`PatientService`, `AppointmentService`, `PrescriptionService`, `DoctorService`, `DoctorAvailabilityService`, `PasswordResetService`) explicitly validate `Boolean.TRUE.equals(user.getIsActive())` and reject write operations with `403 Forbidden` (or skip OTP issuance for inactive users).
- Changing an `ADMIN` account's `isActive` flag is blocked (`403 Forbidden`) in `UserService.updateUserStatus()`.

---

## 5. Protected vs. Public Routes

### 5.1 Backend HTTP Rules (`SecurityConfig.securityFilterChain`)
| Pattern / Method | Access Rule |
| :--- | :--- |
| `/`, `/error`, `/api/auth/**` | `.permitAll()` |
| `POST /api/contact-messages` | `.permitAll()` |
| `GET /api/public/**` | `.permitAll()` |
| `GET /api/doctors` | `.permitAll()` |
| `GET /api/specializations`, `GET /api/specializations/*` | `.permitAll()` |
| All other requests (`anyRequest()`) | `.authenticated()` + controller `@PreAuthorize` |

### 5.2 Frontend Route Guards (`App.jsx` & `ProtectedRoute.jsx`)
- Public routes: `/`, `/login`, `/register`, `/forgot-password`, `/verify-otp`, `/reset-password`, `/doctors`, `/verify-prescription`, `/services/:serviceSlug`, `/healthcare-services`, `/healthcare-services/:serviceSlug`.
- Protected routes wrapped in `<ProtectedRoute allowedRoles={...} />`:
  - `/admin/dashboard` (`["ADMIN"]`)
  - `/doctor/dashboard` (`["DOCTOR"]`)
  - `/patient/dashboard` and `/patient/appointments/book` (`["PATIENT"]`)

---

## 6. Password Reset Security (`PasswordResetService.java`)

1. **Email Enumeration Protection:** `POST /api/auth/forgot-password` always returns a generic `200 OK` message regardless of whether the email exists or is active.
2. **Abuse Throttling & Cooldowns:** Locks user row (`findByEmailForUpdate`), enforces a **60-second cooldown** between requests and a maximum of **5 OTP requests per hour**, invalidates prior active OTPs and reset tokens, and generates a 6-digit `SecureRandom` OTP valid for **5 minutes**.
3. **OTP Hashing & Attempt Lockout:** Stores BCrypt hash (`otp_hash`) and caps failed verification attempts at **5 attempts**.
4. **Reset Token Security:** On OTP verification, issues a 32-byte `SecureRandom` Base64URL token once to the client while persisting only its **SHA-256 hex digest** (`token_hash`) with a **10-minute expiry**, verified under `findByTokenHashForUpdate` pessimistic lock and marked `is_used = true` upon completion.
5. **Password Policy:** Requires `>= 8` Unicode code points and `<= 72` UTF-8 bytes (matching BCrypt's 72-byte input limit).

---

## 7. Additional Security Details

- **Public Prescription Verification Rate Limiter (`RateLimiterService.java`):** In-memory per-IP sliding 60-second window permitting **10 requests per minute** (`429 Too Many Requests` when exceeded), pruning empty buckets when tracked IP count exceeds 5,000.
- **Privacy-Safe Verification DTO (`PublicPrescriptionVerificationDTO`):** Public lookup confirms authenticity, status, date, and issuing doctor licensure while omitting patient name, diagnosis, and medication lists.
- **Client IP Extraction:** `PrescriptionController`, `PublicPrescriptionController`, and `MedicalRecordController` use `request.getRemoteAddr()` directly to prevent `X-Forwarded-For` header spoofing. *(Audit observation: `AppointmentController.extractClientIp()` still checks `X-Forwarded-For` before `getRemoteAddr()`.)*
- **SSE Authentication (`notificationStream.js`):** Sends JWT in `Authorization: Bearer` header via `fetch()` rather than query-string parameters.
- **File Upload Hardening (`MedicalRecordService.java`):** Validates non-empty file, `<= 10 MB` (`spring.servlet.multipart.max-file-size=10MB`), and strict MIME allowlist (`application/pdf`, `image/png`, `image/jpeg`, `image/jpg`, `image/webp`), sanitizing filenames and pairing UUID prefixes.
- **Database Role Context (Temporary Deferral):** While `medicare_runtime_app` is deferred, backend DB connections run as `postgres`. Staged `v2_1_prescription_immutability_migration.sql` adds trigger protections and `PUBLIC` revocations, but DDL trigger-bypass restrictions depend on future runtime role separation.
