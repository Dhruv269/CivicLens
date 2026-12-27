# CivicLens — MVP Technical Architecture Specification

> **Status:** Architecture Specification (Pre-Implementation)  
> **Initial Target Geography:** Pune, India (`18.5204° N, 73.8567° E`)  
> **Initial Issue Categories:** Potholes (`pothole`), Garbage Accumulation (`garbage`), Broken Streetlights (`streetlight`)  
> **Target Build Window:** ~4 days by 1 beginner-to-intermediate developer

---

## Repository Inspection Summary

Before authoring this specification, the repository at `/Users/dhruvjagtap269/CivicLens` was inspected:

- **Git State:** On branch `main` tracking `origin/main` (`https://github.com/Dhruv269/CivicLens.git`), single commit `21c2077 Initial commit`. Working tree is clean.
- **Existing Files:** Only `LICENSE` (MIT License, Copyright 2026 Dhruv269) and `.git/`. No `package.json`, source files, Supabase configuration, or documentation existed prior to this document.

---

## 1. Recommended Architecture & Reasoning

### Architecture Pattern: Single React SPA + Supabase BaaS + One Thin Edge Function

```mermaid
flowchart LR
    subgraph Browser["Client Browser (Single React + TypeScript + Vite SPA)"]
        CUI["Citizen Routes (/ , /report, /track)"]
        AUI["Admin Routes (/admin/*)"]
        LIB["Client Domain Logic (geo.ts, duplicates.ts, priority.ts)"]
        CUI --> LIB
        AUI --> LIB
    end

    subgraph Supabase["Supabase Platform"]
        AUTH["Supabase Auth (Email/Password + JWT)"]
        DB["PostgreSQL + RLS + Integrity Triggers"]
        ST["Private Storage (complaint-photos, Signed URLs)"]
        EF["Edge Function: classify-complaint"]
    end

    GEMINI["Google Gemini API (Multimodal Vision + Text)"]
    OSM["OpenStreetMap Tile Server (via Leaflet)"]

    Browser -->|"HTTPS + User JWT (supabase-js)"| AUTH
    Browser -->|"Public Read: public_complaint_feed | Auth: complaints"| DB
    Browser -->|"EXIF-Stripped Upload / Signed URL Read"| ST
    Browser -->|"JWT-authenticated POST { complaintId }"| EF
    EF -->|"Read Private Photo + Write AI Fields (service_role)"| ST
    EF -->|"Write AI Prediction + Confidence"| DB
    EF -->|"Server-side GEMINI_API_KEY"| GEMINI
    Browser -->|"Read-only Map Tiles"| OSM
```

### Architectural Reasoning & Stack Evaluation

| Proposed Technology | Decision | Reasoning |
| --- | --- | --- |
| **React + TypeScript + Vite + Tailwind CSS** | **Keep (Single SPA)** | One codebase, one deployment, separate citizen (`/`) and admin (`/admin/*`) routes via React Router. Avoids maintaining two separate frontend apps or SSR complexity. |
| **Supabase (PostgreSQL, Auth, Storage)** | **Keep** | Provides managed Postgres, JWT authentication, and object storage out of the box with zero backend boilerplate. |
| **Supabase Edge Function (`classify-complaint`)** | **Add (1 thin function)** | **Critical security requirement:** Calling Gemini from React would leak `GEMINI_API_KEY` in the browser bundle. One co-located Deno Edge Function acts as a secure proxy without introducing a separate backend server or microservices. |
| **PostgreSQL without PostGIS** | **Simplify (Plain `double precision` lat/lng)** | For an MVP in one city (~hundreds to a few thousand complaints), storing `latitude` and `longitude` as `double precision` with a composite B-tree index is dramatically simpler for a first-year CS student than configuring PostGIS `GEOGRAPHY` serialization with `supabase-js`. |
| **Leaflet + OpenStreetMap** | **Keep (`react-leaflet`)** | Zero API keys, zero billing cards, reliable rendering for Pune street-level pins and cluster circles. |
| **Gemini API** | **Keep (via Edge Function)** | Multimodal (`gemini-2.5-flash` by default) handles image + description in a single call with structured JSON output, keeping classification logic concise. |
| **Turf.js** | **Simplify to Modular Imports** | Instead of importing the entire `@turf/turf` monolith, import only `@turf/distance`, `@turf/clusters-dbscan`, and `@turf/helpers` to keep the bundle small and code readable. |
| **Recharts** | **Keep** | Declarative React components for bar/pie/area charts derived directly from database query results. |

### Key Design Principles

1. **No Microservices:** All data access flows directly through `supabase-js` protected by PostgreSQL Row Level Security (RLS); only Gemini inference goes through a single Edge Function.
2. **Real Data Only:** Every map pin, cluster, priority score, and Recharts metric is computed from live PostgreSQL rows—no hardcoded dashboard counters or fabricated municipal data.
3. **Human-in-the-Loop & Graceful Degradation:** AI suggests category and severity; citizens and admins can always override, and submissions still succeed if the AI service is unavailable.
4. **Non-Destructive Duplicate Handling:** Potential duplicates are linked and flagged for admin review, never auto-deleted.

---

## 2. Proposed Folder Structure

A clean, predictable structure designed for one beginner-to-intermediate developer:

```text
CivicLens/
├── docs/
│   └── ARCHITECTURE.md
├── supabase/
│   ├── migrations/
│   │   └── 0001_initial_schema.sql      # Tables, public_complaint_feed, triggers, RLS, private storage
│   ├── seed.sql                         # Optional synthetic Pune demo records (clearly marked demo)
│   └── functions/
│       └── classify-complaint/
│           └── index.ts                 # Secure Gemini API proxy (validates JWT, returns JSON)
├── public/
│   └── favicon.svg
├── src/
│   ├── main.tsx
│   ├── App.tsx                          # React Router setup (Citizen & Admin routes)
│   ├── index.css                        # Tailwind CSS entry + Leaflet CSS import
│   ├── types/
│   │   ├── complaint.ts                 # Domain types, enums, priority & duplicate interfaces
│   │   └── database.ts                  # Typed row interfaces matching Postgres schema
│   ├── lib/
│   │   ├── supabase.ts                  # Single typed Supabase client instance
│   │   ├── constants.ts                 # Pune center/bounds, category metadata, weights
│   │   ├── geo.ts                       # Haversine distance, bounding-box filter, Turf DBSCAN clustering
│   │   ├── duplicates.ts                # Spatial + category + text similarity detector
│   │   ├── priority.ts                  # Explainable 0-100 priority score & breakdown calculator
│   │   ├── ai.ts                        # Edge Function client + image resize + manual fallback
│   │   └── analytics.ts                 # Pure aggregation helpers for Recharts from complaint rows
│   ├── services/
│   │   ├── complaintsService.ts         # Supabase queries/mutations for complaints & history
│   │   ├── teamsService.ts              # Fetch maintenance teams
│   │   └── storageService.ts            # Upload & resolve complaint photos
│   ├── hooks/
│   │   ├── useAuth.tsx                  # Auth context (session, profile, role, signIn/signOut)
│   │   └── useComplaints.ts             # Data fetching + loading/error state
│   ├── components/
│   │   ├── layout/
│   │   │   ├── CitizenLayout.tsx        # Public/citizen navbar & shell
│   │   │   ├── AdminLayout.tsx          # Admin sidebar & route guard
│   │   │   └── ProtectedRoute.tsx       # Auth & admin role gate
│   │   ├── map/
│   │   │   ├── PuneMap.tsx              # Reusable Leaflet map centered on Pune
│   │   │   ├── LocationPickerMap.tsx    # Click-to-pin + GPS locate for submission form
│   │   │   └── ClusterLayer.tsx         # Renders DBSCAN hotspot circles + popups
│   │   ├── complaints/
│   │   │   ├── ComplaintForm.tsx        # Photo, description, category, AI assist, duplicate check
│   │   │   ├── ComplaintCard.tsx        # Summary card with status badge & tracking code
│   │   │   └── StatusTimeline.tsx       # Citizen-visible audit history timeline
│   │   └── admin/
│   │       ├── PriorityBadge.tsx        # Score badge + hover/expandable component breakdown
│   │       ├── DuplicateReviewCard.tsx  # Side-by-side comparison for flagged duplicates
│   │       ├── TriageModal.tsx          # Status update, team assignment, AI override
│   │       └── AnalyticsCharts.tsx      # Recharts visualizations from live data
│   └── pages/
│       ├── auth/
│       │   └── LoginPage.tsx            # Citizen login & sign-up
│       ├── citizen/
│       │   ├── HomePage.tsx             # Public Pune issue map + recent community reports
│       │   ├── ReportIssuePage.tsx      # Authenticated complaint submission flow
│       │   ├── TrackComplaintsPage.tsx  # Citizen "My Reports" + tracking code lookup
│       │   └── ComplaintDetailPage.tsx  # Full view with photo, timeline, AI/priority info
│       └── admin/
│           ├── AdminLoginPage.tsx       # Admin sign-in portal
│           ├── AdminDashboardPage.tsx   # Live KPIs, hotspot map, urgent queue preview
│           ├── AdminQueuePage.tsx       # Filterable, priority-sorted complaint management table
│           └── AdminAnalyticsPage.tsx   # Category, resolution, and zone analytics
├── .env.example
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## 3. Database Schema

All tables live in the `public` schema, use lowercase snake_case identifiers, timezone-aware `timestamptz` timestamps, strict `CHECK` constraints, and explicit indexes on every foreign key and common query path.

### Entity Relationship Overview

```mermaid
erDiagram
    AUTH_USERS ||--|| PROFILES : "1:1 (trigger)"
    PROFILES ||--o{ COMPLAINTS : "reports (reporter_id)"
    PROFILES ||--o{ COMPLAINTS : "reviews (human_reviewed_by)"
    MAINTENANCE_TEAMS ||--o{ COMPLAINTS : "assigned (assigned_team_id)"
    COMPLAINTS ||--o{ COMPLAINTS : "potential_duplicate_of"
    COMPLAINTS ||--o{ COMPLAINT_STATUS_HISTORY : "has timeline (trigger)"
    COMPLAINTS ||--o{ COMPLAINT_INTERNAL_NOTES : "admin-only notes"
    COMPLAINTS ||--|| PUBLIC_COMPLAINT_FEED : "safe public projection (trigger)"
    PROFILES ||--o{ COMPLAINT_STATUS_HISTORY : "changed_by"
```

### Tables, Columns, Constraints & Indexes

#### 3.1 `public.profiles`
Stores user metadata and authorization role without relying on mutable `user_metadata` JWT claims.

| Column | Type | Constraints / Default | Purpose |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE` | Matches Supabase Auth user ID |
| `full_name` | `text` | `NOT NULL DEFAULT ''` | Display name |
| `phone` | `text` | `NULL` | Optional contact number |
| `role` | `text` | `NOT NULL DEFAULT 'citizen' CHECK (role IN ('citizen', 'admin'))` | Authorization role |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Account creation time |
| `updated_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Last profile update |

- **Automatic Creation Trigger:** `private.handle_new_user()` (`SECURITY DEFINER`, `SET search_path = ''`) fires `AFTER INSERT ON auth.users` and inserts `(NEW.id, COALESCE(NEW.raw_user_meta_data->>'full_name', ''), 'citizen')` into `public.profiles`. Role is always hardcoded to `'citizen'` on signup. Direct execution is revoked from `PUBLIC`, `anon`, and `authenticated`.

#### 3.2 `public.maintenance_teams`
Represents operational maintenance crews available for assignment (seeded with generic demo crews—never claiming official municipal partnerships). Restricted to authenticated administrators (`SELECT` is not exposed to `anon` or citizens); only the non-sensitive `assigned_team_name` is projected onto `public_complaint_feed`.

| Column | Type | Constraints / Default | Purpose |
| --- | --- | --- | --- |
| `id` | `bigint` | `GENERATED ALWAYS AS IDENTITY PRIMARY KEY` | Team identifier |
| `name` | `text` | `NOT NULL` | Crew name (e.g., `"Road Repair Crew Alpha"`) |
| `specialty` | `text` | `NOT NULL CHECK (specialty IN ('pothole', 'garbage', 'streetlight', 'general'))` | Primary category focus |
| `zone_label` | `text` | `NOT NULL` | Coverage area label (e.g., `"West Pune Demo Zone"`) |
| `contact_email` | `text` | `NULL` | Internal dispatch email (admin-only visibility) |
| `is_active` | `boolean` | `NOT NULL DEFAULT true` | Whether team accepts assignments |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Creation time |

#### 3.3 `public.complaints`
System-of-record table storing citizen reports, coordinates, AI metadata, duplicate links, and explainable priority fields. Direct reads are restricted to the owning citizen (`reporter_id = auth.uid()`) and admins; public map reads use `public.public_complaint_feed`.

| Column | Type | Constraints / Default | Purpose |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY DEFAULT gen_random_uuid()` | Primary ID |
| `tracking_code` | `text` | `NOT NULL UNIQUE` | Short human-readable ID (e.g., `CL-2026-0001`) |
| `reporter_id` | `uuid` | `NOT NULL REFERENCES public.profiles(id) ON DELETE RESTRICT` | Submitting citizen (private; never projected to public feed) |
| `category` | `text` | `NOT NULL CHECK (category IN ('pothole', 'garbage', 'streetlight'))` | Active issue category |
| `description` | `text` | `NOT NULL CHECK (char_length(description) BETWEEN 10 AND 2000)` | Original citizen description (preserved privately for owning citizen + admins; never projected to public feed) |
| `public_summary` | `text` | `NULL CHECK (public_summary IS NULL OR char_length(public_summary) <= 500)` | Explicitly admin-reviewed and approved public summary (NULL until admin review; never auto-populated from `ai_summary` or citizen insert) |
| `photo_path` | `text` | `NULL` | Path in private `complaint-photos` bucket (`<uid>/<uuid>.jpg`) |
| `photo_public_consent` | `boolean` | `NOT NULL DEFAULT false` | Explicit opt-in allowing photo display on public map (citizen-insertable via column grant; defaults to `false`) |
| `latitude` | `double precision` | `NOT NULL CHECK (latitude BETWEEN -90 AND 90)` | WGS84 latitude |
| `longitude` | `double precision` | `NOT NULL CHECK (longitude BETWEEN -180 AND 180)` | WGS84 longitude |
| `address_label` | `text` | `NULL` | Optional landmark / street label |
| `ai_predicted_category` | `text` | `NULL CHECK (ai_predicted_category IN ('pothole', 'garbage', 'streetlight', 'uncertain'))` | Gemini category output (Edge Function `service_role` write only) |
| `ai_confidence` | `numeric(4,3)` | `NULL CHECK (ai_confidence BETWEEN 0 AND 1)` | Gemini confidence (`0.000`–`1.000`) |
| `ai_severity` | `integer` | `NULL CHECK (ai_severity BETWEEN 1 AND 5)` | Gemini severity suggestion |
| `ai_summary` | `text` | `NULL` | Short AI explanation |
| `ai_status` | `text` | `NOT NULL DEFAULT 'pending' CHECK (ai_status IN ('completed', 'fallback_manual', 'failed', 'pending'))` | AI execution outcome |
| `needs_human_review` | `boolean` | `NOT NULL DEFAULT true` | Defaults to `true`; cleared to `false` only when `ai_status = 'completed'`, `ai_confidence >= 0.70`, and `ai_predicted_category = category` |
| `human_reviewed_by` | `uuid` | `NULL REFERENCES public.profiles(id) ON DELETE SET NULL` | Admin who verified/overrode AI (private) |
| `human_reviewed_at` | `timestamptz` | `NULL` | Timestamp of human verification |
| `status` | `text` | `NOT NULL DEFAULT 'submitted' CHECK (status IN ('submitted', 'triaged', 'in_progress', 'resolved', 'rejected'))` | Workflow state |
| `assigned_team_id` | `bigint` | `NULL REFERENCES public.maintenance_teams(id) ON DELETE SET NULL` | Assigned crew |
| `status_update_note` | `text` | `NULL CHECK (status_update_note IS NULL OR char_length(status_update_note) <= 1000)` | Latest admin public note copied into `complaint_status_history` on update |
| `potential_duplicate_of` | `uuid` | `NULL REFERENCES public.complaints(id) ON DELETE SET NULL` | Candidate original complaint (set by `BEFORE INSERT` trigger) |
| `duplicate_similarity` | `numeric(4,3)` | `NULL CHECK (duplicate_similarity BETWEEN 0 AND 1)` | Similarity score at submission |
| `duplicate_review_status` | `text` | `NOT NULL DEFAULT 'none' CHECK (duplicate_review_status IN ('none', 'flagged', 'confirmed_duplicate', 'dismissed'))` | Admin duplicate disposition |
| `severity_rating` | `integer` | `NOT NULL DEFAULT 3 CHECK (severity_rating BETWEEN 1 AND 5)` | Active severity used in priority formula |
| `priority_score` | `numeric(5,2)` | `NOT NULL DEFAULT 0 CHECK (priority_score BETWEEN 0 AND 100)` | Server-computed priority score (`0`–`100`) |
| `priority_breakdown` | `jsonb` | `NOT NULL DEFAULT '{}'::jsonb` | Server-computed factor-by-factor score components |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Submission time |
| `updated_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Last update time |
| `resolved_at` | `timestamptz` | `NULL` | Automatically set when status becomes `'resolved'` |

- **Tracking Code Generation:** A Postgres `SEQUENCE public.complaint_seq` + `BEFORE INSERT` trigger formats `tracking_code` as `'CL-' || to_char(now(), 'YYYY') || '-' || lpad(nextval('public.complaint_seq')::text, 4, '0')`, overriding any client-supplied value.

#### 3.4 `public.complaint_status_history`
Immutable, trigger-generated timeline of every status change, assignment, and public admin update note. **Citizens and admins have zero direct `INSERT`/`UPDATE`/`DELETE` privileges on this table.**

| Column | Type | Constraints / Default | Purpose |
| --- | --- | --- | --- |
| `id` | `bigint` | `GENERATED ALWAYS AS IDENTITY PRIMARY KEY` | Event ID |
| `complaint_id` | `uuid` | `NOT NULL REFERENCES public.complaints(id) ON DELETE CASCADE` | Parent complaint |
| `old_status` | `text` | `NULL CHECK (old_status IN ('submitted', 'triaged', 'in_progress', 'resolved', 'rejected'))` | Previous status (`NULL` on creation) |
| `new_status` | `text` | `NOT NULL CHECK (new_status IN ('submitted', 'triaged', 'in_progress', 'resolved', 'rejected'))` | New status |
| `note` | `text` | `NULL CHECK (note IS NULL OR char_length(note) <= 1000)` | Citizen-visible status update note |
| `changed_by` | `uuid` | `NULL REFERENCES public.profiles(id) ON DELETE SET NULL` | Actor UUID (never projected to `public_complaint_feed`) |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Event timestamp |

#### 3.5 `public.complaint_internal_notes` (Admin-Only)
Isolates internal administrative triage remarks from citizens and anonymous visitors.

| Column | Type | Constraints / Default | Purpose |
| --- | --- | --- | --- |
| `id` | `bigint` | `GENERATED ALWAYS AS IDENTITY PRIMARY KEY` | Note ID |
| `complaint_id` | `uuid` | `NOT NULL REFERENCES public.complaints(id) ON DELETE CASCADE` | Target complaint |
| `author_id` | `uuid` | `NOT NULL REFERENCES public.profiles(id) ON DELETE RESTRICT` | Admin author |
| `note` | `text` | `NOT NULL CHECK (char_length(note) BETWEEN 1 AND 2000)` | Internal operational note |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` | Creation time |

#### 3.6 `public.public_complaint_feed` (Safe Public Read Projection)
Trigger-synchronized read-only projection for the public Pune map, public map clustering, public analytics, and tracking-code lookup. Using a dedicated projection table instead of a `SECURITY DEFINER` view avoids `security_definer_view` linter failures while guaranteeing that `reporter_id`, exact `latitude`/`longitude`, `address_label`, raw unreviewed `description`, `human_reviewed_by`, `changed_by`, `complaint_internal_notes`, and unconsented photos are **never** exposed to `anon` or other citizens.

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | `uuid PRIMARY KEY REFERENCES public.complaints(id) ON DELETE CASCADE` | Complaint ID |
| `tracking_code` | `text NOT NULL UNIQUE` | Public tracking code (`CL-YYYY-NNNN`) |
| `category` | `text NOT NULL` | `pothole` \| `garbage` \| `streetlight` |
| `public_summary` | `text NOT NULL` | Strict public summary: uses explicitly admin-approved `complaints.public_summary` when `human_reviewed_at IS NOT NULL`, otherwise a generic category message (e.g., `"Reported pothole issue (pending admin review)"`). Never publishes `complaints.description` or `ai_summary`. |
| `approx_latitude` | `double precision NOT NULL` | Deliberately approximate latitude rounded to **3 decimal places** (`~111m` resolution at Pune's `18.52° N` latitude); exact `complaints.latitude` is never exposed publicly |
| `approx_longitude` | `double precision NOT NULL` | Deliberately approximate longitude rounded to **3 decimal places** (`~105m` resolution at Pune's `18.52° N` latitude); exact `complaints.longitude` is never exposed publicly |
| `status` | `text NOT NULL` | Current workflow status |
| `severity_rating` | `integer NOT NULL` | `1`–`5` |
| `priority_score` | `numeric(5,2) NOT NULL` | `0`–`100` |
| `priority_breakdown` | `jsonb NOT NULL` | Explainable score components |
| `assigned_team_name` | `text` | Non-PII crew label (e.g., `"Road Repair Crew Alpha"`) |
| `public_photo_path` | `text` | Storage object path (not a URL); populated **only** when `photo_public_consent = true AND status <> 'rejected'`, else `NULL` |
| `status_timeline` | `jsonb NOT NULL DEFAULT '[]'::jsonb` | Array of `{ old_status, new_status, note, created_at }` (no `changed_by` UUIDs) |
| `created_at` | `timestamptz NOT NULL` | Submission time |
| `updated_at` | `timestamptz NOT NULL` | Last update time |
| `resolved_at` | `timestamptz` | Resolution timestamp |

#### 3.7 Database Integrity Triggers & `SECURITY DEFINER` Hardening (`private` Schema + Admin RPC)
Trigger functions reside in a non-exposed `private` schema (`REVOKE ALL ON SCHEMA private FROM PUBLIC, anon, authenticated;`). No `SECURITY DEFINER` RLS helper functions are placed in `public`, and RLS policies use standard `SECURITY INVOKER` inline checks. Because direct table `UPDATE` on `public.complaints` is restricted via column-level grants solely to `photo_public_consent` (so citizens can only withdraw photo consent), administrative complaint updates go through one hardened `SECURITY DEFINER` RPC (`public.admin_update_complaint`).

| Function | Privilege Mode | Why Needed / Scope | Mandatory Hardening |
| --- | --- | --- | --- |
| `private.handle_new_user()` | `SECURITY DEFINER` | Trigger on `auth.users` must insert initial `'citizen'` row into `public.profiles` before session exists | `SET search_path = ''`, owned by migration/`postgres` role (never `anon`/`authenticated`), `REVOKE ALL ... FROM PUBLIC, anon, authenticated`, hardcodes `role = 'citizen'` (ignores `raw_user_meta_data` roles) |
| `private.enforce_complaint_insert_defaults()` | `SECURITY DEFINER` | Trigger on `complaints` needs cross-row `complaints` read for duplicate detection and `nextval('public.complaint_seq')` | `SET search_path = ''`, owned by migration/`postgres` role, `REVOKE ALL ... FROM PUBLIC, anon, authenticated`, checks `TG_OP = 'INSERT'` and `(select auth.uid()) IS NOT NULL` (unless migration/seed session), forces `reporter_id := (select auth.uid())` and `needs_human_review := true`, preserves `COALESCE(NEW.photo_public_consent, false)`, validates `photo_path` prefix |
| `private.handle_complaint_update()` | `SECURITY INVOKER` | Validates transitions, `resolved_at`, `updated_at`, public summary gate, and recomputes priority using `public_complaint_feed` | Runs with caller/admin context; `SET search_path = ''`; no RLS bypass |
| `private.record_history_and_sync_feed()` | `SECURITY DEFINER` | Writes `complaint_status_history` and `public_complaint_feed` where `anon`/`authenticated` have zero write grants | `SET search_path = ''`, owned by migration/`postgres` role, `REVOKE ALL ... FROM PUBLIC, anon, authenticated`, verifies `TG_TABLE_NAME = 'complaints'`, derives `changed_by` strictly from `COALESCE((select auth.uid()), NEW.human_reviewed_by)` (or `NEW.reporter_id` on insert), enforces generic category message until `human_reviewed_at IS NOT NULL` + explicit admin `public_summary`, rounds public coordinates to 3 decimal places, omits `address_label`, and clears `public_photo_path` when `photo_public_consent = false` |
| `public.admin_update_complaint(...)` | `SECURITY DEFINER` | Enables admin triage updates on `complaints` while direct `UPDATE` grants remain restricted to `photo_public_consent` | `SET search_path = ''`, owned by migration/`postgres` role, `REVOKE ALL ... FROM PUBLIC, anon`, `GRANT EXECUTE TO authenticated`, first statement checks `(select auth.uid()) IS NOT NULL` AND `EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')` (raises `42501` insufficient_privilege otherwise); explicit typed parameters only (no arbitrary JSON patch) |

#### Exact Specification of `public.admin_update_complaint(...)`

1. **Exact RPC Signature & Privileges:**
   ```sql
   CREATE OR REPLACE FUNCTION public.admin_update_complaint(
     p_complaint_id uuid,
     p_category text DEFAULT NULL,
     p_status text DEFAULT NULL,
     p_assigned_team_id bigint DEFAULT NULL,
     p_clear_assigned_team boolean DEFAULT false,
     p_severity_rating integer DEFAULT NULL,
     p_public_summary text DEFAULT NULL,
     p_clear_public_summary boolean DEFAULT false,
     p_status_update_note text DEFAULT NULL,
     p_duplicate_review_status text DEFAULT NULL,
     p_mark_human_reviewed boolean DEFAULT false
   )
   RETURNS public.complaints
   LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = ''
   ```
   - **Ownership & Execution Grants:** Owned by the migration/`postgres` role (never `anon` or `authenticated`), with `REVOKE ALL ON FUNCTION public.admin_update_complaint(uuid, text, text, bigint, boolean, integer, text, boolean, text, text, boolean) FROM PUBLIC, anon;` and `GRANT EXECUTE ON FUNCTION public.admin_update_complaint(uuid, text, text, bigint, boolean, integer, text, boolean, text, text, boolean) TO authenticated;`.
2. **Authorization Guard (First Statement):**
   - Verifies `(select auth.uid()) IS NOT NULL` AND `EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')`. Rejects any unauthenticated or non-admin caller immediately with `SQLSTATE '42501'` (`insufficient_privilege`).
3. **Explicit Column Whitelist (No Arbitrary JSON-to-Column Updates):**
   - Accepts **only** the typed parameters listed above—never a `jsonb` key-value patch or dynamic `EXECUTE` SQL—so unknown or unsupported fields are rejected by signature matching.
   - **Modifiable fields only:** `category`, `status`, `assigned_team_id`, `severity_rating`, `public_summary`, `status_update_note`, `duplicate_review_status`, plus server-derived `human_reviewed_by`, `human_reviewed_at`, and `needs_human_review` (cleared to `false` when `p_mark_human_reviewed = true`).
   - **Protected citizen & system fields (never modifiable via this RPC):** `id`, `tracking_code`, `reporter_id`, `description`, `latitude`, `longitude`, `address_label`, `photo_path`, `photo_public_consent`, `ai_predicted_category`, `ai_confidence`, `ai_severity`, `ai_summary`, `ai_status`, `potential_duplicate_of`, `duplicate_similarity`, and `created_at`.
4. **Input Validation Rules (All Schema-Qualified):**
   - `p_complaint_id`: Must be non-null and exist in `public.complaints` (raises `P0002` `no_data_found` otherwise).
   - `p_category`: When non-null, must be in `('pothole', 'garbage', 'streetlight')`.
   - `p_status`: When non-null, must be in `('submitted', 'triaged', 'in_progress', 'resolved', 'rejected')` and satisfy valid transitions (`'rejected'` cannot jump directly to `'resolved'` without reopening to `'triaged'`; `'resolved'`/`'rejected'` cannot revert to `'submitted'`).
   - `p_assigned_team_id` / `p_clear_assigned_team`: Rejects `p_assigned_team_id IS NOT NULL AND p_clear_assigned_team = true`; when `p_assigned_team_id` is non-null, requires `EXISTS (SELECT 1 FROM public.maintenance_teams t WHERE t.id = p_assigned_team_id AND t.is_active = true)`.
   - `p_severity_rating`: When non-null, must be between `1` and `5`.
   - `p_public_summary` / `p_clear_public_summary`: Rejects `p_public_summary IS NOT NULL AND p_clear_public_summary = true`; when `p_public_summary` is non-null, `trim(p_public_summary)` must be `1..500` characters.
   - `p_status_update_note`: When non-null, `trim(p_status_update_note)` must be `1..1000` characters.
   - `p_duplicate_review_status`: When non-null, must be in `('none', 'flagged', 'confirmed_duplicate', 'dismissed')`, and `'confirmed_duplicate'` / `'dismissed'` requires `existing.potential_duplicate_of IS NOT NULL`.
5. **Consent & Public-Summary Non-Bypass Guarantees:**
   - **Photo Consent:** `photo_public_consent` and `photo_path` are excluded from the RPC, so admins cannot override or re-enable a citizen's withdrawn consent (`false → true`).
   - **Public Summary Approval Gate:** Setting `p_public_summary` requires either `p_mark_human_reviewed = true` (which sets `human_reviewed_by := (select auth.uid())`, `human_reviewed_at := pg_catalog.now()`, `needs_human_review := false`) or an already-reviewed complaint (`existing.human_reviewed_at IS NOT NULL AND existing.human_reviewed_by IS NOT NULL`); otherwise the call raises `22023` (`invalid_parameter_value`).
6. **Trigger Preservation:**
   - Performs a single `UPDATE public.complaints SET ... WHERE id = p_complaint_id` and returns the updated row (`RETURNING *`), ensuring `private.handle_complaint_update()` and `private.record_history_and_sync_feed()` execute normally for status-transition checks, `resolved_at`/`updated_at` timestamps, server-side `priority_score`/`priority_breakdown` recalculation, `complaint_status_history` logging, and `public_complaint_feed` synchronization.

Trigger behavior details:
1. **`private.enforce_complaint_insert_defaults()` (`BEFORE INSERT` on `complaints`):**
   - Preserves `NEW.photo_public_consent := COALESCE(NEW.photo_public_consent, false)`.
   - Forces `NEW.reporter_id := (select auth.uid())`, `NEW.status := 'submitted'`, `NEW.assigned_team_id := NULL`, `NEW.status_update_note := NULL`, `NEW.public_summary := NULL`, `NEW.human_reviewed_by := NULL`, `NEW.human_reviewed_at := NULL`, `NEW.resolved_at := NULL`, `NEW.severity_rating := 3`, `NEW.ai_status := 'pending'`, `NEW.ai_predicted_category := NULL`, `NEW.ai_confidence := NULL`, `NEW.ai_severity := NULL`, `NEW.ai_summary := NULL`, **`NEW.needs_human_review := true`**, `NEW.duplicate_review_status := 'none'`.
   - Generates `NEW.tracking_code` from `public.complaint_seq`, validates `NEW.photo_path` (if non-null) starts with `(select auth.uid())::text || '/'`, runs authoritative SQL duplicate detection using exact `latitude`/`longitude`, and computes initial `priority_score` + `priority_breakdown`.
2. **`private.handle_complaint_update()` (`BEFORE UPDATE` on `complaints`):**
   - Validates workflow state transitions (e.g., blocks transitioning directly from `'rejected'` to `'resolved'` without reopening to `'triaged'`; restricts `'submitted'` → `'triaged'`/`'in_progress'`/`'resolved'`/`'rejected'`).
   - Enforces the public summary approval gate: clears `NEW.public_summary := NULL` if `NEW.human_reviewed_at IS NULL OR NEW.human_reviewed_by IS NULL` (preventing unreviewed or Edge Function writes from setting `public_summary`).
   - Sets `NEW.resolved_at := now()` when entering `'resolved'` and clears it if reopened; refreshes `NEW.updated_at := now()`; recomputes `priority_score` and `priority_breakdown`.
3. **`private.record_history_and_sync_feed()` (`AFTER INSERT OR UPDATE` on `complaints`):**
   - On `INSERT`: inserts `(NEW.id, NULL, 'submitted', 'Complaint submitted', NEW.reporter_id)` into `public.complaint_status_history`.
   - On `UPDATE`: whenever `OLD.status IS DISTINCT FROM NEW.status`, `OLD.assigned_team_id IS DISTINCT FROM NEW.assigned_team_id`, or `NEW.status_update_note IS NOT NULL AND NEW.status_update_note IS DISTINCT FROM OLD.status_update_note`, atomically appends a row to `public.complaint_status_history` with `changed_by = COALESCE((select auth.uid()), NEW.human_reviewed_by)`.
   - Upserts `public.public_complaint_feed` in the same transaction:
     - Writes deliberately approximate coordinates (`approx_latitude = round(NEW.latitude::numeric, 3)::double precision`, `approx_longitude = round(NEW.longitude::numeric, 3)::double precision`) and never copies `address_label`.
     - Immediately clears `public_photo_path` to `NULL` whenever `NEW.photo_public_consent = false` (including owner consent withdrawal `true -> false`) or `NEW.status = 'rejected'`; sets `public_photo_path := NEW.photo_path` **only** when `NEW.photo_public_consent = true AND NEW.status <> 'rejected'`. (PostgreSQL triggers never generate Storage signed URLs; the client fetches signed URLs separately.)
     - Enforces the public summary publication rule (`ai_summary` is **never** published automatically, even with regex filtering):
       ```sql
       CASE
         WHEN NEW.human_reviewed_at IS NOT NULL
           AND NEW.human_reviewed_by IS NOT NULL
           AND NULLIF(trim(NEW.public_summary), '') IS NOT NULL
         THEN trim(NEW.public_summary)
         WHEN NEW.category = 'pothole' THEN 'Reported pothole issue (pending admin review)'
         WHEN NEW.category = 'garbage' THEN 'Reported garbage accumulation issue (pending admin review)'
         ELSE 'Reported streetlight issue (pending admin review)'
       END
       ```

#### 3.8 Indexes

```sql
-- Foreign key indexes (Postgres does not auto-index FKs)
CREATE INDEX complaints_reporter_id_idx ON public.complaints (reporter_id);
CREATE INDEX complaints_assigned_team_id_idx ON public.complaints (assigned_team_id);
CREATE INDEX complaints_human_reviewed_by_idx ON public.complaints (human_reviewed_by);
CREATE INDEX complaints_potential_duplicate_of_idx ON public.complaints (potential_duplicate_of);
CREATE INDEX complaint_status_history_complaint_id_idx ON public.complaint_status_history (complaint_id, created_at DESC);
CREATE INDEX complaint_status_history_changed_by_idx ON public.complaint_status_history (changed_by);
CREATE INDEX complaint_internal_notes_complaint_id_idx ON public.complaint_internal_notes (complaint_id, created_at DESC);
CREATE INDEX complaint_internal_notes_author_id_idx ON public.complaint_internal_notes (author_id);

-- Query, spatial bounding-box, and RLS indexes
CREATE INDEX complaints_lat_lng_idx ON public.complaints (latitude, longitude);
CREATE INDEX complaints_status_category_idx ON public.complaints (status, category);
CREATE INDEX complaints_active_priority_idx
  ON public.complaints (priority_score DESC, created_at DESC)
  WHERE status IN ('submitted', 'triaged', 'in_progress');
CREATE INDEX public_feed_lat_lng_idx ON public.public_complaint_feed (approx_latitude, approx_longitude);
CREATE INDEX public_feed_status_category_idx ON public.public_complaint_feed (status, category);
CREATE INDEX public_feed_priority_created_idx ON public.public_complaint_feed (priority_score DESC, created_at DESC);
CREATE INDEX profiles_role_idx ON public.profiles (role);
```

---

## 4. Authentication & Authorisation Approach

### Roles

1. **Anonymous Visitor (`anon`):**
   - Can browse the public Pune map (`/`), view approximate complaint locations (`approx_latitude`/`approx_longitude`, 3 decimal places) and public progress via `public.public_complaint_feed`, and generate 900-second signed URLs **strictly for consented, non-rejected public photos** (`photo_public_consent = true AND status <> 'rejected'`).
   - Cannot read `public.complaints` (including exact coordinates, `address_label`, and raw `description`), `public.complaint_status_history` (`changed_by`), `public.complaint_internal_notes`, `public.maintenance_teams`, or unconsented/rejected photos; cannot submit complaints or access admin routes.
2. **Authenticated Citizen (`authenticated`, `profiles.role = 'citizen'`):**
   - Signs up / signs in via Supabase Auth (Email + Password) at `/login`.
   - Can upload EXIF-stripped photos to their own Storage folder (`<auth.uid()>/<uuid>.jpg`), submit complaints with citizen-owned fields only, view their own `"My Reports"` rows (`reporter_id = auth.uid()`), withdraw photo public consent (`photo_public_consent: true → false`) on their own complaints, and see status updates.
   - Cannot read other citizens' raw `complaints` rows or `reporter_id`, cannot update any complaint column other than `photo_public_consent: true → false`, cannot forge `complaint_status_history`, and cannot set or modify `priority_score`, `priority_breakdown`, `ai_*`, `human_reviewed_*`, `assigned_team_id`, `status`, or `duplicate_review_status`.
3. **Administrator (`authenticated`, `profiles.role = 'admin'`):**
   - Signs in via `/admin/login` using standard Supabase Auth.
   - Admin status is **never** selectable during client signup; it is granted out-of-band in the Supabase SQL Editor during setup (`UPDATE public.profiles SET role = 'admin' WHERE id = '<user-uuid>';`).
   - Can read all `complaints`, `complaint_internal_notes`, and `maintenance_teams`, update complaint status, assign maintenance teams, override AI category/severity, mark human review complete, and disposition duplicate flags.

### Route & Enforcement Separation

- **Frontend Routing (`ProtectedRoute.tsx`):** Checks `useAuth()` session and `profile.role === 'admin'` to guard `/admin/*` views and redirect unauthenticated users cleanly.
- **Database Enforcement (RLS):** Frontend guards are UX only; PostgreSQL RLS enforces all permissions on every table and Storage bucket so forged API requests from a citizen JWT are rejected at the database layer.

---

## 5. API & Service Design

CivicLens avoids a custom REST server by combining **typed `supabase-js` service modules** with **one Edge Function**:

### 5.1 Client Service Layer (`src/services/`)

| Module | Operations | Backing Resource |
| --- | --- | --- |
| `complaintsService.ts` | `listPublicFeed(filters)`, `getPublicByTrackingCode(code)`, `findNearbyCandidates(lat, lng, category)` (reads `public_complaint_feed`); `listMyComplaints(userId)`, `getMyComplaintDetail(id)`, `createComplaint(citizenFields)` (writes only citizen-allowed columns to `complaints`), `withdrawPhotoConsent(id)` (updates `photo_public_consent: false` only); `listAdminQueue(filters)`, `listAdminReviewQueue()` (`needs_human_review = true OR ai_status IN ('pending', 'fallback_manual', 'failed')`), `adminUpdateComplaint(id, patch)` (calls `admin_update_complaint` RPC) | `public.public_complaint_feed`, `public.complaints`, `public.complaint_status_history`, `public.complaint_internal_notes`, `public.admin_update_complaint` |
| `teamsService.ts` | `listActiveTeams()` (admin-only) | `public.maintenance_teams` |
| `storageService.ts` | `stripExifAndResize(file)` (canvas re-encode), `uploadComplaintPhoto(blob, userId)`, `getSignedPhotoUrl(path)` | Private Storage bucket `complaint-photos` |

### 5.2 Edge Function: `POST /functions/v1/classify-complaint`

- **Caller:** Authenticated citizen browser session right after `createComplaint()` persists the row (`supabase.functions.invoke('classify-complaint', { body: { complaintId } })`).
- **Request Payload:**
  ```json
  {
    "complaintId": "uuid-of-newly-inserted-complaint"
  }
  ```
- **Server-Side Verification & Trusted Write:**
  1. Extracts `Authorization: Bearer <jwt>` and calls `supabaseUserClient.auth.getUser()` to confirm a valid authenticated user.
  2. Uses `SUPABASE_SERVICE_ROLE_KEY` inside the Edge Function to fetch the complaint row (`id = complaintId`) and verifies `complaint.reporter_id === user.id` and `complaint.ai_status === 'pending'` (prevents unauthorized calls or overwriting already-reviewed records).
  3. Downloads the citizen's uploaded photo (if present) directly from the private `complaint-photos` Storage bucket using `service_role`.
  4. Calls Gemini API (`generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent`) using server-side `GEMINI_API_KEY` with an 8-second `AbortController` timeout.
  5. Writes ONLY AI fields (`ai_predicted_category`, `ai_confidence`, `ai_severity`, `ai_summary`, `ai_status`, `needs_human_review`, and initial `severity_rating` when not yet human-reviewed) back to `public.complaints` via `service_role`—triggering automatic `priority_score` recalculation and `public_complaint_feed` sync. It sets `needs_human_review = false` **only** when `ai_status = 'completed'`, `predictedCategory !== 'uncertain'`, `confidence >= 0.70`, and `predictedCategory === complaint.category`; otherwise `needs_human_review` remains `true`.
- **Response Payload (`200 OK`):**
  ```json
  {
    "predictedCategory": "pothole",
    "confidence": 0.91,
    "severityHint": 4,
    "summary": "Deep asphalt cavity on roadway surface posing vehicle hazard.",
    "reasoning": "Visible broken pavement edge and depression matching pothole damage.",
    "aiStatus": "completed"
  }
  ```
- **Failure / Unreachable Fallback:** On Gemini timeout, rate limit (`429`), upstream error, or complete Edge Function unreachability (network/5xx/CORS error), **complaint submission still succeeds** because `createComplaint()` already persisted the row with `ai_status = 'pending'` and `needs_human_review = true`. If the Edge Function runs and catches a Gemini error, it sets `ai_status = 'fallback_manual'` and `needs_human_review = true`; if the Edge Function is completely unreachable, the browser `try/catch` catches the invocation error, keeps the saved complaint (`ai_status = 'pending'`, `needs_human_review = true`), and confirms submission to the citizen.

---

## 6. AI Classification Workflow

```mermaid
flowchart TD
    A["Citizen picks photo, description, category & Pune pin"] --> B["Client strips EXIF via canvas & uploads to private bucket"]
    B --> C["Insert citizen-owned fields into complaints (DB sets ai_status = 'pending', needs_human_review = true)"]
    C --> D["Non-blocking invoke classify-complaint Edge Function with { complaintId }"]
    D --> E{"Edge Function reachable & Gemini succeeds within 8s?"}
    E -- "No (unreachable / timeout / error)" --> F["Submission succeeds! Remains ai_status = 'pending' or 'fallback_manual', needs_human_review = true"]
    E -- "Yes" --> G["Edge Function writes ai_* fields + severity_rating via service_role"]
    G --> H{"confidence >= 0.70 AND category == citizen category AND != 'uncertain'?"}
    H -- "No" --> I["Keep needs_human_review = true"]
    H -- "Yes" --> J["Clear needs_human_review = false"]
    I --> K["Admin Triage Queue Review Filter: needs_human_review = true OR ai_status IN ('pending', 'fallback_manual', 'failed')"]
    F --> K
```

### Prompt, Fallback & Admin Review Queue Contract

- Gemini is instructed to act strictly as a civic infrastructure classifier for **three categories only** (`pothole`, `garbage`, `streetlight`, plus `uncertain` if image/text does not clearly depict any of the three).
- `ai_summary` is stored solely on `public.complaints` as an internal triage aid for the owning citizen and admins—it is **never** automatically published to `public_complaint_feed`, even after regex PII filtering. Only an explicitly admin-reviewed and approved `public_summary` replaces the generic category-based public message.
- Uses Gemini `generationConfig.responseMimeType = "application/json"` with a strict `responseSchema` enforcing types and enum values.
- **Severity Rubric (1–5) passed to Gemini:**
  - `1`: Minor / cosmetic issue with negligible disruption.
  - `2`: Localized nuisance (small litter pile, shallow crack).
  - `3`: Moderate issue impacting usability or visibility.
  - `4`: Significant hazard (deep pothole on active road, large garbage blockage, dark intersection).
  - `5`: Severe immediate public safety hazard (exposed wiring, major road collapse, hazardous waste blocking traffic/drainage).
- **Manual Fallback Guarantee:** Citizens always select a manual `category` on the form before submitting. Because `complaints` defaults to `ai_status = 'pending'` and `needs_human_review = true` on `INSERT`—and `classify-complaint` is invoked in a non-blocking `try/catch` *after* persistence—**complaint submission succeeds even if the Edge Function is completely unreachable**. Only a successful, sufficiently confident (`>= 0.70`), and category-matching classification clears `needs_human_review` to `false`.
- **Admin Triage Queue Filter:** The Admin Triage Queue's **"Needs Review / AI Fallback"** filter explicitly includes:
  ```sql
  WHERE needs_human_review = true
     OR ai_status IN ('pending', 'fallback_manual', 'failed')
  ```
  guaranteeing that unreachable Edge Function submissions (`'pending'`), manual fallbacks (`'fallback_manual'`), failed runs (`'failed'`), low-confidence predictions, and category mismatches are all surfaced for human review.

---

## 7. Duplicate Detection Algorithm

Duplicate detection runs in two complementary layers so citizens receive an early UI warning while the database remains the authoritative enforcer:

1. **Client Pre-Submit Warning (`src/lib/duplicates.ts`):** Queries `public.public_complaint_feed` within `±0.003°` (~330m around Pune's `18.52° N` latitude) using `approx_latitude` / `approx_longitude` and `@turf/distance` (plus token Jaccard similarity whenever an admin-approved `public_summary` is present) to show a non-blocking coarse notice before submission without exposing exact coordinates, `address_label`, raw unreviewed descriptions, or internal `ai_summary` text from other citizens.
2. **Authoritative Server-Side Enforcement (`private.enforce_complaint_insert_defaults()`):** Runs inside PostgreSQL on `BEFORE INSERT` against exact `public.complaints.latitude`/`longitude` and full `public.complaints.description` so duplicate detection remains spatially accurate and tamper-proof.

### Step 1: Candidate Pre-Filter
Select candidates where:
- `status != 'rejected'`
- `created_at >= now() - interval '30 days'`
- `category = newComplaint.category`
- `latitude BETWEEN (lat - 0.002) AND (lat + 0.002)` and `longitude BETWEEN (lng - 0.002) AND (lng + 0.002)`

### Step 2: Spatial Distance
Compute geodesic distance $d$ in meters (`@turf/distance` on client, spherical Haversine formula in SQL trigger).
- Category max match radius $R_{\max}$:
  - `pothole`: `100` meters
  - `garbage`: `100` meters
  - `streetlight`: `60` meters (streetlights are typically spaced 30–50m apart)
- Discard candidates with $d > R_{\max}$.
- Compute spatial proximity score:
  $$S_{\text{geo}} = 1 - \frac{d}{R_{\max}} \quad \in [0, 1]$$

### Step 3: Description Text Similarity (Token Jaccard)
Normalize both descriptions:
1. Lowercase, strip punctuation, split on whitespace.
2. Remove common stopwords (`the`, `is`, `at`, `near`, `road`, `pune`, `very`, `please`, `fix`, `and`, `in`, `on`, `a`, `an`) and tokens shorter than 3 characters.
3. Compute Jaccard similarity on token sets $A$ and $B$:
   $$S_{\text{text}} = \begin{cases} 0 & \text{if } |A \cup B| = 0 \\ \dfrac{|A \cap B|}{|A \cup B|} & \text{otherwise} \end{cases}$$

### Step 4: Combined Score & Non-Destructive Disposition
$$S_{\text{dup}} = 0.65 \cdot S_{\text{geo}} + 0.35 \cdot S_{\text{text}}$$

- **Flagging Threshold:** Flag the highest-scoring candidate if $S_{\text{dup}} \ge 0.55$, **or** if $d \le 25\text{ m}$ with matching category (handles very brief citizen descriptions).
- **Citizen UX:** Show a non-blocking banner: *"A similar issue was reported 18m away (CL-2026-0014). You can still submit this report to help confirm urgency."*
- **Database Action:** Trigger writes `potential_duplicate_of = candidate.id`, `duplicate_similarity = S_dup`, and `duplicate_review_status = 'flagged'`. **Never auto-delete.**
- **Admin Action:** Admin reviews flagged pairs side-by-side and sets `duplicate_review_status` to `'confirmed_duplicate'` or `'dismissed'`.

---

## 8. Geospatial Clustering Approach

Clustering runs deterministically in `src/lib/geo.ts` using `@turf/clusters-dbscan` and `@turf/helpers` over the currently loaded/filtered complaints:

1. **Input Conversion:**
   - **Admin Map (`AdminDashboardPage.tsx`):** Clusters exact `complaints.latitude` / `complaints.longitude` coordinates so maintenance crews see precise road-segment hotspots.
   - **Public Map (`HomePage.tsx`):** Clusters and renders approximate `public_complaint_feed.approx_latitude` / `approx_longitude` (3 decimal places, ~111m resolution) to protect reporter location privacy.
   - Map rows are converted to a GeoJSON `FeatureCollection<Point>` carrying `id`, `category`, `status`, and `priority_score` in feature properties.
2. **DBSCAN Execution:**
   ```ts
   const clustered = clustersDbscan(pointCollection, 0.15, {
     units: 'kilometers',
     minPoints: 2,
   });
   ```
   - **Epsilon (`0.15 km` = `150m`):** Groups nearby complaints along the same road segment or intersection into a single maintenance hotspot.
   - **`minPoints = 2`:** Any 2 or more complaints within 150m form a named hotspot cluster; isolated reports remain individual markers (`dbscan === 'noise'`).
3. **Cluster Aggregation:** Group features by `properties.cluster` to compute:
   - `centroid`: mean latitude/longitude of cluster members
   - `count`: total reports in cluster
   - `activeCount`: reports not yet `'resolved'` or `'rejected'`
   - `dominantCategory`: mode category within the cluster
   - `maxPriorityScore`: highest `priority_score` in the cluster
4. **Leaflet Visualization:**
   - **Individual Pins Mode:** Color-coded markers (`pothole`, `garbage`, `streetlight`) with status indicators.
   - **Hotspot Cluster Mode (Default on Admin Map, Toggleable on Public Map):** Semi-transparent Leaflet `<CircleMarker>` / `<Circle>` scaled by `count` and colored by `maxPriorityScore` tier (`Critical` / `High` / `Medium` / `Low`), opening a cluster inspection drawer listing all member complaints.

> **Why Client-Side Turf DBSCAN for MVP:** Zero PostGIS dependency, instant re-clustering when an admin filters by category or status (`O(n log n)` / sub-10ms for `< 2,000` reports), and zero extra backend queries.

---

## 9. Explainable Priority Scoring Formula

Every complaint receives a deterministic score from `0` to `100` computed by `calculatePriorityScore()` in `src/lib/priority.ts`, paired with a `priority_breakdown` JSON object displayed directly in the UI.

$$\text{PriorityScore} = \text{round}\big(S + R + A + E,\; 2\big)$$

| Component | Max Weight | Formula | Explanation |
| --- | --- | --- | --- |
| **Severity ($S$)** | **40 pts** | $\dfrac{\text{severity\_rating}}{5} \times 40$ | Uses `severity_rating` (`1`–`5`, seeded from `ai_severity` or default `3`, editable by admin). Maps `1→8`, `3→24`, `5→40`. |
| **Recurrence ($R$)** | **25 pts** | $\min(25,\; n_{\text{nearby}} \times 5)$ | $n_{\text{nearby}}$ = count of other non-rejected complaints of the same category within `150m`. Rewards persistent hotspots (`5+` nearby reports reach max `25`). |
| **Age ($A$)** | **20 pts** | $\min\!\left(20,\; \dfrac{\text{ageDays}}{14} \times 20\right)$ (or `0` if `resolved`/`rejected`) | Linearly increases for unresolved complaints up to 14 days old, preventing older reports from starving. |
| **Evidence ($E$)** | **15 pts** | $+7$ (photo attached) $+4$ (description $\ge 40$ chars) $+4$ (`ai_confidence >= 0.75` or human-verified) | Rewards verifiable, actionable reports with clear photographic and descriptive evidence. |

### Priority Tiers & Display

- **Critical (`75–100`):** Red badge — immediate dispatch recommended.
- **High (`50–74`):** Orange badge — schedule within current cycle.
- **Medium (`25–49`):** Amber badge — standard queue.
- **Low (`0–24`):** Slate badge — monitor / minor issue.

**UI Explainability Example:**  
`Score: 76 / 100 (Critical) = Severity 32/40 + Recurrence 15/25 (3 nearby) + Age 14/20 (10d open) + Evidence 15/15`

> **Server-Authoritative Recalculation Strategy:** Initial `priority_score` and `priority_breakdown` are computed and persisted **server-side inside PostgreSQL triggers** (on `INSERT`, when the Edge Function writes `ai_severity`, and on admin `UPDATE`s)—never trusted from citizen input. On the Admin Queue/Dashboard, `calculatePriorityScore()` in `src/lib/priority.ts` also evaluates live `ageDays` and current `n_nearby` against the loaded dataset so age and newly clustered reports reflect immediately without a cron worker.

---

## 10. Security Considerations & Supabase RLS

### 10.1 Key & Credential Hygiene

- `SUPABASE_SERVICE_ROLE_KEY` and `GEMINI_API_KEY` are **never** stored in `.env` with a `VITE_` prefix and are **never** imported by frontend code.
- Only `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` (or legacy `VITE_SUPABASE_ANON_KEY`) are exposed to the browser, where security is enforced by RLS.

### 10.2 PostgreSQL Row Level Security (RLS) & Privilege Design

Following Supabase security best practices:
- RLS is enabled on **all** tables in `public` (`profiles`, `maintenance_teams`, `complaints`, `complaint_status_history`, `complaint_internal_notes`, `public_complaint_feed`).
- Policies use explicit `TO anon` / `TO authenticated` clauses (never deprecated `auth.role()`).
- `auth.uid()` is wrapped in `(select auth.uid())` so Postgres evaluates it once per query instead of per row.
- Authorization checks `public.profiles.role = 'admin'`—never mutable `user_metadata` JWT claims.
- `UPDATE` policies always define both `USING` and `WITH CHECK`.
- Citizen `INSERT` on `public.complaints` is locked down at **two layers**: column-level `GRANT INSERT` (allowing only citizen-owned input columns) plus `BEFORE INSERT` trigger enforcement (`private.enforce_complaint_insert_defaults()`).

#### Column Privilege Restrictions

```sql
-- Citizens cannot update their own role on profiles
REVOKE UPDATE ON public.profiles FROM authenticated;
GRANT UPDATE (full_name, phone) ON public.profiles TO authenticated;

-- Citizens can only supply citizen-owned fields when inserting a complaint
-- (photo_public_consent is explicitly permitted here while defaulting to false)
REVOKE INSERT ON public.complaints FROM authenticated;
GRANT INSERT (
  reporter_id,
  category,
  description,
  photo_path,
  photo_public_consent,
  latitude,
  longitude,
  address_label
) ON public.complaints TO authenticated;

-- Citizens may ONLY withdraw public photo consent (true -> false) on their own complaints;
-- they cannot update any other column on public.complaints.
-- Admin complaint triage updates run exclusively via public.admin_update_complaint(...)
-- (whitelisted typed parameters, role = 'admin' verified, REVOKE ALL FROM PUBLIC, anon).
REVOKE UPDATE ON public.complaints FROM authenticated;
GRANT UPDATE (photo_public_consent) ON public.complaints TO authenticated;

-- Citizens and admins never write history or the public feed directly (trigger-only)
REVOKE INSERT, UPDATE, DELETE ON public.complaint_status_history FROM anon, authenticated;
REVOKE INSERT, UPDATE, DELETE ON public.public_complaint_feed FROM anon, authenticated;
```

#### Policy Summary

| Table | Operation | Target Role | Policy Rule |
| --- | --- | --- | --- |
| `profiles` | `SELECT` | `authenticated` | `(select auth.uid()) = id` (users read only their own profile; prevents recursion and PII scraping) |
| `profiles` | `UPDATE` | `authenticated` | `(select auth.uid()) = id` (paired with column grant restricting updates to `full_name`, `phone`) |
| `maintenance_teams` | `SELECT` | `authenticated` | Admin only: `EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')` (hides internal `contact_email` from public/citizens) |
| `complaints` | `SELECT` | `authenticated` | Owner (`(select auth.uid()) = reporter_id`) **or** Admin (`EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')`). **No `anon` SELECT policy.** |
| `complaints` | `INSERT` | `authenticated` | `WITH CHECK ((select auth.uid()) = reporter_id)` (paired with column-level `INSERT` grant + `BEFORE INSERT` trigger defaults) |
| `complaints` | `UPDATE` | `authenticated` | Owner-only consent withdrawal: `USING ((select auth.uid()) = reporter_id AND photo_public_consent = true)` and `WITH CHECK ((select auth.uid()) = reporter_id AND photo_public_consent = false)` (paired with column-level `GRANT UPDATE (photo_public_consent)` so citizens cannot update any other field; admin triage updates run through `public.admin_update_complaint(...)`) |
| `complaints` | `DELETE` | — | **No DELETE policy** (complaints are audit records and potential duplicates are never deleted) |
| `complaint_status_history` | `SELECT` | `authenticated` | Complaint owner (`EXISTS (SELECT 1 FROM public.complaints c WHERE c.id = complaint_id AND c.reporter_id = (select auth.uid()))`) **or** Admin (`EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')`). **No client `INSERT`/`UPDATE`/`DELETE` policies.** |
| `complaint_internal_notes` | `SELECT`, `INSERT` | `authenticated` | Admin only (`EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')`) |
| `public_complaint_feed` | `SELECT` | `anon`, `authenticated` | `USING (true)` (contains strictly non-PII public map/tracking fields with 3-decimal-place approximate coordinates and no `address_label`) |

### 10.3 Image & Location Privacy, Consent & Metadata

- **Citizen Reporting Form Location & Photo Disclosures:**
  - **Approximate Public Location Notice:** The location picker in `ComplaintForm.tsx` displays a clear notice: *"Your exact map pin and landmark label are kept private for maintenance dispatch and duplicate checks. Only an approximate location (~100m radius) is shown on the public map."*
  - **Explicit Public Photo Consent & Withdrawal:** `complaints.photo_public_consent` defaults to `false` (unchecked) and is explicitly included in the citizen column-level `INSERT` grant. The submission form includes an opt-in checkbox: *"Allow this photo to be shown on the public civic map (confirm no faces, license plates, or private property are visible)."* On `"My Reports"` / `ComplaintDetailPage.tsx`, owners can withdraw consent at any time (`photo_public_consent: true → false` via `withdrawPhotoConsent()`), which immediately invokes `private.record_history_and_sync_feed()` to clear `public_complaint_feed.public_photo_path = NULL`.
- **Private Bucket (`public = false`):** The `complaint-photos` bucket is **private** (`public = false`, `file_size_limit = 5242880` [5 MB], `allowed_mime_types = ['image/jpeg', 'image/png', 'image/webp']`) so raw complaint images cannot be scraped or hotlinked via static public URLs.
- **Upload Path Convention:** `<auth.uid()>/<uuid>.jpg` (unique UUIDs avoid file overwrite/upsert needs).
- **Visibility When Consent Is False or Complaint Rejected:** If `photo_public_consent = false` or `status = 'rejected'`, the photo is visible **only** to the submitting citizen, admins, and the `classify-complaint` Edge Function (`service_role`).
- **Anonymous Photo Access Policy Decision:**
  - **Unauthenticated (`anon`) visitors CAN generate 900-second signed URLs strictly for consented, non-rejected public complaint photos** (`photo_public_consent = true AND status <> 'rejected'`) displayed on the public Pune map. Unconsented (`photo_public_consent = false`) and `'rejected'` complaint photos cannot be signed or viewed by `anon` visitors or other citizens.
- **Signed URL Generation, Consent/Status Verification & Expiration Handling:**
  - **PostgreSQL triggers never generate Storage signed URLs.** `private.record_history_and_sync_feed()` only writes the relative object path to `public.public_complaint_feed.public_photo_path` when `photo_public_consent = true AND status <> 'rejected'`, and sets `public_photo_path = NULL` otherwise.
  - **Generating Component:** `src/services/storageService.ts` (`getSignedPhotoUrl(path)` / `getSignedPhotoUrls(paths)`) generates short-lived signed URLs (`supabase.storage.from('complaint-photos').createSignedUrl(path, 900)`, 900-second / 15-minute TTL) on demand when a map popup (`PuneMap.tsx`), detail page (`ComplaintDetailPage.tsx`), or admin triage card (`AdminQueuePage.tsx` / `TriageModal.tsx`) renders an image, and only when `path` is non-null.
  - **Consistent Two-Layer Enforcement:**
    1. *Feed projection gate:* `public.public_complaint_feed.public_photo_path` is `NULL` unless `photo_public_consent = true AND status <> 'rejected'`.
    2. *Storage RLS gate:* `storage.objects` `SELECT` RLS for `anon` (and non-owner, non-admin `authenticated` users) checks `bucket_id = 'complaint-photos' AND EXISTS (SELECT 1 FROM public.public_complaint_feed f WHERE f.public_photo_path = name AND f.status <> 'rejected')`. Even if someone guesses an unconsented or rejected object path, `createSignedUrl()` is rejected (`400`/`403`).
  - **900-Second Bearer URL Limitation & Revocation Gap:**
    - Signed URLs are never stored in the database; the UI caches them for up to 12 minutes and refreshes once on `<img>` `onError` if expired.
    - **Bearer limitation:** Any URL issued by `createSignedUrl(path, 900)` acts as an unauthenticated bearer credential valid for up to 900 seconds (15 minutes). If a citizen withdraws consent (`photo_public_consent` becomes `false`) or an admin marks the complaint `'rejected'`, `public_complaint_feed.public_photo_path` is immediately cleared to `NULL` (blocking all *new* signed URL requests and refreshes), **but Supabase Storage cannot immediately revoke or invalidate previously issued signed URLs** until their 900-second TTL expires.
- **Image Metadata (EXIF / GPS / Device) Stripping:**
  - Smartphone photos often embed EXIF GPS coordinates (which could reveal a citizen's home or exact location even if they adjusted the map pin), timestamps, and device identifiers.
  - Before upload, `stripExifAndResize()` draws the image onto an HTML5 `<canvas>` (max `1024px` edge) and exports a fresh JPEG/WebP blob (`canvas.toBlob()`), **stripping all EXIF, IPTC, and XMP metadata client-side** prior to Storage upload.
- **Storage RLS (`storage.objects`):**
  - `INSERT` (`TO authenticated`): `bucket_id = 'complaint-photos' AND (storage.foldername(name))[1] = (select auth.uid())::text`
  - `SELECT` (`TO authenticated`): Uploader (`(storage.foldername(name))[1] = (select auth.uid())::text`), **or** Admin (`EXISTS (SELECT 1 FROM public.profiles p WHERE p.id = (select auth.uid()) AND p.role = 'admin')`), **or** consented non-rejected public feed entry (`EXISTS (SELECT 1 FROM public.public_complaint_feed f WHERE f.public_photo_path = name AND f.status <> 'rejected')`).
  - `SELECT` (`TO anon`): Strictly limited to consented, non-rejected public photos (`bucket_id = 'complaint-photos' AND EXISTS (SELECT 1 FROM public.public_complaint_feed f WHERE f.public_photo_path = name AND f.status <> 'rejected')`), enabling `createSignedUrl` only for consented, non-rejected public photos.

### 10.4 Application & Input Security

- **XSS Prevention:** React escapes all rendered strings by default; Leaflet popups must use `react-leaflet` `<Popup>` JSX or `textContent`, never raw HTML string concatenation with user descriptions.
- **Database Verification:** Run `supabase db advisors` (or Supabase Dashboard Security Advisor) before demo deployment to verify zero unindexed FKs, zero exposed views, and zero missing RLS policies.

---

## 11. Environment Variables Required

### Frontend (`.env` — safe for Vite browser bundle)

```ini
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<your-supabase-publishable-or-anon-key>
VITE_DEFAULT_LAT=18.5204
VITE_DEFAULT_LNG=73.8567
```

### Edge Function Secrets (`supabase secrets set ...` — never committed, never prefixed with `VITE_`)

```ini
GEMINI_API_KEY=<your-google-ai-studio-gemini-key>
GEMINI_MODEL=gemini-2.5-flash
```

*(Supabase automatically provides `SUPABASE_URL` and `SUPABASE_ANON_KEY` inside the Edge Function runtime for verifying caller JWTs.)*

---

## 12. Four-Day Feasibility & Implementation Sequence

### Scope Discipline: Essential MVP Core vs. Optional Enhancements

To guarantee a working end-to-end demonstration within four days by one developer, features are strictly split into **Essential MVP Core** (must be done before the first E2E demo) and **Optional / Simplifiable Scope** (implement on Day 4 only if core is green):

| Essential MVP Core (Required for First E2E Demo) | Simplifiable / Postponable Without Losing Core Value |
| --- | --- |
| Citizen & Admin Auth via Supabase Auth + `profiles.role` RLS | Unauthenticated guest tracking-code lookup page (signed-in `"My Reports"` covers citizen tracking first) |
| Complaint form: EXIF-stripped photo upload (private bucket + consent), description, category, Pune click-to-pin/GPS | Automated reverse geocoding (use optional manual landmark text field instead of Nominatim API) |
| `classify-complaint` Edge Function with Gemini structured JSON + manual fallback | Batch "assign entire cluster" button (cluster popup listing complaints + individual triage is sufficient) |
| Server-enforced duplicate detection (`BEFORE INSERT` trigger) + non-destructive admin review | Multi-chart time-series & SLA resolution analytics (2 live Recharts charts—Category & Status—fulfill DB analytics) |
| Public Pune map (`public_complaint_feed`), Turf DBSCAN clustering (`150m`), & Explainable Priority Score (`0–100`) | Real-time WebSocket subscriptions (`supabase.channel`), email/SMS notifications, and multi-photo galleries |
| Admin Triage Queue: status workflow, team assignment, AI override, and trigger-written `complaint_status_history` | Internal-only comment thread UI (`complaint_internal_notes` schema can exist while UI ships in Day 4 polish) |

### Day-by-Day Build Sequence

```mermaid
flowchart LR
    D1["Day 1: Schema, Triggers, Private Storage, RLS & Auth Shell"] --> D2["Day 2: Citizen Form, EXIF Strip, AI Edge Function & Feed"]
    D2 --> D3["Day 3: Admin Map, DBSCAN Clusters, Priority Queue & Triage (First E2E Demo)"]
    D3 --> D4["Day 4: Live Recharts Analytics, Demo Fixtures, Security Audit & Deploy"]
```

### Day 1 — Foundation, Database, Triggers, Private Storage & Auth Shell
- **Tasks:**
  1. Initialize Vite + React + TypeScript + Tailwind CSS + `react-router-dom` + `leaflet` / `react-leaflet` + `@supabase/supabase-js`.
  2. Create Supabase project; apply `0001_initial_schema.sql` (`profiles`, `maintenance_teams`, `complaints`, `complaint_status_history`, `complaint_internal_notes`, `public_complaint_feed`, `private` triggers, column privileges, RLS, and private `complaint-photos` bucket).
  3. Create `.env`, `src/lib/supabase.ts`, `src/types/`, and `src/hooks/useAuth.tsx`.
  4. Build Citizen & Admin layouts, `/login`, `/admin/login`, and `ProtectedRoute`.
  5. Manually promote one test account to `role = 'admin'` in SQL Editor and seed 3–4 generic demo maintenance teams.
- **Dependencies:** Supabase project credentials must be active before testing auth.
- **End-of-Day Milestone:** Citizen can sign up/sign in; Admin can access `/admin` while citizen is blocked from `/admin`.

### Day 2 — Citizen Reporting Flow, EXIF Stripping, AI Proxy & Duplicate Check
- **Tasks:**
  1. Implement `supabase/functions/classify-complaint/index.ts`, set `GEMINI_API_KEY` secret, and deploy Edge Function.
  2. Implement `stripExifAndResize()` in `src/services/storageService.ts` + signed URL helper, and `src/lib/ai.ts` (post-insert invoke + fallback handling).
  3. Implement `src/lib/duplicates.ts` (client pre-submit warning over `public_complaint_feed` matching the server trigger rules).
  4. Build `LocationPickerMap.tsx` (Pune-centered click-to-pin + GPS button) and `ComplaintForm.tsx` (including `photo_public_consent` checkbox, non-blocking `classify-complaint` invocation, and clear approximate public location disclosure).
  5. Build `HomePage.tsx` (public Pune map reading approximate coordinates from `public_complaint_feed`), `TrackComplaintsPage.tsx` (`"My Reports"`), and `ComplaintDetailPage.tsx` with `StatusTimeline.tsx` and owner consent withdrawal (`photo_public_consent: true → false`).
- **Dependencies:** Day 1 private Storage bucket, column-restricted `complaints` `INSERT`/`UPDATE` + triggers, and deployed Edge Function.
- **End-of-Day Milestone:** Citizen submits a real complaint with EXIF-stripped photo + coordinates (succeeding even if Edge Function is unreachable), receives server-written AI classification or stays flagged for review, sees duplicate warning if near an existing report, and can withdraw photo consent from `/track`.

### Day 3 — Admin Map, Clustering, Priority Queue & Triage (First End-to-End Demo Checkpoint)
- **Tasks:**
  1. Implement `src/lib/priority.ts` (matching server 40/25/20/15 formula for live age/recurrence display) and `src/lib/geo.ts` (`@turf/clusters-dbscan` at `150m`, `minPoints: 2`).
  2. Build `AdminDashboardPage.tsx` with Leaflet Hotspot Cluster Layer toggle (exact coordinates) and top urgent complaints.
  3. Build `AdminQueuePage.tsx` sorted by `priority_score` descending with `PriorityBadge.tsx` breakdown popover and **"Needs Review / AI Fallback"** filter (`needs_human_review = true OR ai_status IN ('pending', 'fallback_manual', 'failed')`).
  4. Build `TriageModal.tsx` and `DuplicateReviewCard.tsx`: status transitions + team assignment + `status_update_note` + approved `public_summary` via `admin_update_complaint(...)` RPC (triggers write `complaint_status_history` & sync `public_complaint_feed`), AI human review/override, and duplicate disposition.
- **Dependencies:** Real complaints from Day 2 and seeded `maintenance_teams`.
- **End-of-Day Milestone (First Complete E2E Demo):** Full loop works end-to-end—citizen submits → AI/duplicate triggers run → admin sees hotspot cluster & priority breakdown, assigns a crew, and posts a status update visible to the citizen.

### Day 4 — Live Analytics, Optional Enhancements, Security Verification & Deployment
- **Tasks:**
  1. Implement `src/lib/analytics.ts` and `AdminAnalyticsPage.tsx` using Recharts (Complaints by Category + Complaints by Status required; Daily Volume & Average Resolution Time if time permits—100% computed from DB rows).
  2. Add optional stretch items only if core is stable (e.g., unauthenticated `/track` tracking-code search over `public_complaint_feed`, internal admin notes UI).
  3. Create a clearly labeled `supabase/seed.sql` synthetic Pune demo dataset (15–20 test reports across Shivajinagar, Kothrud, Baner, and Hadapsar forming 2–3 clusters + duplicate pairs, never claiming municipal records).
  4. Run security & negative tests: verify `anon` cannot `SELECT` `public.complaints`, verify citizen JWT cannot insert `priority_score: 100` or insert into `complaint_status_history` directly, verify unconsented photos fail signed URL access for `anon`, verify `GEMINI_API_KEY` is absent from `dist/`, and run `supabase db advisors`.
  5. Deploy Vite production build (Vercel/Netlify) and verify end-to-end flows on mobile + desktop viewports.
- **Dependencies:** Days 1–3 complete.
- **End-of-Day Milestone:** Deployable, security-verified MVP ready for hackathon demonstration.

---

## 13. Risks, Technical Limitations & Fallback Approaches

| Risk / Limitation | Impact | Mitigation / Fallback |
| --- | --- | --- |
| **Gemini API latency, quota exhaustion, or network error** | Submission could stall or fail | 8-second `AbortController` timeout in Edge Function; automatic switch to `ai_status = 'fallback_manual'` + `needs_human_review = true`, allowing submission with citizen's manual category. |
| **Supabase Edge Function CLI/deploy issue during hackathon** | AI endpoint unreachable | Keep Edge Function code modular so it can alternatively be dropped into a single Vercel Serverless Function (`api/classify.ts`) with zero change to the frontend response contract. |
| **Browser Geolocation denied or inaccurate indoors** | Missing/wrong coordinates | Always provide interactive click-to-pin on the Pune Leaflet map plus an optional landmark text input; clamp/warn if coordinates fall far outside Pune bounds. |
| **Duplicate text misses local phrasing (e.g., `"khadda"` vs `"pothole"`)** | Lower text similarity score | Weight spatial proximity higher (`0.65`) than text (`0.35`) and auto-flag same-category reports within `25m` regardless of description wording; human admin confirms or dismisses. |
| **Client-side DBSCAN scaling** | Slow browser rendering above ~5,000 points | MVP expects `< 2,000` rows; post-hackathon migration path is moving clustering to a PostGIS `ST_ClusterDBSCAN` query or paginated viewport bounding-box fetch. |
| **Supabase email confirmation blocking quick demo signups** | Testers stuck waiting for emails | Disable `"Confirm email"` in Supabase Auth settings for hackathon testing (re-enable for production). |
| **OpenStreetMap tile rate limits on shared venue Wi-Fi** | Slow map tiles | Include required OSM attribution, restrict extreme rapid zoom/pan fetches, and use standard tile URL without bulk scraping. |

---

## 14. Precise MVP Acceptance Checklist

### Citizen Flow
- [ ] Citizen can register/sign in at `/login` and sign out cleanly.
- [ ] Authenticated citizen can submit a complaint at `/report` with EXIF-stripped photograph, description (10–2000 chars), category (`pothole` | `garbage` | `streetlight`), explicit `photo_public_consent` toggle (default `false`), Pune map coordinates (via GPS or map click), and visible approximate public location disclosure.
- [ ] Submitted complaint persists in PostgreSQL (`complaints`) with server-enforced defaults (`needs_human_review = true`, `ai_status = 'pending'`) and trigger-generated initial `complaint_status_history` + `public_complaint_feed` projection; photo persists in private Storage (`complaint-photos`).
- [ ] Public map on `/` reads exclusively from `public_complaint_feed`, displaying 3-decimal-place approximate coordinates (`approx_latitude`/`approx_longitude`), no `address_label`, generic category messages before admin approval (never raw `complaints.description` or `ai_summary`), explicitly admin-approved `public_summary` only after review, no `reporter_id`, no internal notes, and 900-second signed URLs (`storageService.ts`) strictly for consented, non-rejected photos.
- [ ] Citizen can track their submitted reports at `/track` (seeing their full original `description`, exact coordinates, and trigger-recorded status updates/notes) and can withdraw photo consent (`photo_public_consent: true → false`), immediately clearing `public_complaint_feed.public_photo_path` (while respecting the 900-second bearer URL limitation for previously issued URLs) without being permitted to update any other complaint column.

### AI & Duplicate Intelligence
- [ ] `classify-complaint` Edge Function executes server-side using `GEMINI_API_KEY` (key is absent from `vite build` output), downloads private Storage photos via `service_role`, and clears `needs_human_review` to `false` only when `ai_status = 'completed'`, `ai_confidence >= 0.70`, and `ai_predicted_category = category`.
- [ ] AI returns predicted category, confidence (`0–1`), severity hint (`1–5`), and short reasoning.
- [ ] Disabling `GEMINI_API_KEY` or making the `classify-complaint` Edge Function completely unreachable still allows end-to-end complaint submission (`ai_status` in `'pending'`/`'fallback_manual'`, `needs_human_review = true`).
- [ ] Admin Triage Queue's Needs Review filter surfaces all records matching `needs_human_review = true OR ai_status IN ('pending', 'fallback_manual', 'failed')`.
- [ ] Submitting a same-category complaint within duplicate radius (`100m` pothole/garbage, `60m` streetlight) flags `potential_duplicate_of` and `duplicate_similarity` in the `BEFORE INSERT` trigger using exact `complaints` coordinates without deleting either record.

### Geospatial Clustering, Priority & Admin Triage
- [ ] Turf.js DBSCAN groups nearby complaints (`<= 150m`, `minPoints >= 2`) into toggleable map hotspot clusters (exact coordinates on Admin map, approximate coordinates on Public map) showing count, dominant category, and max priority.
- [ ] Priority score (`0–100`) is computed server-side from Severity (`40`), Recurrence (`25`), Age (`20`), and Evidence (`15`), and the exact breakdown is visible in the UI.
- [ ] Unauthenticated users and citizen accounts are redirected from `/admin/*` and blocked by PostgreSQL RLS/column privileges and `admin_update_complaint(...)` authorization (`42501`) from modifying `priority_score`, `ai_*`, `assigned_team_id`, `status`, `public_summary`, `profiles.role`, `complaint_status_history`, or setting `photo_public_consent` from `false` to `true`.
- [ ] `public.admin_update_complaint(...)` rejects unknown/unwhitelisted fields, validates status transitions, active team IDs, severity/summary/note bounds, and duplicate dispositions, preserves `reporter_id`/`description`/exact coordinates/`photo_path`/`photo_public_consent`, enforces the `human_reviewed_at` gate for `public_summary`, and fires existing `BEFORE`/`AFTER UPDATE` triggers (`complaint_status_history`, `public_complaint_feed`, `priority_score`, `resolved_at`).
- [ ] Admin can review/override AI classification, confirm or dismiss duplicate flags, assign an active maintenance team, and change status (`submitted` → `triaged` → `in_progress` → `resolved` / `rejected`) via `public.admin_update_complaint(...)` with an atomic, trigger-recorded citizen-visible note.

### Analytics & Deployment
- [ ] Admin analytics charts (Recharts) update immediately when a new complaint is submitted or resolved (zero hardcoded numbers).
- [ ] `supabase db advisors` reports no critical RLS, `security_definer_view`, or unindexed foreign-key issues.
- [ ] Application builds cleanly (`npm run build`) and runs end-to-end on its deployed URL.
