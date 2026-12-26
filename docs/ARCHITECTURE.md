# Architecture

How Repair Readiness is put together: what the demo does today, what a real version would look like, and how the two connect.

> Independent interview concept. All data is made up. Only the single-page demo exists today. The backend, database and integrations below are a design.

## How the files link

```text
Automotive-Retail-POS/
├── README.md                    Start here
├── Requirements.md              What to build, and why
├── repair-readiness-demo.html   Working demo, with an Architecture page
├── Bangalore-Team-Proposal.pptx Slides for the Bangalore team proposal
└── docs/
    ├── ARCHITECTURE.md          This page
    └── architecture.svg         The diagram below
```

| File | Links to |
|---|---|
| [README.md](../README.md) | Every other file |
| [Requirements.md](../Requirements.md) | Nothing. This page points into its sections. |
| [repair-readiness-demo.html](../repair-readiness-demo.html) | Nothing. It is self-contained and works offline. |
| [Bangalore-Team-Proposal.pptx](../Bangalore-Team-Proposal.pptx) | Nothing. It uses the same architecture and 90-day pilot as the demo. |
| ARCHITECTURE.md | README, requirements, demo code and diagram |

## Target architecture

![People, platform modules, integration layer and existing systems](architecture.svg)

- **Web app:** shows screens and collects input. It holds no business rules.
- **Platform:** one backend with separate modules, not many small services. Every rule is enforced here.
- **Integration layer:** one adapter per outside system. Sample data can be swapped for a live system without changing the modules.
- **Existing systems:** remain the systems of record for stock, orders, people, catalog data and payments.

The suggested stack is React and TypeScript, Python FastAPI, and PostgreSQL. See [Requirements, section 8](../Requirements.md#8-recommended-technical-architecture).

## How one repair moves through the system

```mermaid
flowchart LR
  A[Confirm vehicle] --> B[Confirm diagnosis]
  B --> C[Check part fit]
  C --> D[Rank sources and reserve]
  D --> E[Assign technician]
  E --> F[Promise a time]
  F --> G[Repair and checklist]
  G --> H[Close job]
  F -. part delayed .-> D
```

No finish time is shown until five checks pass: vehicle, diagnosis, part fit, stock reserved and technician. If the part or technician changes, the time is calculated again.

`finish = later of (part arrival, technician free) + repair time + final check`

## How each module links to the demo and requirements

| Module | Demo code | Requirement | Planned API |
|---|---|---|---|
| Vehicle and intake | [`V.intake`](../repair-readiness-demo.html#L328) | [6.2](../Requirements.md#62-vehicle-identification-and-repair-intake) | `POST /api/vehicles/lookup`, `POST /api/repair-jobs` |
| Fitment and catalog | [`fit()`](../repair-readiness-demo.html#L245) | [6.3](../Requirements.md#63-fitment-intelligence) | `POST /api/fitment/check` |
| Inventory and sourcing | [`sources()`](../repair-readiness-demo.html#L257) | [6.4](../Requirements.md#64-parts-availability-and-sourcing) | `POST /api/sourcing/recommendations`, `POST /api/inventory/reservations` |
| Technician | [`V.tech`](../repair-readiness-demo.html#L371) | [6.6](../Requirements.md#66-technician-skills-and-assignment) | `GET /api/technicians/recommendations` |
| Job orchestration | [`plan()`, `gates()`](../repair-readiness-demo.html#L264) | [6.7](../Requirements.md#67-repair-orchestration-and-job-lifecycle) | `PATCH /api/repair-jobs/{job_id}/status` |
| Repair assistant | [`lookup()`](../repair-readiness-demo.html#L459) | [6.5](../Requirements.md#65-repair-knowledge-assistant) | `POST /api/assistant/ask` |
| Dashboard and analytics | [`V.board`](../repair-readiness-demo.html#L389), today's jobs only | [6.1](../Requirements.md#61-dashboard) | `GET /api/dashboard/summary` |
| Notifications | Not in the demo | [6.8](../Requirements.md#68-notifications-and-exceptions) | Not defined yet |
| Audit | [`log()`](../repair-readiness-demo.html#L243), lost on refresh | [15](../Requirements.md#15-security-privacy-and-audit) | Not defined yet |

The full lists are in the requirements: [data model](../Requirements.md#9-initial-data-model) and [API](../Requirements.md#10-api-requirements).

## Inside the demo file

```mermaid
flowchart LR
  U[Click or typed question] --> A[Actions: A]
  A --> S[State: S]
  S --> R[Rules: fit, sources, plan, gates]
  D[Sample data: PARTS, STOCK, TECHS, KB] --> R
  R --> V[Views: V]
  V --> P[Page redrawn by render]
```

State lives in memory, so refreshing the page clears it. The rules are separate functions, which makes them a clear starting point for the backend modules.

## Integration design

The numbers match the diagram and the [README](../README.md#what-exists-today).

| System | Platform reads | Platform sends | If it is unavailable |
|---|---|---|---|
| 1. Point of sale | Customer and order reference | Parts for the sale | The store POS keeps working without the platform |
| 2. Supply chain | Stock, count age, transfer times | Reservations and transfer requests | Show the last count with its age, and require a call before reserving |
| 3. Labor data | Repair hours, skills, training | Nothing | Use the last saved copy |
| 4. Labor scheduling | Technician, bay and driver times | Approved assignments | The manager enters availability by hand |
| 5. Vehicle fitment | Catalog rules, decoded VIN | Reported data gaps | Use saved rules with their date. With no rule, show "No fit data" |
| 6. Payment | Paid or not paid | Amount and order reference | Take payment through the store's existing process |
| Repair guidance | Approved articles and review dates | Unanswered questions | Decline to answer and refer to the shop lead |

Point of sale and payment are outside the first prototype. Card details stay with the terminal and processor. The platform never receives or stores them.

## Design rules

- **Fit is decided by catalog rules, never by AI.** The same input gives the same answer, with a reason.
- **Fit comes before speed.** A part that does not fit is never recommended because it is closer.
- **People approve.** A technician confirms the diagnosis, and a manager assigns the job.
- **The assistant answers only from approved articles.** It shows its source, or says it does not know.
- **Reservations are transactions.** Two jobs cannot reserve the last part, and a retried request does not reserve twice.
- **Important changes are recorded** with who, when and why.

## What to build first

1. Move the demo rules into the backend, with tests, and store jobs in PostgreSQL.
2. Connect catalog and stock data, read-only.
3. Add reservations, labor data and schedules.
4. Connect point of sale and payment.

Each connection needs a data owner, licensing, API access and a security review first. See [Requirements, section 19](../Requirements.md#19-future-enterprise-integration-roadmap).
