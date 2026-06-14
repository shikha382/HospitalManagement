# Hospital Management System

> **A Modern, Feature-Rich Hospital Management Platform Built with Flask & React**

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.0%2B-black?logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-18%2B-61DAFB?logo=react&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Database Schema](#database-schema)
- [API Endpoints](#api-endpoints)
- [Contributing](#contributing)

---

## Overview

A comprehensive hospital management system designed to streamline healthcare operations, from patient appointment scheduling to medical records management and administrative dashboards. The platform supports multiple user roles with role-based access control and provides real-time notifications through email integration.

| Aspect | Details |
|--------|---------|
| **Purpose** | Complete hospital operations management |
| **Target Users** | Patients, Doctors, Administrators |
| **Primary Focus** | Appointment scheduling, Patient records, Reports |
| **Scalability** | Enterprise-grade with async task processing |

---

## Key Features

### User Management
- [OK] Multi-role authentication (Patient, Doctor, Admin)
- [OK] Secure password hashing & JWT tokens
- [OK] User account activation/deactivation
- [OK] Profile management & role-based permissions

### Appointment System
- [OK] Doctor availability scheduling
- [OK] Patient appointment booking
- [OK] Automatic reminder emails
- [OK] Appointment status tracking (pending, confirmed, completed, cancelled)

### Medical Records & Reports
- [OK] Patient medical history
- [OK] Doctor consultation notes
- [OK] Report generation & export (CSV, HTML)
- [OK] Medical document management

### Admin Dashboard
- [OK] System analytics & statistics
- [OK] User management
- [OK] Department & doctor management
- [OK] Appointment oversight

### Email Notifications
- [OK] Appointment confirmations
- [OK] Appointment reminders
- [OK] Password reset emails
- [OK] Report delivery via email

### Performance Features
- [OK] Redis caching for fast data retrieval
- [OK] Celery async tasks for email & exports
- [OK] Database query optimization
- [OK] Efficient pagination

---

## System Architecture

```
+---------+-------+-------+-------+-------+-------+-------+---------+
|                    Frontend (React)                          |
|  +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+ |
|  |  AdminDashboard | DoctorDashboard | PatientDashboard |  |
|  |  LoginForm      | Appointment UI  | Records UI       |  |
|  +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+ |
+--------+-------+-------+-------+-------+-------+-------+---------+
         |  REST API (JSON)
+--------+-------+-------+-------+-------+-------+-------+---------+
|                  Backend (Flask)                             |
|  +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+ |
|  |  app.py          | auth.py       | exports.py        |  |
|  |  patient.py      | admin.py      | reports.py        |  |
|  +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+ |
+--------+-------+-------+-------+-------+-------+-------+---------+
         |
    +----+----+----+----+
    |    |    |    |    |
    v    v    v    v    v
   [DB] [Cache] [Queue] [Mail]
```

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React, JavaScript | User interfaces & interactions |
| **Backend** | Flask, Python | Business logic & API |
| **Database** | SQLite/PostgreSQL | Data persistence |
| **Cache** | Redis | Performance optimization |
| **Task Queue** | Celery | Async operations |
| **Email** | Flask-Mail | Notifications |

---

## Tech Stack

### Backend
| Tool | Version | Purpose |
|------|---------|---------|
| **Flask** | 2.0+ | Web framework |
| **SQLAlchemy** | 1.4+ | ORM |
| **Flask-JWT-Extended** | 4.0+ | Authentication |
| **Celery** | 5.0+ | Task queue |
| **Redis** | Latest | Caching & broker |
| **Flask-Mail** | 0.9+ | Email service |

### Frontend
| Tool | Version | Purpose |
|------|---------|---------|
| **React** | 18+ | UI library |
| **Node.js** | 16+ | Runtime |
| **npm/yarn** | Latest | Package manager |

### Infrastructure
| Tool | Purpose |
|------|---------|
| **SQLite** | Development database |
| **PostgreSQL** | Production database |
| **Docker** | Containerization (optional) |

---

## Installation

### Prerequisites
- Python 3.9+
- Node.js 16+
- Redis (for caching & Celery)
- PostgreSQL (optional, for production)

### Backend Setup

```bash
# 1. Clone the repository
git clone <repository-url>
cd Hospital-Management-System-Mad-2-main

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Initialize database
flask db upgrade

# 5. Start Flask server
flask run --port 5000
```

### Frontend Setup

```bash
# 1. Navigate to frontend directory
cd frontend

# 2. Install dependencies
npm install

# 3. Start React development server
npm start
```

### Redis Setup

```bash
# Using Docker
docker run -d -p 6379:6379 redis:latest

# Or start Redis service (Windows)
redis-server
```

### Celery Setup

```bash
# Terminal 1: Start Celery worker
celery -A celery_app worker --loglevel=info

# Terminal 2: Start Celery beat (for scheduled tasks)
celery -A celery_app beat --loglevel=info
```

---

## Configuration

Create a `.env` file in the project root:

```env
# Flask Configuration
FLASK_ENV=development
FLASK_APP=app.py
SECRET_KEY=your-secret-key-here

# Database
DATABASE_URL=sqlite:///instance/hospital.db
# For PostgreSQL: postgresql://user:password@localhost/hospital_db

# JWT
JWT_SECRET_KEY=your-jwt-secret-key

# Redis
REDIS_URL=redis://localhost:6379/0

# Email Configuration
MAIL_SERVER=localhost
MAIL_PORT=1025
MAIL_DEFAULT_SENDER=noreply@hospital.com
# For production: configure with actual SMTP server

# Cache Settings
CACHE_EXPIRY=300
```

---

## Usage

### 1. User Registration & Login
```python
POST /api/auth/register
{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "secure_password",
    "role": "patient"  # or "doctor", "admin"
}
```

### 2. Book Appointment
```python
POST /api/appointments
{
    "doctor_id": 1,
    "appointment_date": "2026-07-15",
    "appointment_time": "10:00",
    "reason": "Consultation"
}
```

### 3. View Medical Records
```python
GET /api/patient/{patient_id}/records
GET /api/patient/{patient_id}/reports
```

### 4. Generate Reports
```python
POST /api/reports/generate
{
    "patient_id": 1,
    "report_type": "medical_history",
    "format": "pdf"  # or "csv", "html"
}
```

---

## Database Schema

| Table | Purpose | Key Columns |
|-------|---------|-------------|
| **users** | User accounts | id, username, email, password_hash, role |
| **doctors** | Doctor profiles | id, user_id, name, specialization, experience |
| **patients** | Patient profiles | id, user_id, name, date_of_birth, medical_history |
| **departments** | Hospital departments | id, name, description |
| **appointments** | Appointment records | id, patient_id, doctor_id, date, time, status |
| **medical_reports** | Patient reports | id, patient_id, doctor_id, content, created_at |

---

## API Endpoints

### Authentication
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/auth/register` | User registration |
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/logout` | User logout |
| POST | `/api/auth/refresh` | Refresh JWT token |

### Patients
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/patients/{id}` | Get patient profile |
| PUT | `/api/patients/{id}` | Update patient profile |
| GET | `/api/patients/{id}/records` | Get medical records |
| POST | `/api/patients/{id}/reports` | Request medical report |

### Doctors
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/doctors` | List all doctors |
| GET | `/api/doctors/{id}` | Get doctor profile |
| GET | `/api/doctors/{id}/availability` | Get available slots |

### Appointments
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/appointments` | Book appointment |
| GET | `/api/appointments/{id}` | Get appointment details |
| PUT | `/api/appointments/{id}` | Update appointment |
| DELETE | `/api/appointments/{id}` | Cancel appointment |
| GET | `/api/appointments` | List user appointments |

### Admin
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/admin/dashboard` | Dashboard analytics |
| GET | `/api/admin/users` | List all users |
| POST | `/api/admin/departments` | Create department |
| PUT | `/api/admin/users/{id}/role` | Update user role |

---

## Project Structure

```
Hospital-Management-System/
+- app.py                 # Flask application entry point
+- auth.py                # Authentication logic
+- patient.py             # Database models
+- admin.py               # Admin configuration
+- exports.py             # Data export functionality
+- reports.py             # Report generation
+- email_utills.py        # Email utilities
+- celery_app.py          # Celery configuration
+- requirements.txt       # Python dependencies
+- AdminDashboard.js      # Admin UI
+- DoctorDashboard.js     # Doctor UI
+- PatientDashboard.js    # Patient UI
+- LoginForm.js           # Login UI
+- README.md              # This file
+- PRF.md                 # Performance Report Format
+- TRD.md                 # Technical Requirements Document
```

---

## Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork** the repository
2. **Create** a feature branch (git checkout -b feature/amazing-feature)
3. **Commit** your changes (git commit -m 'Add amazing feature')
4. **Push** to the branch (git push origin feature/amazing-feature)
5. **Open** a Pull Request

### Code Standards
- Follow PEP 8 for Python code
- Use meaningful commit messages
- Add tests for new features
- Update documentation

---

## License

This project is licensed under the **MIT License** - see the LICENSE file for details.

---

## Support & Issues

- [EMAIL] support@hospital-system.com
- [BUG] GitHub Issues: https://github.com/yourrepo/issues
- [CHAT] Discussions: https://github.com/yourrepo/discussions

---

## Acknowledgments

- Flask & SQLAlchemy communities
- React ecosystem contributors
- Redis & Celery teams

---

<div align="center">

**Made with care for better healthcare management**

[Back to Top](#hospital-management-system)

</div>
