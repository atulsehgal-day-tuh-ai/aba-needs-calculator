---
name: HIPAA-ready role-based demo
overview: Build a role-based Next.js demo with insurer-private policies, claim lifecycle tracking, artifacts (metadata + file uploads), PDF reporting with policy citations, and HIPAA-ready security features suitable for an internal-web demo using synthetic data.
todos:
  - id: scaffold-nextjs
    content: Scaffold Next.js (TS) app with Tailwind and App Router; role select and login pages.
    status: in_progress
  - id: mock-auth-and-guards
    content: Implement mock login (auto-fill creds) + real session; server-side role/tenant guards to enforce insurer privacy from BA.
    status: pending
    dependencies:
      - scaffold-nextjs
  - id: sqlite-schema-seed
    content: Implement SQLite schema and seed dummy data including claims, assessments, policies, artifacts, and audit_events.
    status: pending
    dependencies:
      - mock-auth-and-guards
  - id: audit-logging
    content: Add audit event logging for logins, policy edits, claim access, reviews, report generation, and artifact operations.
    status: pending
    dependencies:
      - sqlite-schema-seed
  - id: calc-engine
    content: Implement vanilla scoring and insurer-specific overlay (weights/thresholds/question enablement) + decision rules returning clause citations.
    status: pending
    dependencies:
      - sqlite-schema-seed
  - id: artifact-upload-encryption
    content: Implement artifact uploads with file allowlist and size limits; encrypt stored BLOBs at rest using an env key; avoid logging sensitive payloads.
    status: pending
    dependencies:
      - sqlite-schema-seed
  - id: ui-flows
    content: Build Admin/Insurance/Analyst flows, report preview, and print-to-PDF export; add audit trail viewer for demo storytelling.
    status: pending
    dependencies:
      - audit-logging
      - calc-engine
      - artifact-upload-encryption
---

# HIPAA-ready role-based demo plan (internal web, synthetic data)

## Goal

Deliver a demo that is **credible to talk about as HIPAA-ready** (even with synthetic data), by including the security/privacy controls you’d expect in a HIPAA-aligned system.

This demo includes:

- **3 roles**: Admin, Insurance Provider, Behavior Analyst
- **Insurer policy privacy**: BA never sees insurer criteria
- **Claim lifecycle tracking**: BA initial estimate vs insurer final decision
- **Artifacts**: metadata + file uploads
- **PDF export**: insurer report with clause citations

## HIPAA-ready posture (what we can demo)

Because you chose **synthetic/de-identified data** and **internal web hosting**, we’ll implement controls that map to HIPAA safeguards without over-engineering cloud/HSM details.

### Administrative safeguards (demo-representable)

- **Least privilege by role**: explicit server-side authorization checks for every endpoint.
- **Tenant boundaries**: claims/configs tied to insurer/clinic IDs; enforce on reads/writes.
- **Audit logs**: immutable event log capturing who did what/when (login, policy edits, claim access, report generation, artifact upload/download).

### Technical safeguards (implemented)

- **Authentication** (demo UX): role picker auto-fills dummy creds, but we still perform server-side login and session creation.
- **Authorization**: middleware/guards preventing cross-role and cross-tenant access.
- **Encryption in transit**: assume internal TLS termination; app enforces HTTPS-aware settings where appropriate.
- **Encryption at rest (demo-level)**:
- SQLite database file protected by environment/OS controls; additionally, we’ll store uploaded artifact blobs **encrypted** at the application layer (e.g., AES-GCM) with a key in env vars for the demo.
- **PHI minimization**: keep claim “patient” fields synthetic; avoid free-form PHI fields by default.
- **Secure defaults**:
- no logging of answer payloads or artifact contents in server logs
- request size limits for uploads
- file type allowlist
- CSRF protection for state-changing endpoints (or same-site session cookies + origin checks)

### Physical safeguards (out of scope for code)

- We’ll include a short demo checklist for what to say: internal network, device encryption, access control, etc.

## Core feature requirements

### Role behavior

- **Admin**: can edit insurer-specific calculator config (enable/disable questions, weights, thresholds, decision rules ↔ clause citations) and publish it **only for that insurer**.
- **Insurance Provider**: can review claims for their insurer, run insurer config, save final decision, generate PDF report with citations.
- **Behavior Analyst**: uses **vanilla** calculator only to estimate outcome; cannot view insurer configs.

### Claim tracking for future ML

Store per claim:

- BA answers + vanilla score + BA estimated outcome
- insurer final score + final decision + citations/rationale
- supporting artifacts (metadata + files)

## Database (SQLite)

Add tables (or equivalent):

- `users` (seeded demo)
- `insurers`, `clinics`
- `policy_configs`, `policy_clauses`, `decision_rules`
- `claims`
- `claim_assessments` (vanilla_estimate, insurer_review)
- `claim_artifacts` (metadata + file upload records)
- `audit_events`:
- `event_type`, `actor_user_id`, `actor_role`, `insurer_id`, `clinic_id`, `claim_id`, `metadata_json`, `created_at`

For encrypted artifact storage:

- `claim_artifacts.content_blob` stores encrypted bytes
- store `encryption_version`, `nonce/iv`, `tag` as needed

## API endpoints (guarded)

- Auth: `/api/auth/login`, `/api/auth/logout`, `/api/auth/me`
- BA: `/api/vanilla/questions`, `/api/vanilla/calculate`, `/api/claims` (create), `/api/claims/:id` (read), `/api/claims/:id/artifacts` (create)
- Insurance/Admin: `/api/insurers`, `/api/policy/:insurerId` (get/put), `/api/claims/inbox`, `/api/claims/:id/review`, `/api/claims/:id/report`
- Audit: internal-only endpoint (optional) to view audit trail for demo

## UI pages

- Role select → mock login
- Analyst: create claim, questionnaire, estimate, upload artifacts, claim detail
- Insurance: claim inbox, claim review, report preview, print-to-PDF
- Admin: policy editor + publish; audit trail viewer (demo)

## Implementation todos

- **scaffold-nextjs**: Next.js + Tailwind + routing skeleton.
- **mock-auth-and-guards**: Login flow + session + role/tenant guards; ensure BA cannot access insurer configs.
- **sqlite-schema-seed**: Add schema + seeds including `audit_events`.
- **audit-logging**: Log critical events (auth, policy edits, claim access, report generation, artifact upload/download).
- **calc-engine**: Vanilla + insurer overlay + decision rules with citations.
- **artifact-upload-encryption**: Upload endpoints + file allowlist/limits + encrypt blob at rest.
- **ui-flows**: Admin policy editor, BA claim creation, Insurance review/report/PDF.