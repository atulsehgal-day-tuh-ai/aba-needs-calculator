---
name: Role-based demo + claims
overview: Build a Next.js full-stack demo with mock login UX, strict separation of insurer configs from Behavior Analyst, insurer-specific admin policy publishing, claim lifecycle tracking (initial estimate vs final decision), artifacts (metadata + file uploads stored as SQLite BLOBs), and PDF report export with policy citations.
todos:
  - id: scaffold-nextjs
    content: Scaffold Next.js (TS) app with Tailwind and App Router; add basic layouts and routing skeleton per role.
    status: pending
  - id: mock-auth
    content: "Implement mock login UX: role selection auto-fills username/password from JSON; session cookie; server-side API guards so BA cannot access insurer configs."
    status: pending
    dependencies:
      - scaffold-nextjs
  - id: sqlite-schema-seed
    content: Implement SQLite schema and seed dummy data (users, insurers, clinics, vanilla questions, policy clauses, default configs/rules).
    status: pending
    dependencies:
      - mock-auth
  - id: calc-engine
    content: Build vanilla calculator and insurer overlay (weights/thresholds/question enablement) + decision rules returning clause citations and rationale payloads.
    status: pending
    dependencies:
      - sqlite-schema-seed
  - id: admin-policy-ui
    content: Admin UI to edit insurer config and publish it only for that insurer; save/load via guarded API.
    status: pending
    dependencies:
      - calc-engine
  - id: claims-and-artifacts
    content: "Behavior Analyst flow: create claim, store vanilla assessment, add artifacts (metadata + file uploads stored as SQLite BLOBs), claim detail view."
    status: pending
    dependencies:
      - calc-engine
  - id: insurer-review-report
    content: "Insurance Provider flow: claim inbox, review claim with insurer config, save final assessment, generate report with citations, print-to-PDF export."
    status: pending
    dependencies:
      - claims-and-artifacts
      - admin-policy-ui
---

# Quick demo plan: roles, insurer privacy, claims, artifacts

## What we’ll build (demo)
A **Next.js full-stack** demo app (App Router, TypeScript) with **3 roles** and a claim lifecycle:
- **Admin (Insurance employee)**: customizes an insurer’s calculator config and **publishes only to that insurer**.
- **Insurance Provider (Insurance employee)**: completes/overrides scoring for a claim using insurer config, generates a **PDF-exportable report** with **policy clause citations** supporting approve/deny.
- **Behavior Analyst (Clinic employee)**: uses **vanilla calculator only** (never sees insurer criteria) to estimate likely outcome and submit a claim.

## Key privacy rule
- **Behavior Analyst must never access insurer-specific configs**.
- Even in demo mode, enforce this with **server-side endpoint guards** and distinct API routes:
  - BA routes only read vanilla data.
  - Insurer/Admin routes can read insurer configs.

## Mock login UX (as you requested)
- Create a dummy user list in JSON (username/password/role/tenant label).
- UI flow:
  - Role picker → login form
  - Selecting a role **auto-fills** username/password from JSON (but user still “logs in”)
  - A lightweight session cookie (or signed token) stores role/tenant for routing guards.

## Claim lifecycle we’ll track (for future ML training)
We’ll model a single claim flowing through two perspectives:
1) **Behavior Analyst** creates claim:
- claim content (answers + optional narrative)
- initial estimated outcome from vanilla calculator
- artifacts (metadata + file uploads)

2) **Insurance Provider** reviews same claim:
- runs insurer-specific calculator config
- final decision (approve/deny/needs-more-info) + rationale
- report generation with clause citations
- final artifacts/attachments

## Database (SQLite)
### Core tables
- `users` (seeded dummy users; for demo only)
- `insurers`
- `clinics`
- `policy_clauses` (dummy clause library)
- `policy_configs` (per insurer): enabled questions, weights, thresholds
- `decision_rules` (per insurer): rule definitions referencing clause IDs
- `claims`:
  - `clinic_id`, `insurer_id`
  - `status` (draft/submitted/reviewed/closed)
  - `created_by_user_id`
  - `created_at`, `updated_at`
- `claim_assessments`:
  - `claim_id`
  - `assessment_type` (vanilla_estimate | insurer_review)
  - `answers_json`
  - `score_json` (domain + total)
  - `decision` (estimated vs final)
  - `rationale_json` (top drivers + rule hits)
  - `citations_json` (clause IDs)
  - `created_by_user_id`, timestamps
- `claim_artifacts`:
  - `claim_id`
  - `kind` (note/checklist/link/file)
  - `metadata_json`
  - for files: `filename`, `mime_type`, `size_bytes`, `content_blob` (BLOB)

## Dummy data to seed
- Vanilla question bank: 10–20 questions across domains (communication, safety, adaptive, social)
- 5–10 policy clauses
- 3–6 insurer decision rules mapping score bands/flags → decision and citing clauses
- 1 insurer config derived from vanilla but with modified thresholds/weights to demonstrate differences
- 1 clinic and a few dummy users per role

## API endpoints (guarded by role)
### Auth/session (demo)
- `POST /api/auth/login` (validates against seeded JSON/DB, sets session)
- `POST /api/auth/logout`
- `GET /api/auth/me`

### Vanilla (Behavior Analyst)
- `GET /api/vanilla/questions`
- `POST /api/vanilla/calculate`
- `POST /api/claims` (create claim with vanilla assessment)
- `POST /api/claims/:id/artifacts` (add metadata + upload file)
- `GET /api/claims/:id` (BA sees their claim + vanilla assessment + their artifacts)

### Insurer/Admin
- `GET /api/insurers`
- `GET /api/policy/:insurerId` (Admin/Insurance only)
- `PUT /api/policy/:insurerId` (Admin only)
- `POST /api/claims/:id/review` (Insurance Provider runs insurer calc + saves final assessment)
- `GET /api/claims/:id/report` (Insurance Provider gets report payload)

## PDF export
- Build a print-optimized report page and export via `window.print()`.
- Report includes:
  - claim identifiers + timestamps
  - vanilla estimate (for comparison)
  - insurer final decision + score breakdown
  - clause citations and “supporting points” bullets
  - artifacts list (and file names)

## UI pages (minimum viable)
- `app/page.tsx`: role select → login
- `app/login`: login form auto-filled based on selected role
- `app/analyst/*`: create claim, answer vanilla questionnaire, view estimate, upload artifacts
- `app/insurance/*`: claim inbox, review claim, run insurer calc, generate report/PDF
- `app/admin/*`: policy editor (question toggles, weights, thresholds, rule↔clause mapping)

## Mermaid: claim data flow
```mermaid
sequenceDiagram
  participant BA as BehaviorAnalyst
  participant UI as WebUI
  participant API as API
  participant DB as SQLite
  participant IP as InsuranceProvider

  BA->>UI: SelectRoleAndLogin
  UI->>API: POST /auth/login
  BA->>UI: FillVanillaQuestionnaire
  UI->>API: POST /vanilla/calculate
  UI->>API: POST /claims (vanilla_assessment)
  API->>DB: InsertClaim+Assessment
  BA->>UI: UploadArtifacts
  UI->>API: POST /claims/:id/artifacts
  API->>DB: InsertArtifacts

  IP->>UI: LoginAndOpenClaim
  UI->>API: GET /claims/:id
  UI->>API: POST /claims/:id/review
  API->>DB: ReadInsurerPolicyConfig
  API->>DB: InsertInsurerAssessment
  UI->>API: GET /claims/:id/report
  IP->>UI: PrintToPDF
```

## Implementation todos
- **scaffold-nextjs**: Next.js + Tailwind + App Router; base layout + navigation.
- **mock-auth**: Role picker + auto-filled login; session cookie + API guards.
- **sqlite-schema-seed**: Add SQLite schema + seeds (users, insurer, clinic, vanilla questions, clauses, default policies).
- **calc-engine**: Implement vanilla calculator + insurer policy overlay + decision rules w/ citations.
- **admin-policy-ui**: Build Admin editor for toggles/weights/thresholds + clause/rule mapping.
- **claims-and-artifacts**: BA claim creation, artifact metadata + file upload (SQLite BLOB), claim view.
- **insurer-review-report**: Insurer claim inbox/review, final decision capture, report view + print-to-PDF.