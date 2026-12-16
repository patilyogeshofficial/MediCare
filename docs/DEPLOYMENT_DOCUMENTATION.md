# MediCare – Deployment Documentation

**Branding:** MediCare – The Healthcare Administration Console  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`

---

## 1. Deployment Architecture

MediCare separates frontend static hosting, backend API runtime, and relational database persistence across three platforms while keeping the `main` branch isolated from `develop`:

```text
+----------------------------------------------------+
|               Vercel (React / Vite SPA)            |
|  Build: npm run build  |  Rewrite: vercel.json     |
|  Env: VITE_API_BASE_URL                            |
+-------------------------+--------------------------+
                          | HTTPS REST + SSE (Bearer JWT)
                          v
+----------------------------------------------------+
|         Render Web Service (Spring Boot Docker)    |
|  Dockerfile: maven:3.9 -> eclipse-temurin:21-jre   |
|  Memory Tuning: 512 MB free-tier JVM flags         |
+-------------------------+--------------------------+
                          | JDBC / PostgreSQL (SSL)
                          v
+----------------------------------------------------+
|        Supabase Cloud Managed PostgreSQL           |
|  Region: AWS ap-south-1 (Mumbai)                   |
|  Schema: public (18 tables, BYTEA, partial indexes)|
+----------------------------------------------------+
```

> **Branch & Migration Status Note:** Production V1 artifacts remain untouched on `main`. The V2.1 prescription immutability changes exist in the local `develop` working tree and `database/migrations/v2_1_prescription_immutability_migration.sql` is staged on disk but **not yet executed** on the live database. Always execute additive SQL migrations **before** deploying backend code that maps new columns (`spring.jpa.hibernate.ddl-auto=none`).

---

## 2. Frontend Deployment (Vercel)

- **Root Directory:** `frontend/`
- **Build Command:** `npm run build` (`vite build`, emitting static assets to `frontend/dist/`)
- **SPA Routing (`frontend/vercel.json`):**
  ```json
  {
    "rewrites": [
      { "source": "/(.*)", "destination": "/index.html" }
    ]
  }
  ```
- **Required Environment Variable:**
  - `VITE_API_BASE_URL` — Base URL of the backend API including `/api` (e.g., `https://<backend-host>/api`; falls back to `http://localhost:8080/api` in local development).

---

## 3. Backend Deployment (Render + Docker)

- **Root Directory:** `backend/medicare-backend/`
- **Container Definition (`backend/medicare-backend/Dockerfile`):**
  - **Build Stage:** `maven:3.9-eclipse-temurin-21` runs `mvn clean package -DskipTests`.
  - **Runtime Stage:** `eclipse-temurin:21-jre` exposes port `8080` and runs `java -jar app.jar`.
  - **Container JVM Flags:** `JAVA_TOOL_OPTIONS="-XX:+UseSerialGC -Xss512k -XX:MaxRAMPercentage=75 -XX:MaxMetaspaceSize=128m"` tuned for 512 MB memory containers.
- **Ephemeral Filesystem Mitigation:** Uploaded clinical documents are written to local `UPLOAD_DIR` cache and simultaneously persisted as `BYTEA` binary rows in `public.medical_document_contents` so downloads survive container restarts and redeployments.

---

## 4. Database Hosting (Supabase PostgreSQL)

- **Engine & Schema:** PostgreSQL (`public` schema; `v2_medicare_plus_init.sql` + additive migration scripts in `database/migrations/`).
- **Schema Validation:** `spring.jpa.hibernate.ddl-auto=none` requires the schema in PostgreSQL to match JPA entity mappings before application startup.
- **Database Role Context:** Dedicated `medicare_runtime_app` role hardening is prepared in `V2_1_FINAL_REVISION_7_*.sql` / `.md` and temporarily deferred; while using `postgres`, triggers and constraints remain active for DML, though DDL trigger-bypass risk remains until role separation is applied.

---

## 5. Environment Variables Reference

Verified directly from `backend/medicare-backend/src/main/resources/application.properties` and `frontend/src/services/api.js`:

### Backend Environment Variables
| Variable | Default (if any) | Purpose |
| :--- | :--- | :--- |
| `DB_URL` | `jdbc:postgresql://localhost:5432/medicare_db` | PostgreSQL JDBC URL (e.g., Supabase connection string with `?sslmode=require`) |
| `DB_USERNAME` | *Required (no default)* | Database login username |
| `DB_PASSWORD` | *Required (no default)* | Database login password |
| `JWT_SECRET` | *Required (no default)* | Secret key used by `JwtService` to sign/verify JWT tokens |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Comma-separated allowed frontend origins |
| `PORT` | `8080` | HTTP port bound by embedded Tomcat |
| `MAIL_USERNAME` | *Required for SMTP OTP* | Gmail account username (`smtp.gmail.com:587` STARTTLS) |
| `MAIL_APP_PASSWORD` | *Required for SMTP OTP* | Gmail App Password for `spring.mail.password` |
| `UPLOAD_DIR` | `./uploads/medical-documents` | Local filesystem directory cache for uploaded medical documents |

### Frontend Environment Variables
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:8080/api` | Target REST & SSE `/api` base URL |

---

## 6. Local Setup Instructions

### Prerequisites
- Java JDK 21
- Maven 3.9+ (or included `./mvnw` wrapper in `backend/medicare-backend/`)
- Node.js & npm
- PostgreSQL (local service, e.g., `medicare_db`)

### Step 1: Initialize Local PostgreSQL Database
1. Create the database:
   ```sql
   CREATE DATABASE medicare_db;
   ```
2. Apply the consolidated schema initialization script:
   ```bash
   psql -U postgres -d medicare_db -f database/v2_medicare_plus_init.sql
   ```
3. *(Optional, if testing uncommitted V2.1 working-tree prescription features locally)* Review and apply `database/migrations/v2_1_prescription_immutability_migration.sql` inside a transaction.

### Step 2: Configure & Start the Backend
1. Navigate to `backend/medicare-backend`:
   ```bash
   cd backend/medicare-backend
   ```
2. Export the required environment variables (never commit real secrets to Git):
   ```bash
   export DB_URL="jdbc:postgresql://localhost:5432/medicare_db"
   export DB_USERNAME="<your_db_user>"
   export DB_PASSWORD="<your_db_password>"
   export JWT_SECRET="<your_strong_jwt_secret>"
   export CORS_ALLOWED_ORIGINS="http://localhost:5173"
   export MAIL_USERNAME="<your_smtp_email>"
   export MAIL_APP_PASSWORD="<your_gmail_app_password>"
   ```
3. Start Spring Boot:
   ```bash
   ./mvnw spring-boot:run
   ```
   The backend listens on `http://localhost:8080`.

### Step 3: Configure & Start the Frontend
1. Open a new terminal and navigate to `frontend`:
   ```bash
   cd frontend
   ```
2. Install packages and start Vite:
   ```bash
   npm install
   npm run dev
   ```
   The frontend development server runs on `http://localhost:5173`.
