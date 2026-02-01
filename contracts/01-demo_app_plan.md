---
name: Demo app plan
overview: Create a quick full-stack Next.js demo (dummy backend + dummy data) that runs a questionnaire, computes recommended ABA hours/goals, and generates a shareable report view.
todos:
  - id: scaffold-nextjs
    content: Scaffold a Next.js (TS) app with Tailwind; basic routing and layout.
    status: pending
  - id: dummy-data
    content: Create dummy fixtures in `data/` for questions/options, domains, and policy text.
    status: pending
    dependencies:
      - scaffold-nextjs
  - id: api-routes
    content: Implement `GET /api/questions` and `POST /api/calculate` with zod validation and calc module.
    status: pending
    dependencies:
      - dummy-data
  - id: ui-flow
    content: Implement role select, questionnaire stepper, results page, and printable report view consuming the API.
    status: pending
    dependencies:
      - api-routes
  - id: align-to-exported-docs
    content: After you add exported BRD/Handoff text files, update data + scoring + report template to match.
    status: pending
    dependencies:
      - ui-flow
---

# Quick demo application plan (dummy data)

## What we’ll build (demo scope)

- A **full-stack Next.js** app (App Router) with **API routes** that serve **dummy questionnaire + policy data** from JSON.
- A simple flow aligned to the sketch:
  - **Role select** (Insurer Admin / Behavior Analyst / Clinic)
  - **Questionnaire** (questions × options)
  - **Calculator** (compute recommended weekly hours + goals per domain)
  - **Report** (printable/shareable “medical necessity” summary + decision support)

## Assumptions (until your exported docs are added)

- Use a small dummy dataset: 10–20 questions across domains (communication, safety, adaptive, social), each with 4–5 options.
- Compute outputs using a transparent scoring model:
  - Each option contributes points by domain and severity.
  - Total score maps to **recommended hours/week** and **goals per domain**.
- “Policies” and “industry practice” are represented as dummy reference text blocks shown alongside the recommendation.

Once you export BRD/Handoff to `.md`/`.txt` under `ref docs`, we’ll update question text, scoring, and report sections to match.

## Repo layout we’ll create

- Frontend + backend in one Next.js app:
  - `app/` pages (role select, questionnaire, results/report)
  - `app/api/` routes (serve questions; compute recommendation)
  - `lib/` calculation + validation utilities
  - `data/` JSON fixtures (questions, domains, scoring, policy text)

## Key screens (minimum viable demo)

- **Home / RoleSelect**: choose persona, start new assessment.
- **Assessment**:
  - Stepper UI (progress, save draft in localStorage).
  - Render questions from API; single/multi-select options.
- **Results**:
  - Recommended **hours/week**.
  - Goals per domain (e.g., Communication: 3 goals, Safety: 2 goals).
  - Rationale: show top contributing answers.
- **Report**:
  - Printable HTML (CSS print styles) with sections:
    - patient/client (dummy) identifiers
    - summary of needs
    - recommendation
    - policy references (dummy)
    - reviewer decision stub (approve/deny/adjust)

## API endpoints (dummy backend)

- `GET /api/questions`: returns questionnaire definition from `data/questions.json`.
- `POST /api/calculate`: validates answers and returns computed outputs + explanation.
- Optional later: `GET /api/reports/:id` (if we persist in SQLite). For “quick demo”, we can keep it in-memory or localStorage.

## Calculation module (dummy but explainable)

- Implement in `lib/calc.ts`:
  - Normalize answers → domain scores.
  - Map score ranges to hours/week (e.g., 0–20→5, 21–40→10, 41–60→20, 61+→30).
  - Map domain scores to goals per domain.
  - Provide an explanation object so UI can show “why”.

## UX/UI approach

- Use **Tailwind CSS** for fast, clean UI.
- Components: cards, stepper, radio/checkbox groups, summary tables, print button.

## How the flow hangs together

```mermaid
sequenceDiagram
  participant User
  participant WebApp
  participant API
  participant Calc

  User->>WebApp: SelectRole
  WebApp->>API: GET /api/questions
  API-->>WebApp: questionsJSON
  User->>WebApp: AnswerQuestionnaire
  WebApp->>API: POST /api/calculate (answers)
  API->>Calc: computeRecommendation
  Calc-->>API: hoursPerWeek, goalsByDomain, rationale
  API-->>WebApp: resultJSON
  User->>WebApp: ViewResultsAndReport
```

## Files we’ll rely on you to add (docs export)

- Please add one of these so we can align the dummy model to real requirements:
  - `ref docs/BRD_ABA_Medical_Necessity_Calculator.md` (or `.txt`)
  - `ref docs/DEVELOPER_HANDOFF_DOCUMENT.md` (or `.txt`)

## Implementation todos

- Create Next.js app scaffold with Tailwind and TypeScript.
- Add dummy data fixtures in `data/` (questions, domains, scoring, policy text).
- Implement `GET /api/questions` and `POST /api/calculate`.
- Build UI pages: role select, questionnaire stepper, results, printable report.
- When exported docs are available, update: question wording, scoring rules,