# Campus Venue Reservation System

**Institutional Venue Booking, Collision Detection & Admin Ledger Platform**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00)
![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?logo=vercel&logoColor=white)

An institutional venue reservation and scheduling platform built with a **FastAPI** backend and a responsive **Glassmorphism UI**. Designed to streamline bookings across campus venues (such as Seminar Halls, Placement Halls, and Auditoriums) with automated schedule collision detection, instant SMTP email notifications, JWT-secured administrative controls, and one-click `.xlsx` ledger exports.

---

## Table of Contents

- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [API Overview](#api-overview)
- [Quick Start (Local Setup)](#quick-start-local-setup)
- [Deployment to Vercel](#deployment-to-vercel)
- [Security & Production Notes](#security--production-notes)

---

## Key Features

- **Automated Collision Detection:** Audits every requested venue and time window against existing reservations to prevent overlapping slots and double-bookings.
- **Transactional SMTP Notifications:** Sends formatted HTML booking confirmations with unique reference IDs upon reservation and automated alerts when a slot is cancelled.
- **JWT-Secured Admin Console:** Token-authenticated dashboard for monitoring live reservations, filtering schedules, and cancelling bookings.
- **Dynamic Excel Ledger Export:** Compiles and downloads up-to-date `.xlsx` reservation reports directly from the database using OpenPyXL.
- **Responsive Glassmorphism UI:** Lightweight vanilla HTML/CSS/JS frontend featuring customizable institutional branding and a 12-hour AM/PM date-time range picker powered by Flatpickr.
- **Serverless-Ready Architecture:** Pre-configured for Vercel deployment with Python serverless entry points and API route rewrites.

---

## System Architecture

1. **Public Booking Portal (`frontend/index.html`):** Collects organizer details, venue selection, and time range via Flatpickr, submitting validated requests to the FastAPI backend.
2. **Validation & Conflict Engine (`backend/app/routers/bookings.py`):** Validates payloads with Pydantic v2, queries active bookings for the selected venue, and rejects overlapping intervals before committing to the database.
3. **Notification Service (`backend/app/email_service.py`):** Dispatches confirmation and cancellation emails over TLS/SSL SMTP using environment-configured credentials.
4. **Admin & Reporting Layer (`backend/app/routers/admin.py`):** Enforces OAuth2 Bearer JWT authentication for ledger inspection, booking cancellation, and `.xlsx` report generation.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend Framework** | [FastAPI](https://fastapi.tiangolo.com/) (Python 3.10+) |
| **Database & ORM** | [SQLAlchemy](https://www.sqlalchemy.org/) (SQLite for local dev, PostgreSQL for production) |
| **Validation & Config** | [Pydantic v2](https://docs.pydantic.dev/) & Pydantic-Settings |
| **Authentication** | OAuth2 with JWT Bearer Tokens (`python-jose`, `passlib`) |
| **Report Generation** | [OpenPyXL](https://openpyxl.readthedocs.io/) (`.xlsx` export) |
| **Frontend** | HTML5, CSS3 (Glassmorphism), Vanilla JavaScript |
| **Date/Time Picker** | [Flatpickr](https://flatpickr.js.org/) (12-Hour AM/PM Range Picker) |
| **Deployment** | [Vercel](https://vercel.com/) Serverless Python Runtime |

---

## Project Structure

```text
├── api/
│   └── index.py               # Vercel serverless entry point
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   │   ├── admin.py       # JWT-protected management & Excel export routes
│   │   │   └── bookings.py    # Public reservation & collision detection routes
│   │   ├── auth.py            # JWT token signing & password hashing
│   │   ├── config.py          # Environment-driven Pydantic settings
│   │   ├── database.py        # SQLAlchemy engine & session management
│   │   ├── email_service.py   # SMTP email dispatch module
│   │   ├── main.py            # FastAPI app instance & middleware
│   │   ├── models.py          # Relational database models
│   │   └── schemas.py         # Request/response Pydantic schemas
│   └── .env.example           # Template for required environment variables
├── frontend/
│   ├── index.html             # Public booking portal
│   ├── admin.html             # Admin dashboard & ledger
│   └── assets/                # Institutional branding & background assets
├── requirements.txt           # Production Python dependencies
└── vercel.json                # Serverless routing & rewrite configuration
```

---

## API Overview

| Scope | Endpoint Group | Description |
| :--- | :--- | :--- |
| **Public** | `GET /bookings` | Retrieve booked slots for availability checking |
| **Public** | `POST /bookings` | Validate slot availability, create reservation, and trigger confirmation email |
| **Admin (JWT)** | `POST /admin/login` | Authenticate administrator and issue a signed JWT access token |
| **Admin (JWT)** | `GET /admin/bookings` | Fetch full reservation ledger |
| **Admin (JWT)** | `DELETE /admin/bookings/{id}` | Cancel an existing reservation and notify the requester |
| **Admin (JWT)** | `GET /admin/export` | Generate and stream the `.xlsx` reservation ledger |

*(Exact route paths and request/response schemas are available interactively at `/docs` when running the backend.)*

---

## Quick Start (Local Setup)

### Prerequisites
- **Python 3.10+**
- An SMTP-enabled email account (using an App Password rather than your primary account password)

### 1. Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<YOUR_USERNAME>/<REPO_NAME>.git
cd <REPO_NAME>
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy the template file and fill in your local configuration inside `backend/.env`:

```env
# Security & JWT
SECRET_KEY=replace_with_a_strong_random_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=480

# Database (SQLite for local development; PostgreSQL URI for production)
DATABASE_URL=sqlite:///./hall_booking.db

# SMTP Email Configuration
SMTP_HOST=smtp.your-provider.com
SMTP_PORT=465
SMTP_USER=your_sender_email@example.com
SMTP_PASSWORD=your_smtp_app_password
SENDER_NAME="Campus Venue Reservation"
```

### 4. Run the Application
```bash
cd backend
uvicorn app.main:app --reload --port 8080
```

- **Interactive API Docs (Swagger):** `http://127.0.0.1:8080/docs`
- **Public Booking Portal:** Serve `frontend/index.html` using VS Code Live Server or a local HTTP server (e.g., `python -m http.server 3000` inside `frontend/`)
- **Admin Dashboard:** Open `frontend/admin.html` via the same local server

---

## Deployment to Vercel

1. **Verify `.gitignore`:** Ensure `.env`, `venv/`, `__pycache__/`, and local `*.db` files are excluded before pushing to GitHub.
2. **Import Project:** Connect the GitHub repository in the Vercel dashboard.
3. **Provision a Persistent Database:** Serverless functions have ephemeral filesystems, so configure a managed PostgreSQL database (e.g., Neon, Supabase, or Vercel Postgres) for production.
4. **Set Environment Variables:** Under **Project Settings → Environment Variables**, add:
   - `SECRET_KEY`
   - `ALGORITHM`
   - `ACCESS_TOKEN_EXPIRE_MINUTES`
   - `DATABASE_URL` *(managed PostgreSQL connection string)*
   - `SMTP_HOST`
   - `SMTP_PORT`
   - `SMTP_USER`
   - `SMTP_PASSWORD`
   - `SENDER_NAME`
5. **Deploy:** Trigger deployment. Vercel routes API traffic through `api/index.py` and serves static frontend files according to `vercel.json`.

---

## Security & Production Notes

- **Secret Hygiene:** Never commit `.env` files, database credentials, or SMTP passwords to Git. Rotate `SECRET_KEY` and SMTP App Passwords immediately if exposed or if the backing email password changes.
- **App Passwords:** When using Gmail or similar providers, generate a dedicated 16-character App Password with 2-Step Verification enabled rather than using the primary account password.
- **CORS & HTTPS:** Restrict allowed CORS origins in `backend/app/main.py` to your production frontend domain before going live.
