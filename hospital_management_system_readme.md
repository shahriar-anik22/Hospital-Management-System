# 🏥 Hospital Management System (HMS)

A minimal, clean, and responsive **Hospital Management System (HMS)** web application designed for small-to-medium hospitals, clinics, and diagnostic centers. Built as a single-file, zero-dependency frontend application with full bilingual support (**English & বাংলা**), Role-Based Access Control (RBAC), real-time appointment conflict prevention, and print-ready A4 invoicing.

---

## ✨ Key Features

- **Minimal Clinical SaaS UI & Bilingual Support (`EN | বাংলা`)**: Clean `#F8FAFC` canvas, hairline borders, clinical teal accent (`#0F766E`), and instant English/Bengali language switching with `Inter` & `Noto Sans Bengali` typography.
- **Role-Based Access Control (RBAC)**: Secure login screen simulating `POST /api/auth/login` with hashed password verification and distinct permissions for **Admin**, **Doctor**, and **Staff** roles.
- **Executive Dashboard**: Live KPI summary cards (Total Patients, Active Doctors, Today's Appointments, Paid/Unpaid Revenue in BDT `৳`), weekly appointment trend bar chart, status breakdown, and quick action buttons.
- **Patient Management (CRUD)**: Register, search, filter (by blood group & admission status), edit, delete, and view complete patient visit & billing history in a slide-over profile drawer.
- **Doctor Directory**: Switch between **Grid** and **Table** views, filter by specialization, and manage doctor profiles, chamber schedules, and consultation fees.
- **Appointment Scheduling & Conflict Prevention**: Book and reschedule appointments with **real-time double-booking prevention** (returns a simulated `409 Conflict` warning and suggests open time slots for the same doctor and date).
- **Automated Billing & Printable Invoices**: Auto-calculates Consultation Fee, Room/Bed Charge, Lab Test Fee, and Medicine Fee in BDT (`৳`), tracks `Paid` / `Unpaid` status, and generates a clean **print-ready A4 invoice** via `@media print`.
- **Live API Activity Log**: Inspect simulated REST API requests, HTTP methods, and status codes in real time from the header drawer.
- **Architecture & API Documentation View**: Interactive explorer covering the 3-Tier Architecture, relational database schema, REST endpoints (with live JSON simulator), QA test matrix (`TC-01`–`TC-05`), and one-click **Reset Demo Data**.

---

## 🔐 Demo Accounts

Use the one-click demo buttons on the login screen or enter the credentials below:

| Role | Username | Password | Permissions |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` | Full access (CRUD across all modules, delete records) |
| **Doctor** | `doctor` | `doc123` | View patients/doctors/bills, update appointment status |
| **Staff** | `staff` | `staff123` | Register/edit patients, book appointments, generate bills |

---

## 🏗️ System Architecture (3-Tier)

1. **Presentation Layer (Frontend)**: HTML5, Tailwind CSS (CDN), and Vanilla JavaScript (`index.html`).
2. **Application Layer (Business Logic)**: Input validation, RBAC session guard, appointment conflict engine, and automated billing calculation.
3. **Data Layer (Persistence)**: Relational schema (`users`, `patients`, `doctors`, `appointments`, `bills`) persisted in browser `localStorage`.

---

## 🚀 Getting Started

No build step or package installation is required.

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/hospital-management-system.git
   cd hospital-management-system
   ```

2. **Run the application**
   - Simply open `index.html` in any modern web browser, **or**
   - Serve it locally with VS Code **Live Server** / Python:
     ```bash
     python3 -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

---

## 🗄️ Database Schema Overview

| Table | Primary Fields |
| :--- | :--- |
| `users` | `user_id (PK)`, `username`, `password_hash`, `role (Admin/Doctor/Staff)` |
| `patients` | `patient_id (PK)`, `name`, `age`, `gender`, `phone`, `address`, `blood_group`, `admission_status` |
| `doctors` | `doctor_id (PK)`, `name`, `specialization`, `phone`, `schedule`, `fee` |
| `appointments` | `appointment_id (PK)`, `patient_id (FK)`, `doctor_id (FK)`, `date`, `time`, `status` |
| `bills` | `bill_id (PK)`, `patient_id (FK)`, `consultation_fee`, `room_charge`, `lab_test_fee`, `medicine_fee`, `total_amount`, `status` |

---

## 🔌 Simulated REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Verify user credentials and create a role-based session |
| `GET / POST` | `/api/patients` | List patients and register new patient records |
| `GET / POST` | `/api/doctors` | View doctor schedules and add new profiles |
| `POST` | `/api/appointments` | Book an appointment with conflict validation (`409` on duplicate) |
| `PATCH` | `/api/appointments/:id` | Update appointment status (`Pending`/`Confirmed`/`Completed`/`Cancelled`) |
| `POST` | `/api/bills/generate` | Calculate total fees and generate a printable invoice |

---

## ✅ QA Test Matrix

| Test ID | Scenario | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| `TC-01` | Submit form with empty or invalid fields | Displays validation error and blocks submission | ✅ Implemented |
| `TC-02` | Invalid password or unauthenticated access | Session guard blocks access and redirects to login | ✅ Implemented |
| `TC-03` | Double-booking same doctor, date & time | Shows `409 Conflict` warning and suggests open slots | ✅ Implemented |
| `TC-04` | Update/delete patient or appointment | Tables and dashboard KPIs update dynamically | ✅ Implemented |
| `TC-05` | Generate bill with consult & room charges | Computes accurate BDT total and print-ready A4 invoice | ✅ Implemented |

---

## 🔮 Future Enhancements

- Online payment gateway integration (bKash, Nagad, Cards)
- Automated SMS & Email appointment reminders
- Pharmacy inventory management & downloadable lab report portal
- Native mobile application (Android / iOS)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).