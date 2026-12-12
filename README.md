<div align="center">

# ✈️ AirDoctor

### Aircraft Health, Maintenance & Fleet Readiness Intelligence Platform

[![Deploy AirDoctor to GitHub Pages](https://github.com/swiftcoder0/AIr-Doctor/actions/workflows/deploy.yml/badge.svg)](https://github.com/swiftcoder0/AIr-Doctor/actions/workflows/deploy.yml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0A66C2?style=flat&logo=github)](https://swiftcoder0.github.io/AIr-Doctor/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.3-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Three.js](https://img.shields.io/badge/Three.js-0.186-000000?style=flat&logo=three.js&logoColor=white)](https://threejs.org/)
[![Backend Tests](https://img.shields.io/badge/pytest-48%20passing-16A34A?style=flat&logo=pytest&logoColor=white)](#testing--verification)

**[🚀 Launch Live Demo](https://swiftcoder0.github.io/AIr-Doctor/)** · **[📚 API Docs (Local)](http://127.0.0.1:8000/api/docs)** · **[🐛 Report an Issue](https://github.com/swiftcoder0/AIr-Doctor/issues)**

---

> **⚠️ Classification & Prototype Notice**  
> `SYNTHETIC / UNCLASSIFIED DATA` — AirDoctor is a **non-operational decision-support prototype**. All aircraft tail numbers, sensor readings, telemetry trends, supply quantities, personnel references, and readiness metrics are fictional demonstration data. It is **not** connected to live defence systems (such as IMMOLS or e-MMS) and does not replace certified airworthiness or maintenance release procedures.

</div>

---

## Table of Contents

- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Department Workspaces](#-department-workspaces)
  - [1. Air Fleet Command (Command Center)](#1-air-fleet-command--command-center)
  - [2. Aircraft Health & Diagnostics](#2-aircraft-health--diagnostics)
  - [3. Technical Records & Quality](#3-technical-records--quality)
  - [4. Logistics & Spares](#4-logistics--spares)
  - [5. Maintenance Control Centre](#5-maintenance-control-centre)
- [Core Engineering Pillars](#-core-engineering-pillars)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [API Overview](#-api-overview)
- [Quickstart Guide](#-quickstart-guide)
- [Testing & Verification](#-testing--verification)
- [Deployment](#-deployment)
- [Security & Prototype Limitations](#-security--prototype-limitations)

---

## 🧭 Overview

**AirDoctor** is a full-stack aviation maintenance and fleet-readiness intelligence platform built with **React 19 + TypeScript + Vite + Tailwind CSS v4** on the frontend and **FastAPI + SQLAlchemy + SQLite** on the backend.

Instead of a single monolithic dashboard, AirDoctor separates operations into **five role-based department workspaces** protected by a **2-step authentication gate (RFC 6238 TOTP)**, isolated sidebar navigation, and strict route permissions — all sharing a unified backend data model and a **SHA-256 hash-chained Decision Ledger**.

| Capability | Highlights |
| :--- | :--- |
| **3D Interactive Digital Twin** | Real local `rafale.glb` & `tejas.obj` assets powered by Three.js with auto-fit camera, exploded views, clickable component hotspots, and synced diagnostics |
| **Multi-Department RBAC** | 5 isolated departments with dedicated landing pages, custom sidebar menus, and frontend + backend role guards |
| **Bilingual Systems Context** | English & Hindi informational notice referencing official public MoD sources for IMMOLS & e-MMS |
| **Interactive Geospatial Maps** | Leaflet maps using **ESRI World Light Gray Canvas** tiles (zero API key required) with graceful fallback |
| **7-Stage Repair Workflow** | Connected horizontal maintenance timeline tracking work orders from creation to Return to Service |
| **Immutable Audit Trail** | Append-only SHA-256 hash-chained Decision Ledger with tamper verification and CSV export |
| **Graceful Offline Fallback** | Seamless fallback to deterministic mock services when the FastAPI backend is unreachable (e.g., static GitHub Pages demo) |

---

## 🏗 System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend SPA (React 19 + TypeScript + Vite)"]
        Auth["2-Step Login Gate<br/>(Department Selection + TOTP)"]
        Router["Department RBAC Route Guard"]
        subgraph Depts["5 Isolated Department Workspaces"]
            CC["Air Fleet Command<br/>(Leaflet India Map)"]
            AH["Aircraft Health & Diagnostics<br/>(Three.js 3D Twin + Charts)"]
            TR["Technical Records & Quality<br/>(PDF/CSV Import + Verify Queue)"]
            LS["Logistics & Spares<br/>(Stock Map + Bilingual Notice)"]
            MC["Maintenance Control Centre<br/>(7-Stage Timeline + Hangar Lightbox)"]
        end
        APIClient["apiClient.ts"]
        Mock["mockAirDoctorService.ts<br/>(Offline / Demo Fallback)"]
    end

    subgraph Backend["FastAPI Backend (Python 3.12+ / 60 Endpoints)"]
        Routes["backend/api/routes.py"]
        Services["Domain Services<br/>(Fleet, Commander, Tech Records,<br/>Logistics, Maintenance, Security,<br/>Optimizer, Ledger, Chat, Model Loader)"]
        DB[("SQLite Database<br/>(airdoctor.db / SQLAlchemy ORM)")]
        Ledger[("SHA-256 Hash-Chained<br/>Decision Ledger")]
        ML["Replaceable ML Model Slot<br/>(Mock / C-MAPSS Adapter)"]
    end

    Auth --> Router --> Depts
    Depts --> APIClient
    APIClient -->|Online| Routes
    APIClient -.->|Offline Fallback| Mock
    Routes --> Services
    Services --> DB
    Services --> Ledger
    Services --> ML
```

---

## 🏢 Department Workspaces

Each department selected at login routes directly to its own authorized workspace with a tailored sidebar (sharing AirDoctor's signature dark navy tarmac sidebar and clean light top bar). Unauthorized direct navigation displays an **Access Restricted** screen.

### 1. Air Fleet Command — *Command Center*
- **Landing View:** `command-center`
- **Navigation:** Command Center · Base Operations · Fleet Overview · Command Approvals · Strategic Insights · Reports
- **Features:**
  - Interactive **India airbase map** with readiness markers and adjacent selected-base detail panel.
  - Top fleet KPI cards (Total Aircraft, Serviceable, Under Maintenance, Grounded, Readiness %).
  - Command approval workflow with RBAC enforcement and ledger logging.
  - CSV fleet summary export and airbase cards with bundled fallback imagery.

### 2. Aircraft Health & Diagnostics
- **Landing View:** `aircraft-health`
- **Navigation:** Aircraft Health / Digital Twin · Component Analytics · AI Predictions · Usage Simulator · Diagnostic Cases · Reports
- **Features:**
  - **Area 1 — Enlarged 3D Digital Twin:** Interactive Three.js viewer loading local `public/models/rafale.glb` and `public/models/tejas.obj` with auto-fit framing, perspective controls, and clickable subsystem hotspots.
  - **Area 2 — Component Health & Diagnostics:** Synchronized health score, failure-risk indicator, RUL (where supported), inspection status, and sensor readings with units & thresholds.
  - **Area 3 — Component Trends & Sensor Charts:** Historical health trends, sensor time-series, and risk comparisons with period selectors (`1D`, `1W`, `1M`, `6M`, `1Y`).
  - **Area 4 — AI Predictions & RUL:** Clearly distinguishes observed measurements, historical data, model predictions, and simulated scenarios.
  - **Area 5 — Usage Scenario Simulator & Recent Alerts:** Baseline, conservative, standard, high, and custom usage comparisons plus linked alert feed.

### 3. Technical Records & Quality
- **Landing View:** `tech-records`
- **Navigation:** Records Overview · Import Records · Data Sources · Aircraft Records · Maintenance History · Inspection Records · Component Changes · Previous Records · Verify-First Queue · Audit Trail · Reports
- **Features:**
  - **Aircraft-First Import Workflow:** Users select a registered aircraft and record type before uploading.
  - **Three Import Pathways:**
    - **PDF Upload:** Digital text extraction with side-by-side review UI, confidence/uncertainty flags, and optional CSV export while keeping the original PDF linked.
    - **CSV / Excel Upload:** Header parsing, interactive field mapping, unknown-column reporting, duplicate detection, and validation reports.
    - **Connected Digital Systems:** Architecture for authorised integrations, clearly labelled **Not configured** or **Demo** when unavailable.
  - **Verify-First Queue:** Isolates incomplete, duplicate, ambiguous, or conflicting records from verified timelines.
  - **Clear ML Separation:** Verified records are stored in the shared database; uploading files never automatically retrains a model.

### 4. Logistics & Spares
- **Landing View:** `logistics-spares`
- **Navigation:** Logistics Overview · Spare Parts Inventory · Material Requests · Transfers · Procurement · Stock Movement History · Suppliers / Sources · Reports
- **Features:**
  - **Bilingual Informational Notice (English & Hindi):** Dismissible session modal explaining existing public IAF systems (**IMMOLS** & **e-MMS**) with official public Ministry of Defence and CGDA reference links; reopenable anytime.
  - **KPI Summary & Spare Parts Table:** Search and filter by part number, aircraft model, location, category, and stock status (`Usable` vs `Reserved`).
  - **Interactive Stock Availability Map:** Powered by Leaflet with **ESRI World Light Gray Canvas** tiles (no API key required), zoom/reset controls, location markers by stock state, and graceful fallback.
  - **End-to-End Material Flows:** Part reservations, material requests, inter-base transfers, procurement tracking, and stock movement history.

### 5. Maintenance Control Centre
- **Landing View:** `maintenance-agency`
- **Navigation:** Maintenance Overview · Assigned Work Orders · Repair Workflow · Technicians & Bays · Parts & Materials · Inspection & Sign-off · Documents & Reports · Activity History
- **Features:**
  - **KPI Cards:** Assigned Work Orders, In Progress, Awaiting Parts, Ready for Inspection, Overdue.
  - **Assigned Work Orders Table:** Filter tabs (`All`, `In Progress`, `Awaiting Parts`, `Inspection`, `Completed`) with instant detail synchronization.
  - **7-Stage Horizontal Repair Workflow Timeline:**
    1. Work Order Created → 2. Aircraft Received → 3. Inspection & Diagnosis → 4. Awaiting Parts → 5. Repair & Testing → 6. Inspection & Sign-off → 7. Return to Service
  - **Work Order Detail Panel & Hangar Lightbox:** Bundled aircraft imagery (`tejas_hangar.jpg`, `iaf_fighter_tarmac.jpg`) with dual-layer CSS background fallback, click-to-expand high-resolution **Hangar Floor Inspection Lightbox Modal**, and direct **3D Twin** shortcut.
  - **Technicians & Bays Roster:** Trade qualifications, shifts, bay occupancy, and aircraft compatibility tags.
  - **Modal Workflows:** Update Progress, Confirm Part Receipt (clears active blockers), and Inspection & Sign-off (hashed into the SHA-256 Decision Ledger).
  - **Sidebar Active Maintenance Card:** Live preview widget for `Tejas Mk1A / T-04` with progress bar and quick navigation.

---

## ⚙️ Core Engineering Pillars

- **Authentication & Department Isolation:** 2-step login gate supporting department selection and RFC 6238 TOTP verification. Session state restores the user's permitted landing page on refresh and clears cleanly on logout.
- **Data Trust & "Verify First" Engine:** Records are graded **A–D** based on timeliness, completeness, scale plausibility, and integrity. Anomalies are quarantined for human review rather than silently ingested.
- **Immutable Decision Ledger:** Every approval, stage transition, part receipt, sign-off, and session event is recorded in an append-only **SHA-256 hash-chained** ledger with `/verify` integrity checks and CSV export.
- **Replaceable ML Prediction Slot (`backend/services/model_loader.py`):** Designed to keep deterministic/demo heuristics strictly decoupled from future validated ML artifacts (e.g., engine-domain RUL models). Engine RUL outputs are never blindly applied to unrelated subsystems like hydraulics or avionics.
- **Zero-Key Mapping & Asset Reliability:** Static images used in production are bundled directly through Vite (`src/assets/`) and also exposed by FastAPI static routes for reliable serving on both local dev servers and GitHub Pages.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 6, Vite 8.3, Tailwind CSS 4.3, Lucide Icons |
| **3D Visualization** | Three.js 0.186 (`GLTFLoader` / `OBJLoader`), local `rafale.glb` & `tejas.obj` assets |
| **Maps & Geospatial** | Leaflet 1.9.4 + ESRI World Light Gray Canvas tiles (no API key required) |
| **Backend** | Python 3.12+ / 3.13, FastAPI 0.115+, Uvicorn, Pydantic v2, SQLAlchemy 2.0 |
| **Database** | SQLite (`airdoctor.db`, auto-created and deterministically seeded on startup) |
| **Testing** | Pytest 9+, HTTPX TestClient (`48` automated backend tests) |
| **Deployment** | GitHub Actions → GitHub Pages (Frontend), Render (`render.yaml` / Backend) |

---

## 📁 Project Structure

```text
airdoctor/
├── .github/workflows/deploy.yml      # GitHub Pages CI/CD pipeline
├── backend/
│   ├── api/routes.py                 # 60 FastAPI REST endpoints
│   ├── services/
│   │   ├── chat_service.py           # Context-aware AI assistant logic
│   │   ├── commander_service.py      # Fleet metrics, airbases & approvals
│   │   ├── csv_service.py            # CSV parsing, validation & import
│   │   ├── fleet_service.py          # Aircraft registry & health telemetry
│   │   ├── ledger_service.py         # SHA-256 hash-chained decision ledger
│   │   ├── logistics_service.py      # Inventory, requests, transfers & movements
│   │   ├── maintenance_service.py    # 7-stage work orders, techs, bays & sign-offs
│   │   ├── model_loader.py           # Replaceable ML model adapter slot
│   │   ├── optimizer_service.py      # Resource bottleneck & what-if simulation
│   │   ├── security_service.py       # Department directory, TOTP & RBAC
│   │   ├── seed_data.py              # Deterministic database seeding
│   │   └── tech_records_service.py   # PDF/CSV records import & verification queue
│   ├── tests/                        # 9 pytest modules (48 tests)
│   ├── config.py                     # CORS, classification & environment config
│   ├── database.py                   # SQLAlchemy engine & session setup
│   ├── main.py                       # FastAPI app entry, lifespan & static mounts
│   ├── models.py                     # SQLAlchemy ORM models
│   └── schemas.py                    # Pydantic request/response schemas
├── public/
│   ├── models/
│   │   ├── rafale.glb                # Local 3D Rafale asset
│   │   └── tejas.obj                 # Local 3D Tejas asset
│   ├── iaf_fighter_tarmac.jpg
│   └── tejas_hangar.jpg
├── src/
│   ├── assets/                       # Vite-bundled imagery (reliable GH Pages builds)
│   │   ├── iaf_fighter_tarmac.jpg
│   │   └── tejas_hangar.jpg
│   ├── components/
│   │   ├── AiAssistant/              # Contextual assistant view
│   │   ├── Auth/                     # 2-Step Login Gate & department selector
│   │   ├── CommandCenter/            # Map, base ops, fleet overview, approvals
│   │   ├── DataTrust/                # Trust grades A–D & Verify-First Queue
│   │   ├── DepartmentWorkspace/      # Dedicated placeholder/setup views
│   │   ├── DigitalTwin/              # Enlarged 3D Aircraft Health workstation
│   │   ├── Header/                   # Top search, Live/Demo badge, profile menu
│   │   ├── Logistics/                # Inventory, ESRI stock map, bilingual notice
│   │   ├── Maintenance/              # MCC dashboard, modals & hangar lightbox
│   │   ├── Optimizer/                # Readiness sandbox & bottleneck ranker
│   │   ├── Reports/                  # Reports & decision ledger viewer
│   │   ├── Security/                 # Security modal & AccessRestrictedView
│   │   ├── Sidebar/                  # Dark navy department-aware navigation shell
│   │   ├── TechRecords/              # PDF/CSV import, mapping & audit views
│   │   └── WorkOrders/               # Legacy/shared work order views
│   ├── data/                         # Client-side synthetic datasets
│   ├── services/
│   │   ├── apiClient.ts              # Typed REST client + automatic fallback
│   │   └── mockAirDoctorService.ts   # In-memory demo store for offline mode
│   ├── types/aircraft.ts             # Shared TypeScript interfaces
│   └── App.tsx                       # Auth session, RBAC route matrix & layout
├── package.json
├── render.yaml                       # Render backend deployment blueprint
├── requirements.txt
└── vite.config.ts                    # Base path config for GitHub Pages
```

---

## 🔌 API Overview

The FastAPI backend exposes **60 REST endpoints** (interactive Swagger UI at `/api/docs`):

| Domain | Base Path | Key Capabilities |
| :--- | :--- | :--- |
| **Health & Fleet** | `/api/healthz`, `/api/bases`, `/api/fleet/*`, `/api/aircraft/*` | Fleet summary, airbase listings, 3D aircraft data, component health |
| **Command Center** | `/api/commander/*` | Fleet readiness metrics, airbase map data, RBAC command approvals |
| **Auth & Security** | `/api/auth/*`, `/api/departments/*` | Department profiles, 2-step TOTP login verification, auth status |
| **Tech Records & CSV** | `/api/tech-records/*`, `/api/csv/*` | Record listing, PDF/CSV upload, field mapping, verification commits |
| **Logistics & Spares** | `/api/logistics/*` | Inventory KPIs, search/filters, reservations, material requests, transfers |
| **Maintenance (MCC)** | `/api/maintenance/*` | KPIs, work orders, stage transitions, part receipt confirmation, sign-offs, techs & bays |
| **Optimizer & Trust** | `/api/optimizer/*`, `/api/trust/*` | What-if simulation, bottleneck ranking, Verify-First Queue decisions |
| **Ledger & ML Slot** | `/api/ledger/*`, `/api/model/*`, `/api/chat` | SHA-256 hash-chain verification, CSV audit export, RUL prediction slot, assistant |

---

## 🚀 Quickstart Guide

### Prerequisites
- **Node.js** `20+` (with `npm`)
- **Python** `3.11+` (`3.12` / `3.13` supported)

### 1. Clone the Repository
```bash
git clone https://github.com/swiftcoder0/AIr-Doctor.git
cd AIr-Doctor
```

### 2. Start the Frontend
```bash
npm install
npm run dev
```
Open **`http://127.0.0.1:5173/`** in your browser.

### 3. Start the Backend (Optional — enables live SQLite persistence)
In a separate terminal:
```bash
pip install -r requirements.txt
uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```
- **API Base:** `http://127.0.0.1:8000`
- **Swagger UI:** `http://127.0.0.1:8000/api/docs`
- **ReDoc:** `http://127.0.0.1:8000/api/redoc`

> **Tip:** If the backend is not running, the frontend automatically falls back to `mockAirDoctorService.ts` so every department remains interactive.

### 4. Production Build
```bash
# Standard build
npm run build

# GitHub Pages build (uses /AIr-Doctor/ base path)
GITHUB_PAGES=true npm run build
```

---

## 🧪 Testing & Verification

Run the full automated backend test suite and frontend TypeScript/Vite build check:

```bash
# Backend pytest suite (48 tests across 9 modules)
python -m pytest backend/tests -v

# Frontend type-check & production bundle
npm run build
```

| Test Suite | Coverage |
| :--- | :--- |
| `test_api_endpoints.py` | Health, bases, fleet summary, aircraft filters, inventory, work orders, optimizer, ledger CSV |
| `test_commander.py` | Commander KPIs, airbases, approvals, RBAC & ledger recording |
| `test_csv_workflow.py` | Valid CSV preview/commit, missing headers, invalid units, duplicate detection |
| `test_cybersecurity_and_model_slot.py` | Auth status, TOTP verification, RBAC `403` guard, SHA-256 ledger chain, ML slot, 2-step login |
| `test_logistics_workflow.py` | Logistics KPIs, inventory filters, reservations + RBAC, requests CRUD, transfers/procurement |
| `test_maintenance_workflow.py` | MCC KPIs, work order filters, `WO-1042` detail, stage updates, part receipt, sign-off, techs/bays |
| `test_persistence.py` | SQLite persistence across restarts & dynamic assistant queries |
| `test_tech_records_workflow.py` | Record stats, filters, PDF upload, CSV upload, verification commit + RBAC |
| `test_trust_decisions.py` | Trust records, Verify-First Queue & rejection workflow |

---

## 🌐 Deployment

- **Frontend (GitHub Pages):** Automatically built and deployed on every push to `main` via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) with `GITHUB_PAGES="true"` and `VITE_API_URL` configured for the hosted API.
- **Backend (Render):** Blueprint provided in [`render.yaml`](render.yaml) using Python `3.12.8`, SQLite persistence, and configurable `CORS_ORIGINS`.

---

## 🔒 Security & Prototype Limitations

- **Frontend Route Guards ≠ Production Auth:** Department route protection prevents accidental cross-department navigation in the UI, but real production deployments must enforce server-side session authentication (e.g., signed JWT / OIDC tokens) rather than client-supplied role headers.
- **Synthetic Data Only:** No real defence, squadron, aircraft serial, or operational deployment data is included anywhere in this repository.
- **No Auto-Training:** Uploading PDF/CSV technical records never trains an ML model automatically; dataset curation, validation, and model governance remain a separate offline workflow.
- **No External IAF Connectivity:** IMMOLS and e-MMS references link exclusively to official public Government of India press releases/manuals. AirDoctor maintains connector status as **Not configured**.

---

<div align="center">

Built with precision for aircraft health, diagnostics, and maintenance workflow engineering.

**AirDoctor** · `main` branch · [swiftcoder0/AIr-Doctor](https://github.com/swiftcoder0/AIr-Doctor)

</div>
