# Ortho System

A local appointment booking and check-in application with a React frontend and a FastAPI backend.

## What this repo contains

- `backend/main.py` — FastAPI backend serving a SQLite appointment database and the frontend build.
- `ortho-app/` — React + Vite frontend app.
- `requirements.txt` — Python dependencies for the backend.
- `package-lock.json` — frontend lock file for installed packages.

## Current status

This app is functional for local use, but it is not yet production-grade.

### Working features

- Create appointments
- Prevent duplicate bookings for the same date/time
- Patient check-in with full visit details (address, age, payment method, amount paid, procedure)
- Automatic check-in timestamp recording
- Admin dashboard at `/admin` to view and delete appointments
- Patient ledger includes optional clinical mouth/teeth photos in eight fixed categories
- Export appointments to `appointments.xlsx` (includes all visit fields)
- Frontend uses relative API URL in production; dev mode uses `http://127.0.0.1:8000`

### Paper record migration

- **Admin → Import Records** — upload Excel/CSV, preview validation, then import
- **Admin → Patients** — view patient profiles and visit ledgers with running balance
- Download the import template from the Import page (`/import/template`)
- One spreadsheet row = one visit line from the paper card
- Export now creates two sheets: `Patients` and `Visits`

### Clinical mouth/teeth photos

Patient records support one optional photo for each of these categories: `Front`, `Front Upper`, `Front Lower`, `Right Side`, `Left Side`, `Upper Occlusal`, `Lower Occlusal`, and `Other`. Mouth photos are stored as generated files under the runtime data directory, while SQLite stores only their metadata. They are separate from the patient profile photo and are loaded only after the mouth-photo section is opened.

### Import template columns

`name`, `phone`, `address`, `age`, `occupation`, `status`, `complaint`, `next_procedure`, `visit_date`, `visit_time`, `visit_no`, `description`, `debit`, `credit_amount`, `credit_date`, `payment_method`, `checked_in_at`

### Known gaps and issues

- No authentication or access control.
- CORS is restricted to localhost origins for development.
- No validation beyond required fields and duplicate time checks.
- There is no packaged installer yet (use `package.ps1` for a portable `.exe`).

## Install and run locally

### Prerequisites

- Windows PC
- Python 3.14+ installed
- Node.js and npm installed

### Backend setup

1. Open a terminal in `d:\Projexts\ortho-system\backend`
2. Create and activate a virtual environment (optional but recommended):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   python -m pip install -r ..\requirements.txt
   ```
4. Run the backend:
   ```powershell
   python main.py
   ```

### Frontend setup

1. Open a terminal in `d:\Projexts\ortho-system\ortho-app`
2. Install Node dependencies:
   ```powershell
   npm install
   ```
3. Start development server:
   ```powershell
   npm run dev
   ```
4. In production, build the frontend and serve it from the backend:
   ```powershell
   npm run build
   ```



Copy `dist/package/Appointment.exe` to the isolated PC and run it directly.


