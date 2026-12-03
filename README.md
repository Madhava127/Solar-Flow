# Solar-Flow
Answer in 10 seconds: where is every solar project, how long has it sat there vs. SLA, what's blocking it, and which are at risk of cancellation? Full-stack ops tracker on React + Supabase with DB-enforced SLA semantics.
# SolarFlow

**Rooftop-solar installer pipeline and SLA tracker.**

SolarFlow helps a solar installation company see where every customer project stands, how long it has been in its current stage compared with its promised time limit (SLA), and who or what is blocking it.

> **Status:** In development. The UI designs (Dashboard and Pipeline board) are complete. The database, backend logic and remaining screens are in progress. See [Project status](#project-status).

---

## Table of contents
1. [The problem](#the-problem)
2. [The solution](#the-solution)
3. [Who it is for](#who-it-is-for)
4. [Features](#features)
5. [Pipeline stages and SLAs](#pipeline-stages-and-slas)
6. [How SLA tracking works](#how-sla-tracking-works)
7. [Tech stack](#tech-stack)
8. [Architecture and data model](#architecture-and-data-model)
9. [Roles and permissions](#roles-and-permissions)
10. [Getting started](#getting-started)
11. [Project structure](#project-structure)
12. [Project status](#project-status)
13. [Roadmap](#roadmap)
14. [Known limitations](#known-limitations)
15. [Author](#author)

---

## The problem

A rooftop-solar installation involves many parties (sales, engineering, the permitting authority, the electricity utility, suppliers and field crews) and takes weeks or months. Companies usually coordinate it with spreadsheets, email and chat apps, which causes:

| Problem | Effect |
|---|---|
| Scattered data | Customer details, photos, designs and permit status live in different places. |
| Hidden bottlenecks | Permit and utility applications stall and nobody notices for weeks. |
| Customer cancellations | Homeowners get no updates during long waits and cancel. |
| Crew idle time and overbooking | Scheduling isn't linked to site readiness or equipment delivery. |
| No accountability | Without timestamps per stage, nobody knows which team or external party caused a delay. |

## The solution

SolarFlow gives the company one source of truth:

- A live pipeline board showing every project by stage.
- An SLA clock on every project with on-track, at-risk and breached states.
- Logged blockers, so delays can be attributed to a team or external party.
- A readiness check that stops crews being scheduled before permits and equipment are ready.
- Customer-contact tracking that flags projects with no recent update.
- Reports showing where time is lost.

## Who it is for

**Customers:** small and mid-sized residential and commercial rooftop-solar installers and EPC companies.

**Daily users:** operations managers, sales, design engineers, permit coordinators, procurement staff and crew leads.

**Indirect beneficiaries:** homeowners, who get faster installs and fewer silent waits.

## Features

- **Dashboard:** active projects, SLA compliance, breached and at-risk counts, average cycle time, stage velocity vs SLA, SLA escalations, crews today, and a filterable watchlist.
- **Pipeline board:** Kanban by stage with drag-and-drop, SLA badges, progress bars, owner, blocker tags, and filters by owner, status, SLA state and risk. Board and list views.
- **Project detail:** stage timeline (actual vs SLA), readiness checklist, blockers, tasks, documents, photos, permits, interconnection, equipment, communications and activity.
- **SLA Center:** all breached and at-risk projects by severity, with reassign and follow-up actions.
- **Accountability reports:** time per stage by owner, team and external party, with bottleneck analysis.
- **Customer engagement:** projects overdue for an update, message templates and communication history.
- **Crew calendar:** weekly view with capacity and readiness warnings.
- **Procurement:** equipment orders and delivery delays against install dates.
- **Notifications:** automatic alerts for new breaches, stalled projects and overdue customer contact.
- **Admin:** users and roles, stages, SLA hours, templates and organization settings.

## Pipeline stages and SLAs

Stages and SLA hours are stored in the database and editable by an admin. The defaults:

| # | Stage | SLA (days) | Owner team | External |
|---|---|---|---|---|
| 1 | Lead | 4 | Sales | No |
| 2 | Site Survey | 3 | Sales | No |
| 3 | Design & Engineering | 5 | Engineering | No |
| 4 | Contract Signed | 2 | Sales | No |
| 5 | Permitting (AHJ) | 10 | Permitting | Yes |
| 6 | Utility Interconnection | 14 | Permitting | Yes |
| 7 | Procurement | 4 | Procurement | Yes (suppliers) |
| 8 | Install Scheduled | 2 | Operations | No |
| 9 | Installed | 2 | Field | No |
| 10 | Inspection | 5 | Permitting | Yes |
| 11 | PTO (permission to operate) | 5 | Permitting | Yes |

Side states: **On hold** and **Cancelled** (a reason is required for both).

Labels such as "AHJ" and "utility" are configurable, because terminology and approval processes differ by region.

## How SLA tracking works

- The SLA clock starts when a project enters a stage: `sla_due_at = stage_entered_at + SLA hours`.
- **On track:** less than 75% of the SLA used.
- **At risk:** 75% to 99% used.
- **Breached:** 100% or more used.
- The clock **pauses** while a project is on hold or has an open customer-caused blocker. Paused time is added back when it resumes.
- A stage can only be changed through one controlled database function, which closes the previous history record (with its duration), opens a new one, and recalculates the due time. History records are append-only.
- A scheduled job runs every 15 minutes and creates notifications (without duplicates) for new at-risk or breached projects, stalled projects, and overdue customer contact.
- Install scheduling is blocked unless the permit is approved, interconnection is approved, and equipment is delivered (or due before the install date).

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, react-hook-form, zod, dnd-kit, Recharts |
| Backend and database | Supabase (Postgres, Auth, Row Level Security, Storage, Realtime, pg_cron) |
| UI design | Google Stitch (Inter and JetBrains Mono fonts, Lucide icons) |

## Architecture and data model

Business rules live in the database. The frontend only calls them.

**Main tables:** `profiles`, `customers`, `projects`, `pipeline_stages`, `project_stage_history`, `blockers`, `tasks`, `documents`, `site_photos`, `permit_applications`, `interconnection_applications`, `equipment_orders`, `crews`, `installations`, `message_templates`, `customer_communications`, `notifications`, `audit_log`, `org_settings`.

**Key views:** `project_sla_status`, `project_readiness`, `project_risk`, `stage_performance`, `funnel_conversion`.

**Key functions:** `move_project_stage()`, `set_project_status()`, and the scheduled `scan_sla_and_engagement()` job.

## Roles and permissions

Access is enforced with Row Level Security in the database, not just in the interface.

| Role | Can edit |
|---|---|
| admin | Everything, including users, stages, SLA policies, restoring deleted records |
| sales | Customers, projects, communications, tasks |
| engineer | Designs and documents, design stage moves, tasks |
| permit_coordinator | Permit and interconnection applications, blockers |
| procurement | Equipment orders |
| crew_lead | Installations, site photos, completion |
| viewer | Read-only |

All signed-in users can read all projects.

## Getting started

> These steps describe the intended setup. Adjust them to match your final code.

### Prerequisites
- Node.js 18 or later
- A [Supabase](https://supabase.com) project
- [Supabase CLI](https://supabase.com/docs/guides/cli)

### 1. Clone and install
```bash
git clone <your-repo-url> solarflow
cd solarflow
npm install
```

### 2. Configure environment variables
Copy the example file and fill in your Supabase project values:
```bash
cp .env.example .env
```
```
VITE_SUPABASE_URL=https://<your-project>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-anon-key>
```
Only the anon key belongs in the frontend. Never put the service-role key in client code.

### 3. Set up the database
Enable the `pg_cron` extension in the Supabase dashboard (Database, then Extensions), and create the private storage buckets for documents and photos. Then:
```bash
supabase link --project-ref <your-project-ref>
supabase db push        # runs the migrations (tables, RLS, functions, views, cron)
```
To load sample data (12 stages, 3 crews and about 25 projects in mixed SLA states):
```bash
supabase db reset       # local development only: rebuilds the database and runs the seed
```

### 4. Run the app
```bash
npm run dev
```
Open the URL shown in the terminal and sign in with a seeded user.

### Useful scripts
```bash
npm run dev        # start the dev server
npm run build      # production build
npm run lint       # lint the code
npm test           # run tests
```

## Project structure

*Planned layout.*

```
solarflow/
├── supabase/
│   ├── migrations/        # schema, RLS, functions, views, cron
│   ├── seed.sql           # sample data
│   └── tests/             # SQL tests for SLA and stage functions
├── src/
│   ├── components/        # shared UI (badges, tables, cards)
│   ├── features/          # pipeline, projects, sla-center, reports, crews...
│   ├── lib/               # Supabase client, helpers, generated types
│   ├── pages/
│   └── main.tsx
├── design/                # Stitch exports (Dashboard, Pipeline, ...)
├── .env.example
└── README.md
```

## Project status

| Area | Status |
|---|---|
| Problem definition and spec | Done |
| UI design: Dashboard | Done |
| UI design: Pipeline board | Done |
| UI design: Project detail, SLA Center, Reports, Customers, Crew calendar, Settings | In progress |
| Database schema, RLS, functions, views | Planned |
| Frontend app and data wiring | Planned |
| Tests and deployment | Planned |

## Roadmap

- Business-hours SLAs
- Email and WhatsApp updates to customers
- Read-only customer status page via a secure link
- CSV import of existing projects
- Mobile layout for field crews
- Region packs for different permitting and utility processes

## Known limitations

- Permitting authorities and utilities rarely offer APIs, so their status must be entered manually. The app is only as accurate as the data entered.
- Risk levels are rule-based and explainable, not predictive.
- Default stage names and SLA hours are starting points and must be tuned to each company's real data.

## Author

Project by **Madhava**, [Reva University AIML].

Contact: [kmadhava1590@gmail.com]