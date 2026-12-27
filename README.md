# CivicLens

> **Turning Civic Complaints into Actionable Intelligence.**

[![Status](https://img.shields.io/badge/status-architecture%20%26%20planning-blue)](#6-development-roadmap)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

CivicLens is an AI-powered civic infrastructure intelligence platform designed to transform fragmented citizen reports into structured, prioritized, and location-aware insights for maintenance teams.

- **Initial Geographical Focus:** Pune, India
- **Initial Issue Categories:** Potholes, Garbage Accumulation, and Broken Streetlights
- **Repository:** [https://github.com/Dhruv269/CivicLens](https://github.com/Dhruv269/CivicLens)
- **Architecture Specification:** [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)

> **Project Status:** Pre-implementation. Only the project license and technical architecture specification currently exist in this repository. No application source code or backend migrations have been implemented yet.

---

## 1. Project Overview

### The Problem
Urban infrastructure issues such as road potholes, uncollected garbage, and non-functioning streetlights are frequently reported through disconnected channels with inconsistent descriptions, missing location context, and duplicate submissions. Without structured triage, maintenance teams struggle to distinguish isolated minor issues from recurring, high-severity hazards affecting busy streets and neighborhoods.

### Intended Impact
CivicLens aims to bridge citizen reporting and operational triage by combining structured complaint intake, AI-assisted classification with human oversight, duplicate detection, spatial clustering, and explainable priority scoring—while preserving citizen privacy on public maps.

---

## 2. Core Features (Planned MVP)

All features listed below are **planned for the MVP** and are **not yet implemented**:

| Feature Area | Planned Capability | Current Status |
| --- | --- | --- |
| **Citizen Complaint Submission** | Authenticated reporting form with description, photograph, category selection, and map coordinates | Planned |
| **Complaint Tracking** | Citizen view of submitted reports and transparent status history updates | Planned |
| **AI-Assisted Classification** | Server-side multimodal classification (category, confidence, severity hint) with manual fallback when unavailable | Planned |
| **Human Review Queue** | Flagging uncertain, low-confidence, mismatched, or fallback submissions for explicit administrator review | Planned |
| **Potential Duplicate Detection** | Location, category, and description similarity checks that link candidate duplicates without auto-deleting reports | Planned |
| **Geographic Clustering** | Spatial grouping of nearby reports to surface recurring infrastructure hotspots | Planned |
| **Explainable Priority Scoring** | Transparent `0–100` scoring combining severity, recurrence, unresolved age, and evidence quality | Planned |
| **Administrative Dashboard** | Triage queue, maintenance crew assignment, status management, AI/duplicate review, and live database-derived analytics | Planned |
| **Privacy-Preserving Public Map** | Public Pune map displaying only approximate locations, generic/admin-approved summaries, and explicitly consented photos | Planned |

---

## 3. Technology Stack (Planned)

| Layer | Planned Technology | Purpose |
| --- | --- | --- |
| **Frontend** | React + TypeScript + Vite | Single-page application with separate citizen and administrative routes |
| **Styling** | Tailwind CSS | Responsive utility-first UI styling |
| **Backend & Database** | Supabase + PostgreSQL + Row Level Security (RLS) | Managed database, authentication, private file storage, and database-enforced access control |
| **Server-Side Logic** | Supabase Edge Functions | Secure server-side execution boundary for AI inference |
| **AI Classification** | Gemini API *(server-side only)* | Multimodal image and text analysis via Edge Function |
| **Mapping** | Leaflet + OpenStreetMap | Interactive Pune issue maps and location picker |
| **Geospatial Analysis** | Turf.js | Distance calculations and DBSCAN spatial clustering |
| **Analytics** | Recharts | Charts and operational metrics computed strictly from database records |

---

## 4. Intended Repository Structure

Frontend and backend components are organized separately within the repository:

```text
CivicLens/
├── frontend/                 # React + TypeScript + Vite application
├── backend/
│   └── supabase/
│       ├── migrations/       # PostgreSQL schema, RLS policies, and triggers
│       ├── functions/        # Server-side Edge Functions (e.g., Gemini proxy)
│       └── seed.sql          # Synthetic demo fixtures (clearly labeled)
├── docs/
│   └── ARCHITECTURE.md       # Detailed technical architecture specification
├── .env.example              # Environment variable template
├── .gitignore
├── LICENSE
└── README.md
```

For full database schema, RLS policies, trigger contracts, duplicate detection math, clustering parameters, and priority scoring formulas, see [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

---

## 5. Privacy and Security Principles

CivicLens is designed around strict privacy-by-default and least-privilege principles:

- **Private Exact Coordinates:** Exact citizen-submitted coordinates and optional landmark labels remain restricted to the reporting citizen and authorized administrators for dispatch and duplicate analysis.
- **Approximate Public Mapping:** Public map views expose only deliberately rounded approximate coordinates (`~100m` grid precision) to reduce location re-identification risk.
- **Explicit Photo Consent & Metadata Hygiene:** Complaint photographs are stored in a private bucket, stripped of EXIF/GPS metadata before upload, and made visible on the public map only when the citizen explicitly opts in (with the ability to withdraw consent later).
- **Human-in-the-Loop AI Review:** AI predictions serve strictly as triage assistance, fall back cleanly to manual classification when unavailable, and require human review before detailed descriptions appear publicly.
- **No Exposed Secrets:** API keys (such as `GEMINI_API_KEY`) and database `service_role` credentials never reside in frontend code or `VITE_*` environment variables.
- **Database-Enforced Access Control:** Role-based access control, column-level `INSERT`/`UPDATE` restrictions, trigger-maintained status history, and PostgreSQL Row Level Security (RLS) protect data at the database layer.
- **Clear Identification of Synthetic Data:** Any demonstration fixtures used for testing or presentation are synthetic and must never be represented as official municipal data or government partnerships.

---

## 6. Development Roadmap

- [x] **Milestone 0 — Repository & Architecture Specification:** License initialization and comprehensive system design in [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).
- [ ] **Milestone 1 — Repository & Backend Foundation:** Scaffold `frontend/` and `backend/supabase/`, apply PostgreSQL schema, RLS policies, triggers, private storage bucket, and authentication roles.
- [ ] **Milestone 2 — Citizen Submission & Tracking:** Build Pune map location picker, EXIF-stripped photo upload, consent controls, duplicate pre-checks, complaint persistence, and citizen status tracking.
- [ ] **Milestone 3 — Server-Side AI Integration:** Implement the server-side Gemini Edge Function with structured output, manual fallback resilience, and human-review flagging.
- [ ] **Milestone 4 — Administrative Dashboard & Spatial Intelligence:** Build DBSCAN hotspot clustering, explainable priority scoring queue, team assignment, AI/duplicate review workflows, and live Recharts analytics.
- [ ] **Milestone 5 — Verification & Deployment:** Execute RLS/privilege negative tests, verify secret isolation, seed clearly labeled synthetic Pune test data, and deploy the application.

---

## 7. Getting Started

Implementation of CivicLens has **not started yet**. Application dependencies, environment templates, database migrations, and local setup commands have not been scaffolded.

Setup and local development instructions will be added here once the `frontend/` and `backend/supabase/` directories are initialized. In the meantime, refer to [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) for the planned system design and required environment configuration.

---

## 8. License

This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.
