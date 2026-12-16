# MediCare – Project Overview

**Branding:** MediCare – The Healthcare Administration Console (MediCare Plus V2)  
**Repository:** `https://github.com/patilyogeshofficial/MediCare`  
**Primary Branch:** `develop`  
**Architecture:** Full-Stack Web Application (React + Spring Boot + PostgreSQL)

---

## 1. Project Introduction

**MediCare – The Healthcare Administration Console** is a full-stack healthcare operations, outpatient appointment coordination, electronic health record (EHR), and digital prescription management platform. It connects hospital administrators, doctors, and patients within a unified, role-segregated system while exposing a privacy-preserving public verification portal for issued prescriptions.

Originally initiated as a migration from a PHP-based prototype into a modern Java full-stack platform, the `develop` branch hosts the V2 architecture (Modules 1–8) alongside uncommitted working-tree enhancements for V2.1 prescription immutability, versioning, clinical amendments, administrative revocation, and database-level audit protections.

> **Implementation vs. Verification Note:** All V2.0 core modules and V2.1 working-tree prescription lifecycle features exist in the source code on `develop`, whereas automated test execution, live production deployment of V2.1 changes, and execution of the V2.1 database migration script (`database/migrations/v2_1_prescription_immutability_migration.sql`) remain separate operational verification steps.

---

## 2. Problem Statement

Outpatient clinics and multi-department healthcare facilities commonly encounter several operational and data-integrity challenges when relying on manual processes or fragmented tools:

1. **Appointment Double-Booking and Slot Collisions:** Concurrent patients attempting to reserve the same doctor and time window can create scheduling conflicts without transaction-level concurrency control.
2. **Lack of Prescription Authenticity & Traceability:** Traditional paper or mutable prescription records lack tamper-evident verification codes and structured revision histories when orders must be corrected or withdrawn.
3. **Disconnected Patient Medical Records (EHR):** Allergies, chronic conditions, vitals, consultation notes, and diagnostic scans are often scattered across disconnected workflows, and ephemeral cloud containers wipe local file uploads on restarts.
4. **Delayed Operational Awareness:** Doctors, patients, and administrators need timely notifications for bookings, reschedules, cancellations, and upcoming consultations without heavy client polling.
5. **Limited Administrative Visibility:** Hospital administrators require consolidated visibility into appointment status distributions, doctor workloads, specialization utilization, and CSV reports without exposing private clinical consultation notes in administrative exports.

---

## 3. Objectives

- Build a modular, layered healthcare administration platform using **Spring Boot**, **React**, and **PostgreSQL**.
- Provide dedicated portals and strict role-based access control (**Admin**, **Doctor**, **Patient**) plus unauthenticated **Public** discovery and verification endpoints.
- Prevent scheduling race conditions using PostgreSQL transaction-level advisory locks (`pg_advisory_xact_lock`), interval overlap validation, 15-minute `PENDING` slot holds, and partial unique indexes.
- Maintain longitudinal Electronic Health Records (EHR) including allergies/conditions, vitals with automatic BMI calculation, clinical consultation notes, and hybrid disk + PostgreSQL `BYTEA` medical document storage.
- Support cryptographic prescription verification (`RX-YYYY-XXXX-XXXX`) with privacy-safe public lookup and sliding-window IP rate limiting, plus staged V2.1 immutable versioning, clinical amendments, and administrative revocation.
- Deliver real-time alerts over Server-Sent Events (SSE) using `Authorization: Bearer` fetch streaming alongside scheduled appointment reminders.
- Maintain clean version-control isolation on `develop` while preserving `main` and existing clinical data.

---

## 4. User Roles

MediCare serves three authenticated user roles (`ADMIN`, `DOCTOR`, `PATIENT` defined in `Role.java`) and unauthenticated public visitors:

| Role | Access Mechanism | Primary Responsibilities & Capabilities |
| :--- | :--- | :--- |
| **Administrator (`ADMIN`)** | JWT (`ROLE_ADMIN`) | Monitors hospital dashboard summaries and multi-horizon analytics/CSV exports; creates doctor accounts and manages doctor/patient profiles; activates/deactivates non-admin accounts; manages medical specializations; coordinates appointments and reschedule requests; inspects prescription revision histories and (in staged V2.1) revokes prescriptions; reviews tamper-resistant audit logs, contact messages, and notifications; manages admin profile, password, and notification preferences. |
| **Doctor (`DOCTOR`)** | JWT (`ROLE_DOCTOR`) | Configures weekly working hours, break windows, and consultation duration; views daily patient queue and patient directory; confirms, rejects, cancels, or completes assigned appointments; approves/rejects reschedule requests; records consultation notes, vitals, allergies/conditions, and uploads medical documents; issues digital prescriptions with `JSONB` medication lists and (in staged V2.1) creates versioned clinical amendments. |
| **Patient (`PATIENT`)** | JWT (`ROLE_PATIENT`) | Registers self-service account; updates personal profile; browses active doctors and real-time available slots; books appointments (creating 15-minute holds); cancels or requests rescheduling for appointments; views medical history, personal EHR timeline, vitals, conditions, and uploaded documents (and can self-record vitals/conditions/documents); views prescriptions and revision histories; receives real-time SSE notifications; resets forgotten passwords via email OTP. |
| **Public Guest** | Unauthenticated (`permitAll`) | Views homepage animated statistics, medical specializations, and active doctor directory; submits contact inquiries; verifies prescription authenticity by verification code (`RX-YYYY-XXXX-XXXX`) with clinical/patient details redacted. |

---

## 5. Main Features

### Portal & Clinical Modules
- **Public Portal & Prescription Verification:** Landing page sections (`Hero`, `StatsCounter`, `About`, `Specialities`, `Doctors`, `VerifyPrescriptionSection`, `HealthcareServices`, `WhyChooseUs`, `MedicalTeam`, `HowItWorks`, `Testimonials`, `FAQ`, `Contact`), doctor directory (`/doctors`), service detail pages, and standalone `/verify-prescription` lookup page.
- **Appointment Scheduling Engine:** Weekly availability and recess break configuration (`doctor_availability`), dynamic slot generation, 15-minute `PENDING` reservation holds (`hold_expires_at`), transaction advisory locking, sequential daily `queue_number` allocation upon confirmation, and patient/doctor/admin reschedule workflows.
- **Electronic Health Records (EHR):** Structured tracking for allergies/chronic conditions (`patient_allergies_conditions`), consultation notes (`consultation_records`), vitals with BMI computation (`patient_vitals`), unified patient chronological timeline (`MedicalRecordTimelineItemDTO`), and hybrid filesystem + PostgreSQL `BYTEA` document persistence (`medical_documents`, `medical_document_contents`) supporting PDF, PNG, JPG/JPEG, and WebP up to 10 MB.
- **Digital Prescriptions & Staged V2.1 Immutability:** Structured `JSONB` medication orders with unique `RX-YYYY-XXXX-XXXX` codes (`VerificationCodeGenerator`). Staged V2.1 changes add immutable clinical fields, versioned history (`parent_prescription_id`, `superseded_by_id`), doctor-initiated amendments (`POST /api/prescriptions/{id}/amend`), admin-initiated revocations (`POST /api/prescriptions/{id}/revoke`), and database trigger protections (pending execution of `v2_1_prescription_immutability_migration.sql`).
- **Real-Time Notifications & Scheduled Reminders:** Category/priority-tagged notifications (`notifications`), database-enforced reminder deduplication (`dedup_key`), hourly reminder scheduler (`AppointmentReminderScheduler`), and authenticated Fetch SSE streaming with 25-second keep-alive heartbeats (`SseNotificationService`).
- **Admin Analytics & Audit Trail:** Multi-range KPI aggregation (`TODAY`, `LAST_7_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`, `ALL_TIME`, `CUSTOM`), paginated appointment/patient reports, doctor workload and specialization utilization breakdowns, RFC CSV exports, and append-only audit logging (`audit_logs`).

---

## 6. Technology Stack

### Frontend (`frontend/package.json`)
| Technology | Version / Configuration | Purpose |
| :--- | :--- | :--- |
| **React** | `19.3.1` (`react`, `react-dom`) | Component-based single-page user interface |
| **Vite** | `8.3.5` (`@vitejs/plugin-react 6.1.2`) | Development server and production bundler |
| **Tailwind CSS** | `4.3.4` (`@tailwindcss/vite`) | Utility-first responsive UI and print styling |
| **React Router** | `7.18.5` (`react-router-dom`) | Client-side routing and `ProtectedRoute` role guards |
| **Axios** | `1.21.0` | HTTP client with JWT request interceptor |
| **Lucide React** | `1.68.0` | Icon library across portals and clinical views |
| **React Hot Toast** | `2.6.1` | Toast notification feedback |
| **Oxlint** | `1.89.0` | Frontend static linting (`npm run lint`) |

### Backend (`backend/medicare-backend/pom.xml`)
| Technology | Version / Configuration | Purpose |
| :--- | :--- | :--- |
| **Java** | `21` (Eclipse Temurin JDK/JRE) | Core backend runtime language |
| **Spring Boot** | `4.1.2` (`spring-boot-starter-parent`) | Application framework and auto-configuration |
| **Spring Web MVC** | Starter Web MVC | REST controllers, validation, and `SseEmitter` streaming |
| **Spring Security** | Starter Security | Stateless JWT filter chain, `BCryptPasswordEncoder`, `@EnableMethodSecurity` |
| **Spring Data JPA / Hibernate** | Starter Data JPA | Entity ORM, JPQL/native queries, pessimistic & advisory locking |
| **JJWT** | `0.12.6` (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) | JWT creation, signing, and verification |
| **Spring Boot Validation** | Starter Validation | Jakarta Bean Validation (`@Valid`, `@NotBlank`, etc.) |
| **Spring Boot Mail** | Starter Mail | Gmail SMTP OTP email dispatch (`smtp.gmail.com:587`) |
| **PostgreSQL JDBC Driver** | `org.postgresql:postgresql` | Database connectivity |
| **Maven & Lombok** | Maven Wrapper / Docker Maven 3.9 | Dependency management and build compilation |

### Database & Hosting
| Component | Technology | Details |
| :--- | :--- | :--- |
| **Database** | PostgreSQL | Schema `public`, `ddl-auto=none`, `PostgreSQLDialect`; managed on Supabase (AWS `ap-south-1`, backup archive header shows PostgreSQL 17.11) |
| **Frontend Hosting** | Vercel | SPA rewrite configuration in `frontend/vercel.json` |
| **Backend Hosting** | Render | Multi-stage Docker image (`backend/medicare-backend/Dockerfile`) |

### Development Tools
- Visual Studio Code
- IntelliJ IDEA
- **Antigravity**
- **ChatGPT**
- Git & GitHub
- Postman
- pgAdmin
