# MediCare – System Architecture

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`

---

## 1. Overall Architecture

MediCare implements a decoupled three-tier client-server architecture separating presentation, REST/SSE business services, and relational persistence:

```text
+-------------------------------------------------------------------------+
|                    1. PRESENTATION TIER (Client SPA)                    |
|  React 19.3.1 • Vite 8.3.5 • Tailwind CSS 4.3.4 • React Router 7.18.5   |
|  AuthContext (localStorage) • Axios Client • Fetch SSE Stream Reader    |
|  Hosting: Vercel Edge (SPA rewrite to /index.html via vercel.json)      |
+------------------------------------+------------------------------------+
                                     |
                     HTTPS JSON REST API + text/event-stream (SSE)
                     Header: Authorization: Bearer <JWT>
                                     |
+------------------------------------v------------------------------------+
|                   2. APPLICATION TIER (REST + SSE API)                  |
|  Java 21 • Spring Boot 4.1.2 • Spring Security (Stateless JWT)          |
|  22 REST Controllers • 21 Services • 18 JPA Repositories • Scheduler    |
|  Hosting: Render Docker Container (maven:3.9 / eclipse-temurin:21-jre)  |
+------------------------------------+------------------------------------+
                                     |
                     JDBC / HikariCP Connection Pool
                     spring.jpa.hibernate.ddl-auto=none
                                     |
+------------------------------------v------------------------------------+
|                     3. DATA TIER (Relational DBMS)                      |
|  PostgreSQL (Supabase Managed Cloud / Local medicare_db)                |
|  18 Tables • Partial Unique Indexes • BYTEA Document Storage • Triggers |
+-------------------------------------------------------------------------+
```

### Architectural Characteristics
- **Stateless Backend Security:** The Spring Boot backend stores no HTTP session state (`SessionCreationPolicy.STATELESS`). Every protected HTTP and SSE request is authenticated independently via Bearer JWT.
- **Schema-First Persistence:** Hibernate is configured with `spring.jpa.hibernate.ddl-auto=none`, ensuring the database schema is governed strictly by explicit SQL scripts (`database/v2_medicare_plus_init.sql` and `database/migrations/*.sql`) rather than runtime auto-DDL.
- **Zero-Cost Ephemeral Storage Resilience:** Because containerized PaaS environments (such as Render) use ephemeral local disks, uploaded medical documents are written to both local filesystem cache (`UPLOAD_DIR`) and PostgreSQL `BYTEA` (`medical_document_contents`), allowing transparent database fallback when local files are absent after container restarts.

---

## 2. Frontend-Backend Communication

Frontend communication (`frontend/src/services/`) uses two complementary transport channels configured against `VITE_API_BASE_URL` (defaulting to `http://localhost:8080/api`):

### 2.1 Synchronous REST Communication (`frontend/src/services/api.js`)
- Uses a shared `axios.create(...)` instance configured with `Content-Type: application/json` (overridden automatically by the browser/Axios when uploading `multipart/form-data` documents).
- **Request Interceptor:** Reads serialized session data from `localStorage.getItem("medicare_auth")` and automatically injects `Authorization: Bearer <token>` on outgoing requests.
- **CORS Negotiation:** `SecurityConfig.corsConfigurationSource()` validates origins against `cors.allowed-origins` (`${CORS_ALLOWED_ORIGINS}`), permitting `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, headers `Authorization` and `Content-Type`, and exposing `Content-Disposition` for CSV/document file downloads (`allowCredentials(false)`).

### 2.2 Real-Time Server-Sent Events (`frontend/src/services/notificationStream.js`)
- Instead of browser `EventSource` (which cannot attach custom `Authorization` headers and risks leaking JWTs in query parameters), `createNotificationStream()` opens a `fetch()` stream to `/api/notifications/stream` (or `/api/admin/notifications/stream`) with `Authorization: Bearer <token>` and `Accept: text/event-stream`.
- Parses SSE frames (`CONNECT`, `NOTIFICATION`, `HEARTBEAT`) via `ReadableStream` + `TextDecoder`.
- On the backend, `SseNotificationService` holds per-user `SseEmitter` instances (10-minute timeout) in a `ConcurrentHashMap<Long, List<SseEmitter>>` and dispatches `HEARTBEAT` pings every `25,000 ms` via `@Scheduled(fixedRate = 25000)` to prevent reverse-proxy idle timeouts.
- On stream disconnection or error, the client schedules automatic reconnection using progressive exponential backoff (starting at `3,000 ms` up to a `30,000 ms` ceiling).

---

## 3. Layered Architecture

MediCare separates responsibilities into distinct vertical and horizontal layers:

```text
+-------------------------------------------------------------------------+
| Presentation Layer (frontend/src/)                                      |
|  - Pages (29 role/public views) & Landing Sections (13 sections)        |
|  - Context (AuthContext) & Role Guard (ProtectedRoute)                  |
|  - Service Adapters (api.js, notificationStream.js)                     |
+-------------------------------------------------------------------------+
                                     |
+-------------------------------------------------------------------------+
| Security & Cross-Cutting Layer (com.medicare.backend.config / security) |
|  - SecurityFilterChain (CORS, Stateless Session, PermitAll/Auth rules)  |
|  - JwtAuthenticationFilter (OncePerRequestFilter) & JwtService          |
|  - Method Security (@EnableMethodSecurity + @PreAuthorize)              |
|  - RateLimiterService (In-memory IP sliding window)                     |
+-------------------------------------------------------------------------+
                                     |
+-------------------------------------------------------------------------+
| Controller Layer (com.medicare.backend.controller - 22 controllers)     |
|  - Request mapping, @Valid DTO binding, Authentication injection,       |
|    Client IP extraction, HTTP status construction (200/201/204)         |
+-------------------------------------------------------------------------+
                                     |
+-------------------------------------------------------------------------+
| Service & Scheduler Layer (com.medicare.backend.service / scheduler)    |
|  - @Transactional boundaries, business invariants, IDOR checks,         |
|    active-account enforcement, advisory lock calls, AuditLogService,    |
|    NotificationService, EmailService, AppointmentReminderScheduler      |
+-------------------------------------------------------------------------+
                                     |
+-------------------------------------------------------------------------+
| Data Access Layer (com.medicare.backend.repository / entity)            |
|  - 18 Spring Data JPA repositories & 18 mapped JPA entities             |
|  - JPQL & native PostgreSQL queries, PESSIMISTIC_WRITE locks            |
+-------------------------------------------------------------------------+
```

---

## 4. Request-Response Lifecycle

A typical authenticated clinical or administrative API request executes through the following lifecycle:

```text
Client (React / Axios)
  │
  │ 1. Attach "Authorization: Bearer <jwt>" in Axios request interceptor
  ▼
CORS Filter (SecurityConfig)
  │ 2. Validate Origin against CORS_ALLOWED_ORIGINS
  ▼
JwtAuthenticationFilter (OncePerRequestFilter)
  │ 3. Parse JWT via JwtService.extractUsername(jwt)
  │ 4. Load UserDetails from PostgreSQL via CustomUserDetailsService
  │ 5. Verify signature and expiration; populate SecurityContextHolder
  │    (Rejects invalid/expired/missing subject with HTTP 401)
  ▼
Spring MVC DispatcherServlet & Authorization
  │ 6. Evaluate FilterChain (.permitAll() vs .anyRequest().authenticated())
  │ 7. Evaluate @PreAuthorize("hasRole(...)") / hasAnyRole(...) proxy
  │ 8. Deserialize & validate @Valid @RequestBody DTOs (400 on failure)
  ▼
Controller (@RestController) -> Service (@Transactional)
  │ 9. Resolve authenticated user from DB & verify isActive / IDOR ownership
  │ 10. Acquire PostgreSQL advisory/pessimistic locks when mutating schedules
  │     or prescriptions
  │ 11. Persist entities via JpaRepository & append AuditLog entries
  │ 12. Dispatch Notification + live SseEmitter push (after commit where used)
  ▼
PostgreSQL Database
  │ 13. Enforce table/check/unique/partial-index constraints & triggers
  │ 14. Commit or rollback transaction atomically
  ▼
HTTP Response
  └─ Serialize ResponseDTO JSON / CSV / Resource stream (or ResponseStatusException status)
```

### Error & Exception Lifecycle
- Services and controllers raise `org.springframework.web.server.ResponseStatusException` directly with domain-specific HTTP status codes (`400 Bad Request`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `429 Too Many Requests`).
- Authentication failures in the security filter chain trigger `HttpServletResponse.sendError(401, ...)` or `HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)`.
- Spring Boot handles error serialization using its default error-handling mechanism (no custom `@RestControllerAdvice` class is currently defined).
