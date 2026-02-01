---
name: Role-based demo app
overview: Build a Next.js full-stack demo with 3 selectable roles (Admin, Insurance Provider, Behavior Analyst), a vanilla calculator, admin-configurable policy layer (weights/thresholds + question toggles), SQLite persistence, and a PDF-exportable report with policy clause citations supporting approve/deny decisions.
todos:
  - id: scaffold-nextjs
    content: Scaffold Next.js (TS) app with Tailwind and App Router; add role picker + basic navigation.
    status: pending
  - id: sqlite-layer
    content: Implement SQLite schema/migrations and seed dummy data (insurers, policy_clauses, decision_rules, default policy_configs, reports).
    status: pending
    dependencies:
      - scaffold-nextjs
  - id: vanilla-data
    content: Define vanilla questions/domains/options and baseline scoring model used by Behavior Analyst.
    status: pending
    dependencies:
      - sqlite-layer
  - id: admin-policy-editor
    content: Admin UI to edit enabled questions, weights, thresholds, and rule→clause citation mapping; persist to SQLite via API.
    status: pending
    dependencies:
      - vanilla-data
  - id: calc-and-citations
    content: Calculation module and `POST /api/calculate` applying insurer config, producing decision + rationale + clause citations.
    status: pending
    dependencies:
      - admin-policy-editor
  - id: insurance-flow-and-pdf
    content: "Insurance Provider UI: questionnaire, results, report preview; printable layout and PDF export via print; save report records."
    status: pending
    dependencies:
      - calc-and-citations
  - id: analyst-flow
    content: Behavior Analyst UI using vanilla config (read-only) for ballpark scoring and outputs.
    status: pending
    dependencies:
      - vanilla-data
---

# Role-based quick demo application (dummy data)

## Goal
Create a quick demo app with **3 selectable roles** (one at a time):
- **Admin (health insurance employee)**: starts from the **vanilla calculator** and can **customize** it (weights/thresholds + enable/disable questions) per insurer policy.
- **Insurance Provider (health insurance employee)**: answers questions, gets a score/decision, and generates an **exportable PDF report** with **policy clause citations** supporting approval/denial.
- **Behavior Analyst (behavior clinic employee)**: uses the **vanilla** calculator (read-only policy) to get a ballpark estimate of likely approval.

## Constraints / demo assumptions
- Dummy data is acceptable initially, but structured so it can later be swapped for real BRD rules.
- Role selection is via a **role picker** (no login/auth for the demo unless you later request it).

## Architecture
- **Next.js (App Router) + TypeScript**
- **SQLite** for persisting insurer configs + generated reports.
- API routes for:
  - returning vanilla questionnaire/policies
  - CRUD for insurer policy configs (Admin)
  - calculating recommendation/decision
  - storing/fetching reports

### Data model (SQLite)
- `insurers`: demo insurers (e.g., “Acme Health”).
- `policy_configs`:
  - `insurer_id`
  - `enabled_question_ids` (JSON)
  - `weights` (JSON: domain weights, per-option weights)
  - `thresholds` (JSON: score bands → decision + hours/week + goals)
  - `updated_at`
- `policy_clauses`: dummy clause library (id, title, text).
- `decision_rules`: rule definitions that map score/flags → decision and cite clause IDs.
- `reports`: saved run outputs (answers, computed scores, decision, citations, rendered report JSON, created_at).

## Core user flows

### Admin flow
- Select **Admin** role
- Choose insurer (or default)
- View vanilla calculator baseline
- Customize:
  - Enable/disable specific questions
  - Adjust weights (by domain and/or per question)
  - Adjust thresholds (score bands → approve/needs-more-info/deny; recommended hours/week; goals per domain)
  - Map decision rules to **policy clauses** (citations)
- Save config to SQLite

### Insurance Provider flow
- Select **Insurance Provider** role
- Choose insurer policy config
- Answer questionnaire (only enabled questions)
- See results:
  - Score breakdown (domain + total)
  - Decision (approve / deny / needs-more-info)
  - Recommendation outputs (hours/week, goals per domain)
  - Denial/approval rationale with **clause citations**
- Generate **PDF report** (client-side print-to-PDF style export) and optionally save the report record

### Behavior Analyst flow
- Select **Behavior Analyst** role
- Answer the **vanilla** questionnaire (no insurer customization)
- See ballpark outputs (score + estimated decision band + hours/week + goals) with generic rationale

## UI pages (minimum viable demo)
- `app/page.tsx`: role picker
- `app/admin/*`: insurer select, policy editor (toggles/weights/thresholds), clause mapping
- `app/insurance/*`: questionnaire runner, results, report preview/export
- `app/analyst/*`: vanilla questionnaire runner + results

## API endpoints (suggested)
- `GET /api/vanilla/questions`
- `GET /api/insurers`
- `GET /api/policy/:insurerId`
- `PUT /api/policy/:insurerId` (Admin saves config)
- `POST /api/calculate` (inputs: role, insurerId?, answers; outputs: score, decision, citations, rationale)
- `POST /api/reports` and `GET /api/reports/:id`

## Calculation engine (dummy but explainable)
- Vanilla baseline: domain scoring from answers.
- Policy layer:
  - Apply enabled-question filter
  - Apply weights
  - Apply thresholds for decision/hours/goals
  - Attach citations from matching decision rules
- Return an explanation payload so UI can show “top drivers” and rule hits.

## PDF export approach (demo-friendly)
- Use a **print-optimized Report page** + `window.print()` to “Save as PDF”.
- The report includes:
  - insurer + role
  - score breakdown
  - decision + recommendation
  - “Denial support points” list with **policy clause citations**
  - answers summary (optional: redacted mode)

## Dummy data we’ll seed
- 10–20 questions across domains (communication, safety, adaptive, social)
- 5–10 policy clauses
- 3–6 decision rules that cite those clauses
- 1–2 insurer configs seeded from vanilla, then slightly modified

## Mermaid overview
```mermaid
flowchart TD
  RolePicker-->AdminUI
  RolePicker-->InsuranceUI
  RolePicker-->AnalystUI

  AdminUI-->PolicyAPI
  InsuranceUI-->CalcAPI
  AnalystUI-->CalcAPI

  PolicyAPI-->SQLite
  CalcAPI-->SQLite
  CalcAPI-->CalcEngine
  CalcEngine-->VanillaData
  CalcEngine-->PolicyConfig
```

## Implementation todos
- **scaffold-nextjs**: Create Next.js + Tailwind + TS baseline app structure.
- **sqlite-layer**: Add SQLite access layer + migrations/schema + seed dummy data.
- **vanilla-data**: Add vanilla questionnaire + clause/rule fixtures.
- **admin-policy-editor**: Build Admin UI for toggles/weights/thresholds + save/load.
- **calc-and-citations**: Implement calculation engine applying policy config + returning citations.
- **insurance-flow-and-pdf**: Build Insurance questionnaire/results/report + print/PDF export.
- **analyst-flow**: Build Analyst vanilla questionnaire + ballpark results.