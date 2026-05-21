# Lohagara General Hospital — Project Documentation & Build Guide

Welcome to the official developer documentation for the **Lohagara General Hospital & Diagnostic Center** Doctor Appointment & AI-powered Queue Management System. This document provides a complete overview of the project's architecture, database design, technology stack, build process, and workflow diagrams.

---

## 1. Project Overview

The Lohagara Hospital Management System is a modern, responsive, and robust full-stack web application designed to streamline the scheduling, queue tracking, and triage operations of a diagnostic clinic in Bangladesh. It addresses common pain points in healthcare delivery, such as long patient wait times, lack of dynamic scheduling, and inefficient triage, by using smart scheduling and an integrated **AI Triage Assistant**.

### Key Features
- 👥 **Role-Based Access Control (RBAC):** Separate portals and dashboards tailored for **Patients**, **Doctors**, and **Administrators**.
- 📅 **Smart Appointment Booking:** Dynamic time slot generation preventing overlapping bookings, accounting for recurring doctor schedules and leave dates.
- 🚦 **Real-time Queue Board & Live Position Tracking:** A public queue dashboard (visible in waiting rooms) and private patient dashboards showing real-time queue status, people ahead of them, and estimated wait times.
- 🤖 **AI-Powered Triage & Suggestions:** Integrates with **Anthropic's Claude 3 Haiku (via OpenRouter)** to analyze patient symptoms, suggest pre-consultation diagnostics/diet, and automatically identify the correct specialty department or doctor—with doctor override/review capabilities.
- 📧 **Automated Appointment Reminders:** A background cron job sending structured email notifications and logging simulated SMS alerts to patients for upcoming appointments.
- 📊 **Hospital Analytics Dashboard:** Rich visual summaries (charts) of patient satisfaction, appointment volumes, revenue, and queue efficiency.

---

## 2. System Architecture

The project employs a decouple **Client-Server (Three-Tier) Architecture** built on the JavaScript runtime:

```mermaid
graph TD
    %% Define Styles
    classDef client fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0369a1;
    classDef server fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#14532d;
    classDef database fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f;
    classDef external fill:#faf5ff,stroke:#9333ea,stroke-width:2px,color:#581c87;

    %% Nodes
    subgraph Frontend [React Single Page Application]
        A[Landing Page & RBAC Portals]:::client
        B[Patient Portal / Queue Board]:::client
        C[Doctor / Admin Dashboards]:::client
    end

    subgraph Backend [Express API Server]
        D[Express Router & Middleware]:::server
        E[AI Triage & Symptom Router]:::server
        F[Queue & Scheduling Engines]:::server
        G[Daily Cron Reminder Job]:::server
    end

    subgraph Storage [Persistent Storage]
        H[SQLite DB: hospital.db]:::database
        I[WAL Journaling Mode]:::database
    end

    subgraph ExternalServices [Third-Party APIs & Gateways]
        J[OpenRouter API: Claude-3]:::external
        K[SMTP Mail Transport]:::external
    end

    %% Connections
    A & B & C <-->|HTTP REST / JSON / JWT| D
    D <--> E & F
    E <-->|Queries available doctors| H
    E <-->|Sends Prompt & Description| J
    F <-->|Reads/Writes State| H
    G -->|Pulls Tomorrow's Appointments| H
    G -->|Dispatches Emails| K
    H <-->|sqlite3 native access| I

    %% Apply Classes
```

---

## 3. Database Architecture (SQLite Schema)

The database engine used is **SQLite** (via `better-sqlite3` in WAL mode). SQLite was chosen for its zero-configuration, extreme speed, single-file deployment, and strong performance under moderate-to-high concurrent read operations.

### Entity-Relationship Diagram (ERD)

The diagram below maps out the schema structure, demonstrating the exact fields, foreign key constraints, and relational cardinality:

```mermaid
erDiagram
    users ||--o| doctors : "specializes (1:0..1)"
    users ||--o{ appointments : "books (1:0..N)"
    users ||--o{ satisfaction_surveys : "submits (1:0..N)"
    users ||--o{ ai_suggestions : "requests (1:0..N)"
    
    doctors ||--o{ doctor_schedules : "defines (1:0..N)"
    doctors ||--o{ doctor_leaves : "registers (1:0..N)"
    doctors ||--o{ appointments : "receives (1:0..N)"
    doctors ||--o{ queue : "supervises (1:0..N)"
    
    appointments ||--o| queue : "tracks (1:1)"
    appointments ||--o| satisfaction_surveys : "reviews (1:1)"

    users {
        TEXT id PK
        TEXT name
        TEXT email UK
        TEXT password
        TEXT role "patient | doctor | admin"
        TEXT phone
        DATETIME created_at
    }

    doctors {
        TEXT id PK, FK
        TEXT specialty
        TEXT qualification
        TEXT bio
        TEXT profile_image
        INTEGER is_available "0 | 1"
        REAL consultation_fee
    }

    doctor_schedules {
        TEXT id PK
        TEXT doctor_id FK
        INTEGER day_of_week "0=Sun to 6=Sat"
        TEXT start_time "HH:MM"
        TEXT end_time "HH:MM"
        INTEGER slot_duration_minutes
        INTEGER is_active "0 | 1"
    }

    doctor_leaves {
        TEXT id PK
        TEXT doctor_id FK
        TEXT leave_date "YYYY-MM-DD"
        TEXT reason
    }

    appointments {
        TEXT id PK
        TEXT patient_id FK
        TEXT doctor_id FK
        TEXT appointment_date "YYYY-MM-DD"
        TEXT appointment_time "HH:MM"
        TEXT status "scheduled | checked_in | in_progress | completed | cancelled | no_show"
        INTEGER queue_number
        TEXT notes
        INTEGER reminder_sent "0 | 1"
        DATETIME created_at
    }

    queue {
        TEXT id PK
        TEXT appointment_id FK
        TEXT doctor_id FK
        TEXT queue_date "YYYY-MM-DD"
        INTEGER queue_number
        TEXT status "waiting | called | in_progress | done | skipped"
        DATETIME called_at
        DATETIME done_at
    }

    ai_suggestions {
        TEXT id PK
        TEXT patient_id FK
        TEXT original_doctor_id
        TEXT symptom_description
        TEXT suggestion
        TEXT status "pending | approved | modified | rejected"
        TEXT reviewed_by
        DATETIME reviewed_at
        TEXT modified_suggestion
        DATETIME created_at
    }

    satisfaction_surveys {
        TEXT id PK
        TEXT appointment_id FK
        TEXT patient_id FK
        INTEGER rating "1 to 5"
        TEXT feedback
        DATETIME submitted_at
    }

    settings {
        TEXT key PK
        TEXT value
    }
```

### Key Database Engineering Practices:
1. **Inheritance Relationship:** The `doctors` table maintains a `FOREIGN KEY (id) REFERENCES users(id)`, simulating a clean class-table inheritance structure.
2. **Performance (WAL Mode):** The database enables Write-Ahead Logging (WAL) via `db.pragma('journal_mode = WAL')` to enable concurrent reads without blocking writes, significantly accelerating performance.
3. **Data Integrity:** `db.pragma('foreign_keys = ON')` ensures database-enforced referential integrity across constraints.
4. **Automated Seeding:** On startup, the server automatically reads `schema.sql` (if database schemas are not yet present), and evaluates if records exist. If empty, the server automatically executes `seed.js` to pre-populate 1 administrator, 3 doctors, 5 patients, 10 appointments, and mock satisfaction surveys.

---

## 4. Key Workflows

### 4.1. AI Symptom Triage Flow
When a patient logs their symptoms, this workflow decides the suggestion generation and routing logic:

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient Portal
    participant API as Backend Server
    participant DB as SQLite Database
    participant LLM as Claude-3 (OpenRouter)

    Patient->>API: POST /api/ai/suggest (symptom_description, preferred_doctor)
    API->>DB: Query list of active available doctors
    DB-->>API: Returns Specialties & Availability Context
    
    alt OpenRouter API Key Present
        API->>LLM: Send system instructions + doctor context + symptoms
        LLM-->>API: Returns detailed triage markdown + [DOCTOR_ID: ...] tags
    else API Key Missing (Fallback)
        API->>API: Process offline regex symptom matching (Fallback Mock Engine)
    end

    API->>DB: INSERT INTO ai_suggestions (ID, symptoms, suggestion, status='pending')
    DB-->>API: Confirm Save
    API-->>Patient: Returns Generated Guidance & Disclaimer
    
    note over API, DB: Doctor reviews pending suggestion from their Dashboard later
```

---

### 4.2. Queue Lifecycle Management
The patient queue moves dynamically through several states during a clinic day. Below is the transition flow:

```mermaid
stateDiagram-v2
    [*] --> Scheduled : Patient Books Appointment
    Scheduled --> CheckedIn : Patient Arrives at Reception
    CheckedIn --> Waiting : Added to Doctor's Daily Queue
    
    state Waiting {
        [*] --> QueueUp
    }
    
    Waiting --> InProgress : Doctor Calls Patient (Call API)
    note right of InProgress: Called_at timestamp registered. Queue estimation updates.
    
    InProgress --> Completed : Consultation Done (Done API)
    InProgress --> NoShow : Patient Missed Call (Skip API)
    
    Completed --> [*] : Patient leaves review / survey
    NoShow --> [*] : Reschedule required
```

---

## 5. Technology Stack & Developer Tools

The application leverages a modern, reliable, and lightweight setup:

### 📦 Backend Stack (Server)
- **Runtime Environment:** [Node.js](https://nodejs.org/) (ES6 JavaScript runtime)
- **API Framework:** [Express.js](https://expressjs.com/) (Fast, unopinionated routing middleware)
- **Database Engine:** [SQLite](https://sqlite.org/) (Standalone local database)
- **Database Connector:** [`better-sqlite3`](https://github.com/WiseLibs/better-sqlite3) (The fastest and most robust SQLite library for Node.js)
- **Authentication:** [JSON Web Tokens (JWT)](https://jwt.io/) & [bcryptjs](https://github.com/dcodeIO/bcrypt.js) (Encrypted cookie-less verification and secure password hashing)
- **Cron Jobs:** [`node-cron`](https://github.com/node-cron/node-cron) (In-memory cron scheduling for daily emails)
- **Email Dispatch:** [`nodemailer`](https://nodemailer.com/) (Node.js mail sender over secure SMTP)

### 🎨 Frontend Stack (Client)
- **Framework:** [React 18](https://react.dev/) (Component-based rendering)
- **Build Tool:** [Vite](https://vitejs.dev/) (Ultra-fast frontend build engine)
- **Routing:** [React Router DOM v6](https://reactrouter.com/) (Declarative client-side routing with nested pages)
- **Styling:** [Tailwind CSS v3](https://tailwindcss.com/) (Utility-first CSS styling) with dynamic classes
- **HTTP Client:** [Axios](https://axios-http.com/) (Promise-based client intercepting tokens)
- **Visual Analytics:** [Recharts](https://recharts.org/) (Interactive chart components for admin dashboards)
- **Utility Libraries:** `date-fns` (Clean date manipulation/formatting), `lucide-react` (Crisp modern SVG icons), and `react-hot-toast` (Sleek popup alerts).

---

## 6. How to Build & Run Locally

Follow these step-by-step instructions to configure, install, and execute the complete suite on a local development environment.

### 📋 Prerequisites
Ensure the following tools are installed on your OS:
- **Node.js** (v18.x or above)
- **npm** (v9.x or above) or **yarn**

---

### Step 1: Clone or Open the Workspace
Open a terminal in the root of the project:
```bash
# Path to root directory:
cd Lohagara_Hospital_management
```

---

### Step 2: Set Up Backend Environment Configuration
Navigate to the `server` directory and configure the `.env` settings.
```bash
cd server
```

Create or verify the `.env` file containing the configuration values:
```ini
PORT=5000
JWT_SECRET=lohagara_hospital_secret_2024

# Nodemailer SMTP Configuration
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password

# AI Integrations (Claude-3 AI suggestion portal)
OPENROUTER_API_KEY=your_openrouter_api_key
```

> [!TIP]
> If you do not provide an `OPENROUTER_API_KEY`, the application will seamlessly fall back to an internal **Mock AI Triage Engine** which matches symptoms using highly refined natural language regex, allowing you to fully test the application without cost.

---

### Step 3: Install Server Dependencies & Start the Backend
Execute the installation of npm packages and start the backend:
```bash
# Install dependencies
npm install

# Start the server in Development mode (with nodemon reload)
npm run dev
```

You should see logs indicating the database initialization and seed:
```text
✅ Database initialized at: .../server/db/hospital.db
🌱 Seeding database...
✅ Seed data inserted successfully
   👤 1 admin, 3 doctors, 5 patients
   📅 10 sample appointments
   ⭐ 2 sample satisfaction surveys
⏰ Reminder cron job scheduled (daily at 8:00 AM)

🏥 ═══════════════════════════════════════════════
   Lohagara General Hospital — API Server
   Running on http://localhost:5000
   API Base: http://localhost:5000/api
🏥 ═══════════════════════════════════════════════
```

---

### Step 4: Install Client Dependencies & Start the Frontend
Open a new terminal window in the root directory, navigate to the `client` directory, and run the dev server:
```bash
cd client

# Install packages
npm install

# Start Vite client dev environment
npm run dev
```

The terminal will report that Vite is running:
```text
  VITE v5.0.8  ready in 435 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

---

### Step 5: Log in to Pre-seeded Profiles
You can immediately interact with the system using these pre-seeded user logins (using passwords from the seeding script):

| Portal Role | Email Address | Password | Features / Viewports |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@lohagara.com` | `admin123` | Analytics, manages doctors/schedules, modifies app settings. |
| **Doctor** | `dr.rahman@lohagara.com` | `doctor123` | Reviews symptoms, manages appointments, calls/skips/completes queue. |
| **Patient** | `patient1@test.com` | `patient123` | Symptoms input, checks queue wait estimate, books time slots. |

---

### Step 6: Build for Production
To bundle the frontend into clean, lightweight static files and compile the backend for server deployments:

#### Frontend Production Build:
```bash
cd client
npm run build
```
This generates a highly optimized `/dist` folder in the client directory, containing static HTML, compressed CSS, and minified JS bundles, ready to be served by nginx or high-efficiency hostings.

#### Backend Production Start:
```bash
cd server
npm start
```
Runs the server cleanly under `node index.js` without the performance overhead of `nodemon` file watches.

---

## 7. Development Tips & Troubleshooting

- **Resetting the Database:** If you wish to wipe the database and re-seed, simply delete the SQLite physical files: `hospital.db`, `hospital.db-shm`, and `hospital.db-wal` located in `server/db/`. Restarting the backend server will automatically recreate the clean tables and run the seed script.
- **Better-Sqlite3 Pre-compilation:** During `npm install` on the server, if you receive a warning about binary compilation, ensure you have the C++ build tools installed on your machine (`windows-build-tools` on Windows or `build-essential` on Linux).
- **CORS Issues:** If running on custom client ports, you can append the URL origin to the CORS middleware array on line 12 inside [index.js](file:///c:/Users/Admin/Downloads/Lohagara_Hospital_management/server/index.js).

---

> [!NOTE]
> This documentation is designed to assist you during coding, deployment, and auditing tasks. If you require further customization, please let the development assistant know!
