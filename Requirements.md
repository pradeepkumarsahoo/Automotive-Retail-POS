# Repair Readiness & Orchestration Platform

## Product Requirements Document and Claude Code Build Specification

**Document type:** Prototype PRD + implementation brief\
**Version:** 1.0\
**Purpose:** Build a working, demonstrable prototype that shows how an
automotive parts retailer and its professional repair-shop partners can
improve repair readiness, parts fitment, parts availability, technician
knowledge access, and repair turnaround time.

------------------------------------------------------------------------

## 1. Product vision

Build an integrated **Repair Readiness & Orchestration Platform** that
connects four capabilities:

1.  **Vehicle and repair intake** --- identify the exact vehicle and
    capture the customer's repair concern.
2.  **Parts fitment and availability** --- identify compatible parts and
    the fastest credible fulfilment option.
3.  **Technician knowledge assistance** --- help store associates and
    repair technicians find approved, vehicle-relevant repair guidance.
4.  **Repair orchestration** --- coordinate the job from intake through
    diagnosis, parts sourcing, technician assignment, repair progress,
    and completion.

The prototype should demonstrate how these capabilities work together in
one workflow, rather than as disconnected tools.

### Business outcomes to demonstrate

-   Improve first-time-right parts selection.
-   Reduce time spent searching for compatible parts.
-   Make local and nearby inventory easier to compare.
-   Reduce delays caused by missing parts or unclear repair procedures.
-   Help less-experienced staff find trustworthy guidance and know when
    to escalate.
-   Give store/repair-shop managers visibility into job status and the
    risk of missing a target turnaround time.

**Important positioning:** This is an independent concept prototype
inspired by business problems discussed with an automotive parts
retailer. It is not an official company product, does not use
company-confidential information, and must not imply access to
proprietary catalog, inventory, repair-manual, or supplier systems.

------------------------------------------------------------------------

## 2. Problem statement

### Problem A --- A vehicle needs to be repaired quickly

A customer arrives at a repair shop or service counter with a broken
vehicle. The team needs to understand the vehicle configuration,
determine the likely repair, identify parts and tools, and estimate
whether the job can be completed within the desired 3--4-hour window.

### Problem B --- Parts availability and fitment are uncertain

A part may be available but incompatible with the exact vehicle
configuration. A compatible part may not be available locally. Staff
need a consolidated view of fitment confidence, inventory locations,
fulfilment options, and estimated arrival times.

### Problem C --- Staff and technicians have different experience levels

Newer technicians and store associates may not know the vehicle, repair
procedure, required tools, safety precautions, or common failure points.
They need concise, source-grounded assistance and a clear escalation
path.

### Core product principle

**Do not promise a repair time until vehicle identification, diagnosis
confidence, part compatibility, part availability, technician
capability, and job complexity have been considered.**

The 3--4-hour target is a planning objective, not a guarantee.

------------------------------------------------------------------------

## 3. Prototype goals and non-goals

### Goals

-   Deliver an end-to-end, clickable and data-backed prototype.
-   Provide seeded sample vehicles, repair jobs, parts, fitment rules,
    inventory, technicians, and repair knowledge.
-   Demonstrate VIN/manual vehicle identification.
-   Demonstrate deterministic fitment checks with explainable results.
-   Show inventory across multiple fictional stores and distribution
    centres.
-   Recommend a sourcing option using compatibility, quantity,
    distance/transfer time, and estimated availability.
-   Provide an AI-style repair assistant grounded in seeded knowledge
    documents.
-   Orchestrate a repair job with status, task checklist, owner, ETA,
    and SLA risk.
-   Include a dashboard with useful operational metrics.
-   Make assumptions and data provenance visible.

### Non-goals for the first prototype

-   Real-time integration with any retailer's proprietary systems.
-   Real VIN decoding against a commercial VIN provider unless a
    permitted API key is supplied.
-   Production-grade ACES/PIES catalog ingestion.
-   Live supplier ordering, payment processing, or customer messaging.
-   Autonomous diagnosis or autonomous safety-critical repair decisions.
-   Replacing certified repair manuals or technician judgement.
-   Claiming that demo fitment rules establish actual vehicle
    compatibility.

------------------------------------------------------------------------

## 4. Target users and roles

### 4.1 Store associate / parts specialist

-   Captures vehicle details and repair needs.
-   Searches for compatible parts.
-   Checks inventory and fulfilment options.
-   Shares part options with a repair partner.

### 4.2 Repair technician

-   Reviews the assigned job.
-   Sees vehicle details, suspected repair, parts, tools, and approved
    guidance.
-   Updates task progress.
-   Escalates uncertainty or safety concerns.

### 4.3 Service advisor / repair-shop manager

-   Creates and prioritises jobs.
-   Assigns technicians.
-   Reviews estimated completion and SLA risk.
-   Approves exceptions and alternative sourcing.
-   Tracks job progress.

### 4.4 Operations manager

-   Views store/job performance.
-   Monitors fitment exceptions, stock-outs, delays, and technician
    workload.
-   Identifies recurring operational bottlenecks.

### 4.5 Prototype administrator

-   Manages demo master data.
-   Loads sample catalog, inventory, knowledge, and user data.

For the prototype, implement role switching or seeded demo users. Do not
spend time building a complex enterprise identity system.

------------------------------------------------------------------------

## 5. Primary user journey

1.  User opens the dashboard.
2.  User selects **Create Repair Job**.
3.  User identifies the vehicle using VIN or manual
    year/make/model/engine/trim selection.
4.  User enters customer concern, symptoms, diagnostic trouble codes
    (optional), and target completion time.
5.  The system displays a structured repair intake summary and prompts
    for missing information.
6.  User selects or confirms the likely repair operation. The system
    must label it as *suspected* until verified by a qualified
    technician.
7.  The fitment engine identifies candidate parts and explains
    compatibility evidence or missing data.
8.  The inventory service checks local store, nearby stores,
    distribution centre, and supplier demo inventory.
9.  The sourcing engine recommends a fulfilment plan and displays
    estimated arrival times and constraints.
10. The system recommends technicians based on skills, availability,
    workload, and job requirements.
11. The repair manager confirms the plan and creates the job.
12. The technician opens the job and uses the repair knowledge
    assistant.
13. The technician completes checklist steps, records
    inspection/verification, and updates job status.
14. The dashboard updates job progress, expected completion, and SLA
    risk.
15. The job is closed with parts consumed, actual duration, outcome, and
    any exceptions.

------------------------------------------------------------------------

## 6. Functional requirements

### 6.1 Dashboard

Display: - Open repair jobs. - Jobs at risk of missing target
completion. - Jobs waiting for diagnosis. - Jobs waiting for parts. -
Parts fitment exceptions. - Parts fulfilment delays. - Technician
workload/capacity. - Completed jobs today. - Average estimated versus
actual completion time (seeded demo metric).

Dashboard interactions: - Filter by store, job status, priority, and SLA
risk. - Click a metric to open the corresponding filtered job list. -
Show a recent activity feed. - Include a clear demo-data indicator.

### 6.2 Vehicle identification and repair intake

Fields: - VIN (optional for manual demo vehicle selection). - Year,
make, model, trim, engine, drivetrain (where relevant). - Mileage
(optional). - Customer concern / symptom description. - Diagnostic
trouble codes (optional). - Requested service / suspected repair. -
Target completion time (default 4 hours from job creation). - Store /
repair location. - Customer contact should be fictional demo data only.

Rules: - Validate VIN format length and basic character constraints, but
do not claim a valid VIN proves vehicle identity. - If VIN decoding is
unavailable, allow manual selection. - Show the vehicle attributes used
in fitment. - Clearly mark unknown or unverified attributes. - Do not
infer a definitive repair solely from a symptom or DTC. - Ask for
technician confirmation before converting a suspected repair into an
approved work operation.

### 6.3 Fitment intelligence

Create a deterministic rules-based fitment engine for the prototype.

Each part fitment record should support: - Part ID / SKU. - Year
range. - Make. - Model. - Trim restrictions (optional). - Engine code /
displacement (optional). - Drivetrain (optional). - Position / side
(optional). - Notes and exclusions. - Source label and last-verified
date. - Confidence / evidence status.

Fitment outcomes: - **Confirmed by demo catalog rule** --- all required
vehicle attributes match. - **Potential match --- verify** --- some
optional/critical attributes are unknown. - **Not compatible** --- one
or more explicit restrictions conflict. - **No fitment data** --- do not
guess.

The UI must explain *why* a part matched or did not match. Never use an
LLM as the source of truth for compatibility.

Include: - Compatible alternatives. - Supersession relationship (old SKU
→ replacement SKU). - Required companion parts, where seeded. - Fitment
warnings. - A manual review/override path with reason, approver,
timestamp, and audit record.

### 6.4 Parts availability and sourcing

Inventory model: - SKU. - Location ID and location type (store,
distribution centre, supplier). - On-hand quantity. - Reserved
quantity. - Available-to-promise quantity. - Last updated timestamp. -
Demo fulfilment lead time. - Transfer/pickup capability.

Available-to-promise calculation:

`available_to_promise = max(0, on_hand - reserved)`

Sourcing options: - Pick up at current store. - Transfer from nearby
store. - Fulfil from distribution centre. - Supplier fulfilment (demo
only).

Recommendation ranking should consider: 1. Fitment validity. 2.
Available quantity. 3. Estimated fulfilment time. 4. Number of
transfers/handling steps. 5. Inventory freshness. 6. Cost only if
reliable demo cost data is supplied.

Do not recommend an incompatible part just because it is available
sooner.

Display: - Location and distance (seeded/demo values). - Available
quantity. - Inventory freshness. - Estimated ready/arrival time. -
Fulfilment method. - Confidence / warning. - Alternative options.

For stale inventory, show a warning and require confirmation before
reservation.

### 6.5 Repair knowledge assistant

Build a retrieval-grounded assistant using only seeded, approved demo
knowledge.

Knowledge sources can include: - Sample repair procedures written
specifically for this prototype. - Safety checklists. - Tool lists. -
Diagnostic decision trees. - Common symptoms and possible causes. - Part
installation notes. - Escalation rules.

Assistant capabilities: - Answer questions about a selected repair job
and vehicle. - Retrieve relevant knowledge snippets. - Show source
title, section, and last-reviewed date. - Provide a concise step
sequence when the source supports it. - Explain required tools and
safety precautions. - Suggest checks, not definitive diagnoses, when
evidence is incomplete. - Recommend escalation to a qualified technician
when uncertainty or safety risk is high.

Assistant guardrails: - Never invent torque specifications, fluid
capacities, wiring instructions, safety procedures, or vehicle-specific
repair steps. - If the knowledge base does not contain the answer, say
so and recommend consulting an approved repair manual or qualified
technician. - Never tell an unqualified user to perform a
safety-critical task. - Do not represent generated content as
manufacturer-approved unless the source explicitly establishes that. -
Clearly distinguish retrieved facts from general suggestions. - Keep an
audit record of the question, retrieved sources, and answer for the
demo.

Implementation options: - Preferred simple prototype: keyword/metadata
retrieval with a well-defined answer template. - Optional enhancement:
embeddings + vector search (for example pgvector) and an LLM provider
adapter. - If no API key exists, the application must still work using
deterministic retrieval and seeded responses. - Keep provider
credentials in environment variables; never hard-code secrets.

### 6.6 Technician skills and assignment

Technician profile: - Name (fictional). - Skill tags. - Skill level per
skill. - Availability status. - Current workload. - Store/location. -
Certifications (demo labels only; do not fabricate real credentials).

Job requirements: - Required skills. - Estimated labour duration. -
Safety/qualification requirement. - Complexity. - Required tools.

Assignment recommendation: - Match required skills. - Exclude
unavailable technicians. - Prefer qualified technicians for
safety-critical work. - Balance workload. - Explain the recommendation.

The manager must approve assignment. AI must not autonomously certify
competence.

### 6.7 Repair orchestration and job lifecycle

Suggested statuses: - `INTAKE` - `AWAITING_DIAGNOSIS` -
`DIAGNOSIS_CONFIRMED` - `AWAITING_PARTS` - `PARTS_RESERVED` -
`READY_FOR_REPAIR` - `IN_PROGRESS` - `QUALITY_CHECK` - `COMPLETED` -
`ON_HOLD` - `CANCELLED`

Job record: - Job ID. - Vehicle. - Customer concern. -
Suspected/confirmed repair operation. - Parts required and selected. -
Sourcing plan. - Assigned technician. - Required tools. - Target
completion time. - Estimated completion time. - Actual completion
time. - Status history. - Notes and exceptions. - Created/updated
timestamps.

Business rules: - A job cannot move to `READY_FOR_REPAIR` until required
parts are confirmed or an authorised exception is recorded. - A job
cannot move to `COMPLETED` until required checklist and quality checks
are complete. - Status transitions must be validated by the backend. -
Every important change must create an audit event. - Re-estimate
completion when parts ETA or technician assignment changes. - Display
SLA risk as `ON_TRACK`, `AT_RISK`, or `BREACHED`. - Do not claim a job
can be completed in 3--4 hours unless the current estimate supports it.

### 6.8 Notifications and exceptions

Prototype in-app notifications for: - Part unavailable locally. -
Inventory stale. - Fitment uncertain. - Technician assignment needed. -
Parts ETA threatens target completion. - Job at risk. - Safety/knowledge
escalation required. - Job completed.

No real SMS/email integration is required for MVP.

------------------------------------------------------------------------

## 7. Suggested application screens

1.  **Operations Dashboard**
    -   KPI cards, job queue, SLA risk, recent activity.
2.  **Create Repair Job**
    -   Vehicle identification, symptoms, repair request, location,
        target time.
3.  **Vehicle & Diagnosis**
    -   Vehicle profile, diagnostic inputs, suspected repair and
        confirmation state.
4.  **Fitment Results**
    -   Compatible parts, excluded parts, reasons, warnings,
        alternatives.
5.  **Inventory & Sourcing**
    -   Inventory by location, fulfilment options, ETA, reserve action.
6.  **Technician Assignment**
    -   Skill match, availability, workload, recommendation explanation.
7.  **Repair Job Workspace**
    -   Timeline, parts, technician, checklists, status updates, SLA
        clock.
8.  **AI Repair Assistant**
    -   Chat-style interface, source citations, safety/escalation
        notices.
9.  **Catalog & Inventory Admin**
    -   Demo parts, fitment rules, stock, locations, inventory
        freshness.
10. **Knowledge Admin**
    -   Seeded knowledge articles, review dates, source status.
11. **Operations Analytics**
    -   Fitment exception trends, stock-outs, job cycle time, SLA
        performance.

------------------------------------------------------------------------

## 8. Recommended technical architecture

### Prototype architecture: modular monolith first

Do not start with dozens of microservices. Build a modular monolith with
clear domain boundaries and APIs. This keeps the prototype achievable
while showing a credible path to enterprise scale.

Suggested stack: - **Frontend:** React + TypeScript + Vite. - **UI:**
Tailwind CSS and a consistent component library (for example
shadcn/ui). - **Backend:** Python FastAPI. - **Database:** PostgreSQL. -
**ORM/migrations:** SQLAlchemy + Alembic. - **Optional vector search:**
pgvector. - **API contract:** OpenAPI generated by FastAPI. -
**Testing:** Pytest for backend; Vitest/React Testing Library for
frontend; Playwright for critical end-to-end flows. - **Local
environment:** Docker Compose. - **Observability:** structured logs,
request IDs, basic health endpoint and audit trail.

If Claude Code finds an existing repository with an established stack,
inspect it first and preserve the existing conventions unless there is a
strong reason to change them.

### Logical backend modules

-   `vehicle`
-   `repair_intake`
-   `fitment`
-   `catalog`
-   `inventory`
-   `sourcing`
-   `technician`
-   `knowledge`
-   `repair_assistant`
-   `repair_job`
-   `orchestration`
-   `notification`
-   `analytics`
-   `audit`

### Architecture principles

-   Backend is the source of truth for business rules.
-   Fitment is deterministic and explainable.
-   Inventory availability is timestamped and may be stale.
-   Every state-changing operation is auditable.
-   Use database transactions for reservation and job state changes.
-   Use idempotency keys for actions that may be retried.
-   Use optimistic concurrency/version fields where concurrent updates
    are possible.
-   Keep AI assistance separate from deterministic business decisions.
-   Design interfaces so demo data providers can later be replaced by
    real integrations.

------------------------------------------------------------------------

## 9. Initial data model

Implement migrations for at least these entities.

### Core entities

**Vehicle** - `id` - `vin` (nullable in demo) - `year` - `make` -
`model` - `trim` - `engine` - `drivetrain` - `created_at`

**RepairJob** - `id` - `job_number` - `vehicle_id` - `location_id` -
`customer_reference` (fictional) - `customer_concern` -
`diagnostic_codes` (JSON) - `suspected_operation` -
`confirmed_operation` (nullable) - `status` - `priority` -
`target_completion_at` - `estimated_completion_at` -
`actual_completion_at` - `assigned_technician_id` (nullable) -
`version` - `created_at` - `updated_at`

**Part** - `id` - `sku` - `name` - `brand` (demo) - `category` -
`description` - `supersedes_part_id` (nullable) - `active`

**FitmentRule** - `id` - `part_id` - `year_from` - `year_to` - `make` -
`model` - `trim` (nullable) - `engine` (nullable) - `drivetrain`
(nullable) - `position` (nullable) - `exclusions` (JSON) -
`source_label` - `last_verified_at` - `rule_version`

**InventoryLocation** - `id` - `name` - `location_type` -
`address_label` (fictional) - `latitude` / `longitude` (optional
fictional values) - `active`

**InventoryBalance** - `id` - `part_id` - `location_id` - `on_hand` -
`reserved` - `last_updated_at` - `version`

**Technician** - `id` - `name` - `location_id` - `availability` -
`workload_minutes` - `active`

**TechnicianSkill** - `id` - `technician_id` - `skill_code` - `level` -
`verified` (demo field)

**RepairOperation** - `id` - `code` - `name` - `description` -
`estimated_minutes` - `required_skills` (JSON) - `required_tools`
(JSON) - `safety_level` - `knowledge_article_ids` (JSON)

**RepairJobPart** - `id` - `repair_job_id` - `part_id` - `quantity` -
`fitment_status` - `selected_location_id` - `reservation_status` -
`unit_price` (demo only)

**RepairTask** - `id` - `repair_job_id` - `title` - `description` -
`sequence` - `status` - `assigned_to` - `completed_at`

**KnowledgeArticle** - `id` - `title` - `category` - `vehicle_scope`
(JSON) - `operation_code` - `content` - `safety_level` -
`source_label` - `reviewed_at` - `approved_for_demo`

**AuditEvent** - `id` - `entity_type` - `entity_id` - `action` -
`actor` - `before_state` (JSON) - `after_state` (JSON) - `reason` -
`created_at`

Add indexes for common lookups: VIN, SKU, vehicle attributes, job
status, target completion, location, and inventory part/location pairs.

------------------------------------------------------------------------

## 10. API requirements

Use REST APIs with consistent response and error formats. Generate
OpenAPI documentation.

Suggested endpoints:

### Dashboard

-   `GET /api/dashboard/summary`
-   `GET /api/dashboard/jobs-at-risk`
-   `GET /api/dashboard/recent-activity`

### Vehicle and intake

-   `POST /api/vehicles/lookup`
-   `POST /api/repair-jobs`
-   `GET /api/vehicles/{vehicle_id}`

### Fitment

-   `POST /api/fitment/check`
-   `GET /api/parts/{part_id}/fitment-rules`
-   `POST /api/fitment/overrides`

### Inventory and sourcing

-   `GET /api/inventory/search?sku=...`
-   `POST /api/sourcing/recommendations`
-   `POST /api/inventory/reservations`
-   `DELETE /api/inventory/reservations/{reservation_id}`

### Technicians

-   `GET /api/technicians/recommendations?job_id=...`
-   `POST /api/repair-jobs/{job_id}/assign-technician`

### Knowledge assistant

-   `POST /api/assistant/ask`
-   `GET /api/knowledge/articles`
-   `GET /api/knowledge/articles/{article_id}`

### Job orchestration

-   `GET /api/repair-jobs`
-   `GET /api/repair-jobs/{job_id}`
-   `PATCH /api/repair-jobs/{job_id}/status`
-   `POST /api/repair-jobs/{job_id}/tasks`
-   `PATCH /api/repair-tasks/{task_id}`
-   `POST /api/repair-jobs/{job_id}/complete`

### Admin and health

-   `GET /api/admin/locations`
-   `GET /api/admin/parts`
-   `GET /api/health`
-   `GET /api/ready`

Validate inputs and permissions on the backend. Do not trust frontend
calculations for fitment, inventory, reservations, or status
transitions.

------------------------------------------------------------------------

## 11. Fitment and sourcing decision logic

### Fitment pseudocode

``` text
for each candidate part:
    load active fitment rules for the part
    compare required vehicle attributes:
        year
        make
        model
        engine (when rule requires it)
        trim/drivetrain/position (when rule requires it)

    if any explicit rule conflicts:
        result = NOT_COMPATIBLE
    else if all required attributes match:
        result = CONFIRMED_BY_DEMO_RULE
    else if critical attributes are missing:
        result = POTENTIAL_MATCH_VERIFY
    else:
        result = NO_FITMENT_DATA

    return result with matched fields, conflicting fields,
           missing fields, rule version and source label
```

### Sourcing pseudocode

``` text
eligible_options = inventory locations with:
    compatible part
    available_to_promise >= required quantity
    active location
    acceptable inventory freshness

rank eligible options by:
    estimated fulfilment time
    local pickup preference
    transfer complexity
    inventory freshness

return ranked options and explain why each was ranked
```

Never let sourcing rank override fitment validity.

------------------------------------------------------------------------

## 12. AI assistant design

### Prototype RAG flow

1.  Receive question and selected repair-job context.
2.  Retrieve only approved knowledge articles relevant to
    vehicle/operation.
3.  Rank retrieved passages.
4.  Build an answer using retrieved content.
5.  Include citations to article title and section.
6.  If evidence is insufficient, say the knowledge base does not contain
    enough information.
7.  If safety-critical, show an explicit escalation notice.

### Example assistant interaction

**Question:** "What should I check before replacing the water pump on
this demo vehicle?"

**Expected behaviour:** Retrieve the seeded water-pump procedure and
checklist. Present only the checks contained in the approved demo
article. Cite the article and show its review date. If the required
vehicle-specific procedure is not available, tell the user to consult
the approved service manual and a qualified technician.

### AI evaluation cases

-   Answer supported by a relevant article.
-   No relevant article exists.
-   Conflicting articles exist.
-   Vehicle configuration is incomplete.
-   User asks for an unsupported torque value.
-   User asks for a safety-critical procedure.
-   User asks a question unrelated to the selected job.

The assistant must not fabricate citations or imply that demo knowledge
is manufacturer-approved.

------------------------------------------------------------------------

## 13. Seed data requirements

Create realistic but fictional data sufficient to demonstrate the full
workflow.

Seed: - 3 fictional store locations. - 1 fictional distribution
centre. - 1 fictional supplier. - 8--12 vehicles across different
makes/models/years. - 25--40 parts across categories such as brakes,
cooling, ignition, filters, and suspension. - Fitment rules with
positive matches, explicit exclusions, and incomplete data. - Inventory
balances with local stock-outs, nearby availability, low stock, and
stale inventory. - 6--10 fictional technicians with different skill
profiles and workloads. - 8--12 repair operations. - 10--15 approved
demo knowledge articles written for the prototype. - 10--15 repair jobs
across different lifecycle statuses.

Use fictional locations, customers, employees, SKUs, and inventory
values. Clearly label the environment **DEMO DATA**.

Include at least these demonstration scenarios:

### Scenario 1 --- Complete repair readiness

-   Vehicle identified.
-   Correct compatible part is available locally.
-   Qualified technician is available.
-   Job can be planned within the target window.

### Scenario 2 --- Local stock-out

-   Compatible part is unavailable locally.
-   Nearby store has stock.
-   Platform recommends transfer/pickup and displays ETA.

### Scenario 3 --- Fitment conflict

-   A visually similar part is not compatible with the vehicle's engine
    or trim.
-   Platform rejects it and explains the conflict.

### Scenario 4 --- New technician needs guidance

-   Technician has limited experience.
-   Assistant retrieves an approved demo procedure and checklist.
-   Safety-critical uncertainty triggers escalation.

### Scenario 5 --- SLA at risk

-   Part ETA plus technician workload makes the target completion time
    unlikely.
-   Platform marks the job `AT_RISK` and suggests options.

------------------------------------------------------------------------

## 14. UI and UX expectations

-   Professional enterprise operations dashboard.
-   Desktop-first responsive design; tablet-friendly for workshop use.
-   Clear navigation and consistent visual language.
-   Prioritise legibility and task completion over decorative visuals.
-   Use status chips for job state and SLA risk.
-   Use tables for inventory and job queues.
-   Use timelines for repair progression.
-   Use clear empty, loading, success, and error states.
-   Explain why a fitment or technician recommendation was made.
-   Avoid fake live indicators. Show timestamps and mark seeded
    information as demo data.
-   Keep the most important action visible on each screen.
-   Include a guided demo path from dashboard to completed repair.

------------------------------------------------------------------------

## 15. Security, privacy, and audit

Even for a prototype: - Use fictional customer data. - Do not store
payment card data. - Do not expose secrets in frontend code. - Use
environment variables for API keys. - Validate and sanitise all
inputs. - Implement basic role-based permissions or demo role
switching. - Record audit events for fitment overrides, reservations,
technician assignments, status transitions, and job completion. - Do not
send personal customer information to an external LLM. - Keep AI answers
grounded in approved demo content.

------------------------------------------------------------------------

## 16. Testing and acceptance criteria

The prototype is complete only when the following are demonstrable.

### End-to-end acceptance criteria

1.  User can create a repair job using VIN or manual vehicle selection.
2.  User can enter symptoms and create a suspected repair operation.
3.  System returns explainable fitment outcomes for seeded parts.
4.  System rejects a seeded incompatible part.
5.  System displays inventory across multiple locations.
6.  System recommends a compatible fulfilment option and explains its
    ranking.
7.  User can reserve a part without overselling seeded inventory.
8.  System recommends technicians using skill, availability, and
    workload.
9.  Manager can assign a technician.
10. Technician can open the job and view approved repair knowledge.
11. Assistant returns source-grounded responses or safely declines
    unsupported questions.
12. Job status transitions are validated by the backend.
13. Dashboard reflects job status and SLA risk changes.
14. Audit events are created for important actions.
15. Application runs locally from documented setup instructions.

### Automated tests

Backend: - Fitment positive/negative/incomplete cases. -
Available-to-promise calculation. - Concurrent reservation protection. -
Sourcing ranking. - Technician recommendation. - Valid and invalid job
state transitions. - SLA risk calculation. - Assistant citation and
refusal behaviour.

Frontend: - Create job flow. - Fitment result rendering. - Inventory
selection. - Technician assignment. - Job status update. - Assistant
citations and safety warning.

End-to-end: - Complete repair readiness scenario. - Local stock-out
scenario. - Fitment conflict scenario. - SLA at-risk scenario.

------------------------------------------------------------------------

## 17. Claude Code implementation instructions

Claude Code should treat this document as the product contract.

### First: inspect and plan

1.  Inspect the repository, existing code, package manager, conventions,
    and available environment.
2.  If the repository is empty, scaffold the recommended stack.
3.  Create `IMPLEMENTATION_PLAN.md` with milestones, architecture, data
    model, API list, and assumptions.
4.  Identify missing credentials or external services. Do not block the
    prototype because real integrations are unavailable.
5.  Do not claim to integrate with proprietary retailer systems.

### Then implement in milestones

**Milestone 1 --- Foundation** - Repository structure. - Docker
Compose. - PostgreSQL. - FastAPI. - React/TypeScript frontend. -
Database migrations. - Health endpoints. - Demo seed data.

**Milestone 2 --- Core business workflow** - Vehicle intake. - Repair
job creation. - Deterministic fitment engine. - Inventory search. -
Sourcing recommendations. - Reservation handling.

**Milestone 3 --- Workforce and orchestration** - Technician profiles
and skills. - Technician recommendation. - Job assignment. - Repair task
checklist. - Status transitions. - SLA risk calculation.

**Milestone 4 --- Knowledge assistant** - Knowledge article model and
seed content. - Retrieval implementation. - Source-grounded assistant
endpoint. - UI with citations and safety escalation. - Optional LLM
adapter behind a feature flag.

**Milestone 5 --- Dashboard and analytics** - Operational KPIs. - Job
queue and filters. - Activity feed. - Fitment and stock-out
exceptions. - SLA risk views.

**Milestone 6 --- Quality and demo readiness** - Automated tests. -
Error handling. - Responsive UI. - Demo walkthrough. - README and
architecture documentation.

### Coding rules

-   Build working functionality, not just static mockup screens.
-   Keep modules small and responsibilities clear.
-   Use typed request/response models.
-   Add database constraints and indexes.
-   Use migrations; do not rely on manual database setup.
-   Add loading, empty, success, and error states.
-   Handle API errors visibly.
-   Keep sample data deterministic.
-   Do not hard-code business rules in React components.
-   Do not use fake success responses for operations that should
    persist.
-   Do not add unnecessary microservices or infrastructure.
-   Run tests and fix failures before marking a milestone complete.
-   If an external service is unavailable, implement a clearly labelled
    demo adapter.
-   Update documentation when API contracts or setup steps change.

### Required repository outputs

-   `README.md`
-   `PRD.md` (this document)
-   `IMPLEMENTATION_PLAN.md`
-   `docs/ARCHITECTURE.md`
-   `docs/API.md`
-   `docs/DEMO_SCENARIOS.md`
-   `.env.example`
-   `docker-compose.yml`
-   Database migrations
-   Seed scripts
-   Backend and frontend tests

### Final Claude Code response

At completion, report: - What is implemented. - How to run the
application. - Demo credentials/roles, if any. - Seeded scenarios. -
Tests run and results. - Known limitations. - External integrations
still requiring credentials or commercial data access.

Do not state that the prototype is production-ready. Clearly distinguish
implemented functionality from simulated integrations.

------------------------------------------------------------------------

## 18. Suggested demo narrative

Use this story when demonstrating the prototype to an engineering or
business leader:

> A customer arrives with a vehicle that needs repair. The store
> associate identifies the exact vehicle and captures the problem. The
> platform checks compatible parts, finds that the local store is out of
> stock, and recommends a nearby source with an estimated fulfilment
> time. It then identifies an available technician with the required
> skills. The technician receives a guided, source-grounded repair
> checklist. The manager sees the job timeline and whether the 3--4-hour
> target is achievable. If the parts ETA or job complexity threatens the
> target, the platform flags the risk early.
>
> The value is not another inventory screen or chatbot. It is a
> connected operating workflow that helps the business make better
> decisions from vehicle identification through repair completion.

## 19. Future enterprise integration roadmap

After the prototype is validated, investigate approved access to: -
Vehicle identification/VIN decoding provider. - Automotive catalog and
fitment data, including licensed ACES/PIES-compatible data. - Store and
distribution-centre inventory. - Supplier availability and order
fulfilment. - Existing POS and order management. - Approved repair
information and service procedures. - Workforce scheduling and learning
systems. - Enterprise identity, audit, security, and observability
platforms.

Each integration requires data ownership, licensing, API access,
security review, operational support, and a clear system-of-record
decision.

------------------------------------------------------------------------

## 20. Definition of success

The prototype succeeds when a reviewer can create a repair job and see,
in one coherent workflow:

**Vehicle identified → repair need captured → compatible parts validated
→ best fulfilment option selected → qualified technician recommended →
repair guidance retrieved → job tracked to completion.**

The prototype should make the business problem tangible, show
explainable decisions, and provide a credible foundation for a future
enterprise discovery and pilot.
