# 🏥 MediCare
### The Healthcare Administration Console

<p align="center">
  A Modern Digital Healthcare Platform
</p>

<p align="center">
  Connecting Patients, Doctors, and Administrators Through Technology.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.1.2-6DB33F?style=for-the-badge&logo=springboot" />
  <img src="https://img.shields.io/badge/React-19.3.1-61DAFB?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Full_Stack-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Authentication-JWT-black?style=flat-square" />
  <img src="https://img.shields.io/badge/API-REST-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Notifications-SSE-purple?style=flat-square" />
</p>

---

## 📌 About MediCare

**MediCare – The Healthcare Administration Console** is a full-stack healthcare operations platform designed to connect administrators, doctors, and patients through a unified digital environment.

Built using **Java 21, Spring Boot, React.js, and PostgreSQL**, MediCare brings essential healthcare workflows together, including appointment scheduling, electronic health records (EHR), digital prescriptions, notifications, and administrative analytics.

The application provides dedicated role-based portals, secure authentication, RESTful APIs, and structured healthcare data management.

### 🎯 Our Vision

To create a connected digital healthcare environment that makes everyday healthcare operations simpler, more accessible, secure, and efficient.

---

## 💡 Problem Statement

Healthcare facilities can face operational challenges when relying on manual processes or disconnected systems.

MediCare addresses important challenges such as:

- **Appointment Conflicts:** Preventing overlapping reservations and double-booking.
- **Disconnected Medical Records:** Organizing patient medical history, allergies, vitals, and consultation records.
- **Prescription Traceability:** Supporting prescription authenticity and verification.
- **Delayed Notifications:** Providing timely updates to patients, doctors, and administrators.
- **Limited Administrative Visibility:** Offering centralized dashboards, analytics, and reports.

---

## ✨ Core Features

### 👨‍💼 Admin Portal

- Administrative dashboard and healthcare activity summaries.
- Patient and doctor directory management.
- Doctor onboarding and specialization management.
- Appointment coordination and status management.
- Contact message management.
- Activity notifications and notification preferences.
- Admin profile and security settings.
- Analytics, reports, and CSV exports.
- Administrative audit trail.

### 👨‍⚕️ Doctor Portal

- Doctor dashboard and appointment overview.
- Patient records and medical history access.
- Doctor profile management.
- Availability and schedule management.
- Consultation records and patient vitals.
- Medical document access.
- Digital prescription services.
- Activity notifications.

### 🧑‍🤝‍🧑 Patient Portal

- Patient registration and login.
- Doctor directory and specialization discovery.
- Available appointment slot discovery.
- Appointment booking and tracking.
- Patient profile management.
- Electronic medical history.
- Prescription history.
- Activity notifications.

### 🩺 Electronic Health Records (EHR)

- Patient allergies and chronic conditions.
- Consultation notes.
- Patient vitals and BMI calculation.
- Chronological medical history.
- Medical document upload and retrieval.

### 💊 Digital Prescriptions

- Structured digital prescription records.
- Unique prescription verification codes.
- Public prescription authenticity verification.
- Privacy-conscious public verification responses.

### 🔔 Notifications & Analytics

- Database-backed activity notifications.
- Real-time notification delivery using Server-Sent Events (SSE).
- Scheduled appointment reminders.
- Administrative analytics and reporting.
- Appointment and doctor workload insights.

### 🔐 Authentication & Security

- Spring Security.
- JWT-based authentication.
- Role-based access control.
- BCrypt password hashing.
- Protected frontend routes.
- OTP-based password recovery.
- Backend request validation.
- Service-layer resource ownership checks.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| React | 19.3.1 | Component-based user interface |
| Vite | 8.3.5 | Development server and build tool |
| JavaScript | ES6+ | Application logic |
| Tailwind CSS | 4.3.4 | Responsive styling |
| React Router | 7.18.5 | Client-side routing |
| Axios | 1.21.0 | HTTP client and API integration |
| Lucide React | 1.68.0 | Interface icons |

### Backend

| Technology | Version / Configuration | Purpose |
|---|---|---|
| Java | 21 | Programming language |
| Spring Boot | 4.1.2 | Backend framework |
| Spring Web MVC | — | REST API development |
| Spring Data JPA | — | Database access |
| Hibernate | — | ORM |
| Spring Security | — | Authentication and authorization |
| JJWT | 0.12.6 | JWT implementation |
| Maven | — | Dependency management |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| Spring Data JPA | Data persistence |
| Hibernate | Object-relational mapping |
| SQL Migrations | Schema and database changes |

### Development Tools

- Visual Studio Code
- IntelliJ IDEA
- Git and GitHub
- Postman
- pgAdmin
- Antigravity
- ChatGPT

---

## 🏗️ System Architecture

MediCare follows a **three-tier client-server architecture** that separates the presentation layer, application logic, and database layer.

```text
              ┌──────────────────────────────┐
              │       React Frontend         │
              │                              │
              │    Admin | Doctor | Patient  │
              └──────────────┬───────────────┘
                             │
                       Axios / HTTP
                       REST APIs / SSE
                             │
                             ▼
              ┌──────────────────────────────┐
              │     Spring Boot Backend      │
              │                              │
              │        Controllers           │
              │          Services             │
              │        Repositories           │
              │     Spring Security + JWT    │
              └──────────────┬───────────────┘
                             │
                      Spring Data JPA
                         Hibernate
                             │
                             ▼
              ┌──────────────────────────────┐
              │         PostgreSQL           │
              │                              │
              │       Healthcare Data        │
              └──────────────────────────────┘
```

### Request-Response Lifecycle

1. A user interacts with the React frontend.
2. Axios sends an HTTP request to the Spring Boot backend.
3. CORS configuration and the JWT security filter process the request.
4. Spring Security checks authentication and authorization.
5. The controller receives the request and validates input.
6. The service layer executes business logic and transaction handling.
7. Spring Data JPA and Hibernate communicate with PostgreSQL through repositories.
8. The backend returns the appropriate response to the frontend.

---

## 🔄 Application Workflows

### Appointment Booking Workflow

1. Patient selects a doctor and available appointment slot.
2. The backend validates the requested appointment interval.
3. PostgreSQL transaction-level advisory locks help prevent concurrent booking conflicts.
4. The system creates a temporary `PENDING` reservation hold.
5. The doctor or administrator confirms the appointment.
6. A queue number is assigned after confirmation.
7. Relevant users receive notifications.

### Doctor Consultation Workflow

1. Doctor views assigned appointments.
2. Doctor accesses the patient's permitted medical records.
3. Doctor records consultation notes and patient vitals.
4. Doctor issues a digital prescription after the appointment is completed.
5. The patient can access their medical history and prescription information.

---

## 📂 Project Structure

```text
MediCare/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── sections/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   └── medicare-backend/
│       ├── src/
│       │   ├── main/
│       │   │   ├── java/com/medicare/backend/
│       │   │   │   ├── config/
│       │   │   │   ├── controller/
│       │   │   │   ├── dto/
│       │   │   │   ├── entity/
│       │   │   │   ├── enums/
│       │   │   │   ├── repository/
│       │   │   │   ├── scheduler/
│       │   │   │   ├── security/
│       │   │   │   └── service/
│       │   │   └── resources/
│       │   └── test/
│       ├── pom.xml
│       └── Dockerfile
│
├── database/
│   └── migrations/
│
├── docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── APPLICATION_WORKFLOW.md
│   ├── FRONTEND_DOCUMENTATION.md
│   ├── BACKEND_DOCUMENTATION.md
│   ├── DATABASE_DOCUMENTATION.md
│   ├── SECURITY_DOCUMENTATION.md
│   ├── API_DOCUMENTATION.md
│   └── DEPLOYMENT_DOCUMENTATION.md
│
├── postman/
├── .gitignore
└── README.md
```

---

## ⚙️ Getting Started

Follow these instructions to run MediCare locally.

### Prerequisites

Install the following:

- Java JDK 21
- Node.js and npm
- PostgreSQL
- Apache Maven
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/patilyogeshofficial/MediCare.git
```

Navigate to the project directory:

```bash
cd MediCare
```

### 2. Configure PostgreSQL

Create the database:

```sql
CREATE DATABASE medicare_db;
```

Configure the required database credentials and application secrets through environment variables.

### 3. Configure Backend Environment Variables

Configure the following variables in your backend environment:

```env
DB_URL=your_postgresql_jdbc_url
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password

JWT_SECRET=your_jwt_secret

CORS_ALLOWED_ORIGINS=your_frontend_origin

MAIL_USERNAME=your_email_address
MAIL_APP_PASSWORD=your_email_app_password

UPLOAD_DIR=your_upload_directory
```

**Security note:** Never commit actual passwords, JWT secrets, email credentials, or other sensitive environment values to GitHub.

### 4. Run the Backend

Navigate to the backend directory:

```bash
cd backend/medicare-backend
```

Start the Spring Boot application:

```bash
mvn spring-boot:run
```

Backend base URL:

```text
http://localhost:8080
```

### 5. Configure and Run the Frontend

Open another terminal:

```bash
cd MediCare/frontend
```

Install dependencies:

```bash
npm install
```

Configure the frontend API URL:

```env
VITE_API_BASE_URL=http://localhost:8080/api
```

Start the Vite development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

## 🔗 Backend API Overview

The backend exposes RESTful endpoints under:

```text
http://localhost:8080/api
```

Representative API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Patient registration |
| POST | `/api/auth/login` | User authentication |
| GET | `/api/doctors` | Doctor directory |
| GET | `/api/appointments/available-slots` | Available appointment slots |
| POST | `/api/appointments` | Appointment booking |
| POST | `/api/prescriptions` | Prescription creation |
| GET | `/api/medical-records/my` | Patient medical records |
| GET | `/api/notifications/stream` | Real-time notification stream |
| GET | `/api/public/prescriptions/verify/{code}` | Public prescription verification |

Protected endpoints require a JWT bearer token:

```http
Authorization: Bearer <JWT_TOKEN>
```

For the complete API reference, request payloads, authentication requirements, and response details, see the API documentation.

---

## ☁️ Deployment Architecture

MediCare uses a distributed deployment architecture:

| Layer | Platform | Responsibility |
|---|---|---|
| Frontend | Vercel | React and Vite application hosting |
| Backend | Render | Spring Boot API hosting using Docker |
| Database | Supabase | Managed PostgreSQL database |

```text
             Users / Web Browser
                     │
                     ▼
             Vercel - React SPA
                     │
                  HTTPS
                 REST / SSE
                     │
                     ▼
             Render - Spring Boot
                     │
                JDBC / SSL
                     │
                     ▼
             Supabase PostgreSQL
```

*Note: Deployment architecture describes the configured hosting approach; current live service availability and production verification should be checked separately.*

---

## 📊 Development Status

The V2.0 implementation phase includes the following major modules:

| Module | Implementation Status |
|---|---|
| React Frontend | Implemented |
| Spring Boot Backend | Implemented |
| PostgreSQL Integration | Implemented |
| Authentication and Authorization | Implemented |
| Admin Dashboard | Implemented |
| Admin Management Modules | Implemented |
| Doctor Portal | Implemented |
| Patient Portal | Implemented |
| Appointment Scheduling | Implemented |
| Electronic Health Records | Implemented |
| Digital Prescriptions | Implemented |
| Notifications | Implemented |
| Admin Analytics and Reports | Implemented |
| Audit Logging | Implemented |

**Verification note:** Implementation status does not imply that every workflow has passed automated testing, final security auditing, or production verification. Prescription immutability and versioning enhancements under V2.1, including their database migration, require separate completion and verification.

---

## 📚 Project Documentation

Explore the detailed technical documentation:

| Document | Description |
|---|---|
| [Project Overview](docs/PROJECT_OVERVIEW.md) | Introduction, objectives, features, and scope |
| [System Architecture](docs/SYSTEM_ARCHITECTURE.md) | Application architecture and request lifecycle |
| [Application Workflow](docs/APPLICATION_WORKFLOW.md) | Admin, doctor, and patient workflows |
| [Frontend Documentation](docs/FRONTEND_DOCUMENTATION.md) | React components, routing, and API integration |
| [Backend Documentation](docs/BACKEND_DOCUMENTATION.md) | Spring Boot layers, controllers, services, and DTOs |
| [Database Documentation](docs/DATABASE_DOCUMENTATION.md) | Database schema, relationships, and constraints |
| [Security Documentation](docs/SECURITY_DOCUMENTATION.md) | JWT, Spring Security, and access control |
| [API Documentation](docs/API_DOCUMENTATION.md) | REST API reference |
| [Deployment Documentation](docs/DEPLOYMENT_DOCUMENTATION.md) | Hosting, configuration, and deployment |

---

## 🚀 Future Improvements

- Comprehensive automated and end-to-end testing.
- Further security and authorization reviews.
- Performance optimization.
- Accessibility and UI/UX improvements.
- Further prescription lifecycle enhancements.
- Additional healthcare analytics and reporting.
- Continued workflow validation and reliability improvements.

---

## 🎯 Project Objectives

- Build a real-world Java Full Stack application.
- Develop RESTful APIs using Spring Boot.
- Implement secure authentication and role-based authorization.
- Manage relational data using PostgreSQL and Hibernate with JPA.
- Build responsive user interfaces using React.js.
- Apply layered architecture and separation of concerns.
- Handle appointment scheduling and data integrity.
- Integrate real-time communication using Server-Sent Events.
- Maintain source code and project documentation using Git and GitHub.

---

## 👨‍💻 Developer

**Yogesh Patil**

Computer Engineering | Java Full Stack Developer

- GitHub: [@patilyogeshofficial](https://github.com/patilyogeshofficial)
- Project Repository: [MediCare](https://github.com/patilyogeshofficial/MediCare)

---

<p align="center">
  <strong>Built with ❤️ using Java, Spring Boot, React.js, and PostgreSQL.</strong>
</p>

<p align="center">
  MediCare – Simplifying Digital Healthcare Operations.
</p>
