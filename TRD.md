# Technical Requirements Document (TRD)

> **Hospital Management System - Complete Technical Specifications**

**Document Version:** 1.0 | **Date:** 2026-06-14 | **Classification:** Internal

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Overview](#system-overview)
3. [Functional Requirements](#functional-requirements)
4. [Non-Functional Requirements](#non-functional-requirements)
5. [System Architecture](#system-architecture)
6. [Database Design](#database-design)
7. [API Specifications](#api-specifications)
8. [Security Requirements](#security-requirements)
9. [Performance Requirements](#performance-requirements)
10. [Deployment & Infrastructure](#deployment--infrastructure)

---

## 1. Introduction

### Purpose

This Technical Requirements Document (TRD) outlines the complete technical specifications for the Hospital Management System (HMS), a comprehensive healthcare operations platform designed to manage appointments, patient records, medical reports, and administrative functions.

### Scope

| Aspect | Coverage |
|--------|----------|
| **System Modules** | Authentication, Appointments, Medical Records, Reports, Admin |
| **User Roles** | Patients, Doctors, Administrators |
| **Platforms** | Web (React), API (Flask) |
| **Integration Points** | Email service, Payment gateway (future) |

### Constraints

- [RED] **Critical:** HIPAA compliance required for patient data
- [YELLOW] **Important:** Multi-timezone support mandatory
- [GREEN] **Nice-to-have:** Mobile app (Phase 2)

---

## 2. System Overview

### High-Level Architecture

```
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
|                 Presentation Layer                              |
|    +-----+-----+-----+-----+-----+-----+-----+-----+-----+      |
|    | Admin Panel   | Doctor Portal | Patient Portal |      |
|    +-----+-----+-----+-----+-----+-----+-----+-----+-----+      |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                         | REST API (JSON)
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
|                Application Layer                                |
|    +-----+-----+-----+-----+-----+-----+-----+-----+-----+      |
|    | Auth    | Appointment | Medical         |      |
|    | Service | Service     | Records Svc     |      |
|    +-----+-----+-----+-----+-----+-----+-----+-----+-----+      |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                         |
    +----+----+----+----+----+
    |    |    |    |    |    |
    v    v    v    v    v    v
 [DB] [Cache] [Queue] [Email] [Log]
```

| Layer | Technology | Responsibility |
|-------|-----------|-----------------|
| **Presentation** | React 18+ | User interfaces |
| **Application** | Flask 2.0+ | Business logic |
| **Persistence** | SQLAlchemy + SQLite/PostgreSQL | Data storage |
| **Cache** | Redis | Performance |
| **Queue** | Celery + RabbitMQ | Async tasks |

---

## 3. Functional Requirements

### 3.1 Authentication & Authorization

#### FR-AUTH-001: User Registration

| Requirement | Specification |
|------------|-----------------|
| **Input** | username, email, password, role |
| **Validation** | Email format, password strength (min 8 chars) |
| **Processing** | Hash password with bcrypt, create user account |
| **Output** | User account created, JWT token |
| **Error Handling** | Duplicate email/username check |

Acceptance Criteria:
- [OK] Registration form validates all fields
- [OK] Password hashed before storage
- [OK] Duplicate email rejected
- [OK] Confirmation email sent
- [OK] User activated after verification

#### FR-AUTH-002: User Login

| Component | Requirement |
|-----------|-------------|
| **Input** | email/username, password |
| **Validation** | Account exists, password matches |
| **Token Generation** | JWT with 24-hour expiry |
| **Storage** | Token in HTTP-only cookie |
| **Refresh** | Refresh token valid for 30 days |

#### FR-AUTH-003: Role-Based Access Control

| Role | Permissions | Dashboard |
|------|-----------|-----------|
| **Patient** | View own records, Book appointments, Generate reports | Patient Portal |
| **Doctor** | View patient records, Manage availability, Update records | Doctor Portal |
| **Admin** | Manage users, View analytics, System configuration | Admin Panel |

### 3.2 Appointment Management

#### FR-APT-001: View Available Slots

```
Endpoint: GET /api/doctors/{doctor_id}/availability
Parameters: date, week, month
Response: Available time slots (30-min intervals)
```

| Time Slot | Status | Status |
|-----------|--------|--------|
| 09:00-09:30 | Available | [OK] |
| 09:30-10:00 | Booked | [X] |
| 10:00-10:30 | Available | [OK] |

#### FR-APT-002: Book Appointment

| Field | Type | Validation |
|-------|------|-----------|
| **doctor_id** | Integer | Must exist |
| **date** | Date | >= Today, within 30 days |
| **time** | Time | 09:00-17:00, available slot |
| **reason** | String | Max 500 chars |

Workflow:
```
1. Patient selects doctor
2. Check availability
3. Validate time slot
4. Create appointment record
5. Send confirmation email
6. Update doctor's calendar
7. Return appointment ID
```

#### FR-APT-003: Appointment Reminders

| Trigger | Timing | Content |
|---------|--------|---------|
| **Reminder Email** | 24 hours before | Date, time, location |
| **SMS Notification** | 2 hours before | Appointment reminder |
| **In-App Alert** | 1 hour before | Push notification |

#### FR-APT-004: Appointment Status Management

```
Workflow:
PENDING [>] CONFIRMED [>] COMPLETED
  |
  [CANCEL] (can happen at any stage)

Status Rules:
- Can only cancel 24hrs before appointment
- Completed automatically on appointment date
- Cancellation notifies both parties
```

### 3.3 Medical Records Management

#### FR-MED-001: Patient Records

| Record Type | Data Fields | Retention |
|------------|-----------|-----------|
| **Medical History** | Diagnosis, medications, allergies | Lifetime |
| **Consultation Notes** | Date, doctor, symptoms, treatment | Lifetime |
| **Test Results** | Lab test, results, date | 7 years |
| **Prescriptions** | Medication, dosage, duration | 3 years |
| **Attachments** | Files, X-rays, scans | 10 years |

#### FR-MED-002: Record Access Control

```
Access Rules:
+-----+----+----+----+
| User Role   | Own Record | Dept Data | All Records |
+-----+----+----+----+
| Patient     | READ       | -         | -           |
| Doctor      | READ/WRITE | READ      | -           |
| Admin       | READ       | READ      | READ/WRITE  |
+-----+----+----+----+
```

### 3.4 Report Generation

#### FR-REP-001: Generate Medical Report

| Parameter | Value | Example |
|-----------|-------|---------|
| **Format** | String | PDF, CSV, HTML |
| **Period** | Date range | Last 3 months |
| **Type** | String | Medical history, Lab results |
| **Include Attachments** | Boolean | true/false |

#### FR-REP-002: Export Options

Report Generation Process:
1. Collect patient data
2. Filter by date range
3. Generate document (async task)
4. Email to patient
5. Store in cloud
6. Provide download link

Export Formats:

| Format | Speed | File Size | Use Case |
|--------|-------|-----------|----------|
| **CSV** | [FAST] Fast | Small | Data analysis |
| **HTML** | [FAST] Fast | Medium | Email, Web view |
| **PDF** | [MED] Medium | Large | Print, Archive |

### 3.5 Admin Functions

#### FR-ADM-001: Dashboard Analytics

```
Required Metrics:
+-------+------+------+-------+
| Dashboard KPIs                |
+-------+------+------+-------+
| Total Users:           [COUNT] |
| Active Users (30d):    [COUNT] |
| Appointments Today:    [COUNT] |
| Pending Reports:       [COUNT] |
| System Health:         [PERCENT] |
| Response Time:         [AVG ms] |
| Error Rate:            [PERCENT] |
+-------+------+------+-------+
```

#### FR-ADM-002: User Management

| Action | Requirements | Output |
|--------|-------------|--------|
| **Create User** | Valid role, unique email | User ID |
| **Update User** | Role, status | Confirmation |
| **Delete User** | Archive data | Success |
| **Reset Password** | Email verification | New temp password |
| **Bulk Import** | CSV file | Import report |

---

## 4. Non-Functional Requirements

### 4.1 Performance Requirements

#### NFR-PERF-001: Response Times

```
+-------+------+------+-------+
| API Response Time SLAs        |
+-------+------+------+-------+
| Simple queries:        <100ms (P95) |
| Complex queries:       <500ms (P95) |
| File uploads:          <2s (P95)    |
| Report generation:     <3s (P95)    |
| Email sending:         Async        |
+-------+------+------+-------+
```

#### NFR-PERF-002: Throughput

| Metric | Target | Acceptable Range |
|--------|--------|------------------|
| **Concurrent Users** | 500 | 400-600 |
| **Requests/Second** | 1000 | 800-1200 |
| **Database Connections** | 50 | 40-100 |
| **Memory Usage** | <500MB | <1GB |

#### NFR-PERF-003: Caching Strategy

```
Cache Layers:
1. HTTP Cache (browser)        - 1 hour
2. Redis Cache (server)        - 5 mins
3. Database Query Cache        - 10 mins
4. CDN Cache (static assets)   - 1 day

Cache Invalidation:
- Manual invalidation on updates
- TTL-based expiration
- Event-based invalidation (Celery)
```

### 4.2 Scalability Requirements

#### NFR-SCAL-001: Horizontal Scaling

```
Current Setup:
+- Single Flask server
+- Single Redis instance
+- Single Database
+- Celery workers (horizontal)

Future Setup (Ready):
+- Load-balanced Flask servers
+- Redis cluster
+- Database replicas
+- Auto-scaling Celery workers
+- CDN for static assets
```

#### NFR-SCAL-002: Data Growth

| Metric | Year 1 | Year 3 | Year 5 |
|--------|--------|--------|--------|
| **Users** | 1,000 | 10,000 | 100,000 |
| **Appointments** | 50,000 | 500,000 | 5M |
| **Database Size** | 5GB | 50GB | 500GB |
| **Daily Requests** | 100K | 1M | 10M |

### 4.3 Reliability & Availability

#### NFR-REL-001: Uptime SLA

| Target | Commitment | Annual Downtime |
|--------|-----------|-----------------|
| **99.9%** | Enterprise | 8.76 hours |
| **99.5%** | Current | 43.8 hours |
| **99.0%** | Standard | 87.6 hours |

#### NFR-REL-002: Disaster Recovery

| RTO | RPO | Strategy |
|-----|-----|----------|
| **Recovery Time Objective** | 1 hour | Hot standby ready |
| **Recovery Point Objective** | 15 mins | Real-time replication |
| **Backup Frequency** | Hourly | Incremental backups |
| **Retention Policy** | 30 days | Versioned snapshots |

### 4.4 Security Requirements

#### NFR-SEC-001: Data Protection

```
Encryption Standards:
+- Data in Transit:     TLS 1.2+ (HTTPS)
+- Data at Rest:        AES-256
+- Password Hashing:    bcrypt (12 rounds)
+- Token Encryption:    JWT with HS256/RS256
+- PII Masking:         Automatic in logs
```

#### NFR-SEC-002: Compliance Requirements

| Standard | Coverage | Implementation |
|----------|----------|-----------------|
| **HIPAA** | Patient data | [YELLOW] In Progress |
| **GDPR** | Data privacy | [OK] Complete |
| **SOC2** | Security controls | [YELLOW] Partial |
| **HIPAA** | Audit logs | [YELLOW] In Progress |

#### NFR-SEC-003: Authentication & Authorization

```
Authentication Methods:
1. Email + Password (Primary)
2. JWT Token (API)
3. OAuth 2.0 (Future - Google, Microsoft)
4. Two-Factor Authentication (Future)

Authorization Model:
- Role-Based Access Control (RBAC)
- Attribute-Based Access Control (ABAC) - Future
```

### 4.5 Maintainability Requirements

#### NFR-MAINT-001: Code Quality

| Metric | Target | Tool |
|--------|--------|------|
| **Code Coverage** | >80% | pytest, coverage.py |
| **Cyclomatic Complexity** | <10 | radon |
| **Documentation** | 100% of APIs | Sphinx, Swagger |
| **Code Style** | PEP 8 | flake8, black |

#### NFR-MAINT-002: Logging & Monitoring

```
Log Levels:
+- DEBUG:   Development diagnostics
+- INFO:    Application events
+- WARNING: Recoverable issues
+- ERROR:   Error conditions
+- CRITICAL: System failures

Retention: 30 days hot, 1 year archive
```

---

## 5. System Architecture

### 5.1 Layered Architecture

```
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
|        Presentation Layer (React)             |
|  Admin | Doctor Dashboard | Patient Portal   |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                         | HTTP/REST
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
|        API Layer (Flask Blueprints)           |
|  /auth | /appointments | /records | /reports |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                         |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
|        Business Logic Layer                   |
|  Services: Auth, Appointment, Patient, Admin |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                         |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
|        Data Access Layer                      |
|  Repositories: User, Doctor, Appointment     |
|  ORM: SQLAlchemy Models                      |
+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                         |
    +----+----+----+----+----+
    |    |    |    |    |    |
    v    v    v    v    v    v
  [DB] [Cache] [Queue] [Mail] [Log]
```

### 5.2 Component Diagram

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React 18, Redux | User interfaces |
| **API Server** | Flask 2.0 | REST API endpoints |
| **Database** | PostgreSQL/SQLite | Persistent storage |
| **Cache** | Redis 6+ | Session & data cache |
| **Task Queue** | Celery 5 | Async job processing |
| **Email** | Flask-Mail/SMTP | Email notifications |
| **Authentication** | Flask-JWT | Token management |
| **ORM** | SQLAlchemy 1.4+ | Database abstraction |

---

## 6. Database Design

### 6.1 Entity Relationship Diagram

```
Users (1) ---------- (M) Doctors
 |                       |
 |                       +- (M) Appointments
 |                       |
 |                       +- (1) Department
 |
 +----------- (1) Patient

Appointments (M) ---- (1) Doctors
         |
         +--- (1) Patients

Medical_Reports (M) - (1) Patients
         |
         +--- (1) Doctors
```

### 6.2 Core Tables

#### Users Table

| Column | Type | Constraints | Index |
|--------|------|-------------|-------|
| **id** | INT | PK | [OK] |
| **username** | VARCHAR(80) | UNIQUE, NOT NULL | [OK] |
| **email** | VARCHAR(120) | UNIQUE, NOT NULL | [OK] |
| **password_hash** | VARCHAR(255) | NOT NULL | - |
| **role** | VARCHAR(20) | NOT NULL | [OK] |
| **active** | BOOLEAN | DEFAULT TRUE | [OK] |
| **created_at** | DATETIME | DEFAULT NOW | [OK] |

#### Appointments Table

| Column | Type | Constraints | Index |
|--------|------|-------------|-------|
| **id** | INT | PK | [OK] |
| **patient_id** | INT | FK, NOT NULL | [OK] |
| **doctor_id** | INT | FK, NOT NULL | [OK] |
| **appointment_date** | DATE | NOT NULL | [OK] |
| **appointment_time** | TIME | NOT NULL | - |
| **status** | VARCHAR(20) | DEFAULT 'pending' | [OK] |
| **reason** | TEXT | - | - |
| **created_at** | DATETIME | DEFAULT NOW | [OK] |
| **updated_at** | DATETIME | DEFAULT NOW | - |

#### Medical_Reports Table

| Column | Type | Constraints | Index |
|--------|------|-------------|-------|
| **id** | INT | PK | [OK] |
| **patient_id** | INT | FK, NOT NULL | [OK] |
| **doctor_id** | INT | FK, NOT NULL | - |
| **content** | TEXT | NOT NULL | - |
| **file_path** | VARCHAR(255) | - | - |
| **report_type** | VARCHAR(50) | - | [OK] |
| **created_at** | DATETIME | DEFAULT NOW | [OK] |

### 6.3 Database Indexing Strategy

```
Primary Indexes (for queries):
+- users.email               - Fast login
+- users.username            - User lookup
+- appointments.patient_id   - Patient's appointments
+- appointments.doctor_id    - Doctor's appointments
+- appointments.status       - Status filtering
+- medical_reports.patient_id - Patient records
+- medical_reports.created_at - Recent reports

Composite Indexes:
+- (patient_id, status) - Patient appointments by status
+- (doctor_id, appointment_date) - Doctor's day schedule
+- (patient_id, created_at DESC) - Recent patient records
```

---

## 7. API Specifications

### 7.1 Authentication Endpoints

#### POST /api/auth/register

```json
Request:
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "role": "patient"
}

Response: 201 Created
{
  "user_id": 123,
  "username": "john_doe",
  "email": "john@example.com",
  "role": "patient",
  "token": "eyJ0eXAiOiJKV1Q..."
}
```

#### POST /api/auth/login

```json
Request:
{
  "email": "john@example.com",
  "password": "SecurePass123"
}

Response: 200 OK
{
  "access_token": "eyJ0eXAiOiJKV1Q...",
  "refresh_token": "eyJ0eXAiOiJKV1Q...",
  "expires_in": 86400,
  "user": {
    "id": 123,
    "username": "john_doe",
    "role": "patient"
  }
}

Error Response: 401 Unauthorized
{
  "error": "Invalid credentials",
  "message": "Email or password incorrect"
}
```

### 7.2 Appointment Endpoints

#### GET /api/doctors/{doctor_id}/availability

```json
Query Parameters: ?date=2026-07-15&format=day

Response: 200 OK
{
  "doctor_id": 1,
  "date": "2026-07-15",
  "slots": [
    {
      "start_time": "09:00",
      "end_time": "09:30",
      "available": true
    },
    {
      "start_time": "09:30",
      "end_time": "10:00",
      "available": false
    }
  ]
}
```

#### POST /api/appointments

```json
Request:
{
  "doctor_id": 1,
  "appointment_date": "2026-07-15",
  "appointment_time": "10:00",
  "reason": "Annual checkup"
}

Response: 201 Created
{
  "appointment_id": 456,
  "patient_id": 123,
  "doctor_id": 1,
  "appointment_date": "2026-07-15",
  "appointment_time": "10:00",
  "status": "confirmed",
  "created_at": "2026-06-14T10:30:00Z"
}
```

#### PUT /api/appointments/{appointment_id}

```json
Request:
{
  "status": "completed",
  "notes": "Patient showed positive progress"
}

Response: 200 OK
{
  "appointment_id": 456,
  "status": "completed",
  "updated_at": "2026-06-14T14:45:00Z"
}
```

### 7.3 Medical Records Endpoints

#### GET /api/patients/{patient_id}/records

```json
Query: ?type=medical_history&limit=10&offset=0

Response: 200 OK
{
  "total": 45,
  "records": [
    {
      "id": 1,
      "type": "medical_history",
      "created_at": "2026-01-15",
      "doctor": "Dr. Smith",
      "summary": "Hypertension diagnosed"
    }
  ]
}
```

---

## 8. Security Requirements

### 8.1 Authentication & Authorization

```
Security Layers:

1. Password Security
   +- Minimum 8 characters
   +- Bcrypt hashing (salt rounds: 12)
   +- No plaintext storage
   +- Password history tracking

2. JWT Token Management
   +- Algorithm: HS256
   +- Expiry: 24 hours
   +- Refresh token: 30 days
   +- HTTP-only cookies
   +- CSRF protection

3. Role-Based Access Control (RBAC)
   +- Patient: Own records only
   +- Doctor: Assigned patients
   +- Admin: All access (audit logged)
   +- Staff: Department access
```

### 8.2 Data Protection

| Data Type | Protection | Method |
|-----------|-----------|--------|
| **Patient PII** | Encryption + Masking | AES-256 |
| **Medical Data** | Encryption | AES-256 |
| **Passwords** | Hashing | bcrypt |
| **API Tokens** | Signing | HS256 |
| **Communications** | TLS 1.2+ | HTTPS |

---

## 9. Performance Requirements

### 9.1 Performance Targets

| Operation | Target | Method |
|-----------|--------|--------|
| **Login** | <200ms | JWT cache |
| **Appointment lookup** | <100ms | Redis cache |
| **Patient record fetch** | <300ms | Query optimization + cache |
| **Report generation** | <3s | Async Celery task |
| **Email sending** | Async | Background queue |

---

## 10. Deployment & Infrastructure

### 10.1 Deployment Architecture

```
Development                  Staging                Production
+- Local SQLite      +- PostgreSQL DB       +- PostgreSQL RDS
    Single server         Test Redis              Replicated Redis
    Mock email           Real SMTP               Real SMTP
                         staging.local           production.com
```

### 10.2 Infrastructure Requirements

| Environment | CPU | RAM | Storage | Database |
|-------------|-----|-----|---------|----------|
| **Dev** | 2 cores | 4GB | 50GB | SQLite |
| **Staging** | 4 cores | 8GB | 100GB | PostgreSQL 10GB |
| **Production** | 8 cores | 16GB | 500GB | PostgreSQL 100GB |

### 10.3 Monitoring & Alerting

| Metric | Alert Threshold | Action |
|--------|-----------------|--------|
| **API Response Time** | >500ms | Page oncall |
| **Error Rate** | >1% | Alert team |
| **CPU Usage** | >80% | Scale up |
| **Memory Usage** | >85% | Investigate |
| **Database Connections** | >90 of 100 | Scale database |
| **Uptime** | <99.5% | Incident |

---

## 11. Acceptance Criteria

### Must Have

- [OK] User authentication & role-based access
- [OK] Appointment scheduling system
- [OK] Medical records management
- [OK] Report generation & export
- [OK] Email notifications
- [OK] Admin dashboard
- [OK] Security compliance (GDPR)

### Should Have

- [YELLOW] Advanced analytics
- [YELLOW] Performance optimization
- [YELLOW] Automated backups
- [YELLOW] API documentation

### Nice to Have

- [PENDING] Mobile app
- [PENDING] Video consultation
- [PENDING] AI recommendations
- [PENDING] Multi-language support

---

## Document Maintenance

| Aspect | Owner | Review Frequency |
|--------|-------|-----------------|
| **Technical Requirements** | Tech Lead | Quarterly |
| **Database Schema** | DBA | As needed |
| **API Specifications** | API Architect | Per release |
| **Security Requirements** | Security Officer | Annually |
| **Performance SLAs** | DevOps Lead | Monthly |

---

<div align="center">

**Document Version:** 1.0 | **Last Updated:** 2026-06-14

[View Development Roadmap] | [Report an Issue] | [Contact Technical Team]

</div>
