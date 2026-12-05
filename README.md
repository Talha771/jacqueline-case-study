# Jacqueline Construction: From Time Sheets to a Production-Reporting Platform

Two years of internal production-reporting and job-costing software at Jacqueline Construction, an underground and aerial **fiber-construction contractor** headquartered in Wylie, TX.

I'm the developer who built it. It started as a set of job and time-tracking tools. It is now a role-secured production-reporting platform that crews, construction managers, project managers and executives work from every day.

> The source is private (internal company software). This repo is the public write-up.

## By the numbers

| | |
|---|---|
| Time saved | **~6 hours a day** across **25 Construction Managers** |
| Report generation | **~2 hours → 3 seconds** |
| Platform scale | **5,000+** field reports/year, **149** active projects, **44** subcontractors, **12** billable work types |
| Business supported | A contractor with up to **$40M** in annual revenue |
| Commits on the current platform | **206**, from Sep 2025 to Nov 2026 |
| Data migrated off Airtable | **~4,800** production entries and **218** projects |
| Surface area | **13** routes, **29** API handlers |
| Schema | **9** Postgres tables, **27+** SQL migrations |
| Access model | **6** roles, enforced at **5** layers |
| RLS test suite | **35 / 35** passing (forged-JWT policy tests) |
| Design and ops docs | **~5,000** lines, including scaling plans for 100K and 10M entries |

## The history

### Phase 1: Job and time tracking (Oct 2024 – Aug 2025)

**Problem.** Job status and hours lived in spreadsheets, texts and phone calls. Pulling together labor cost for a single job took days, and the office and the field rarely agreed on the numbers.

**What I built:**
- Job and time-tracking tools in **React, Redux, Node.js/Express and MySQL**, used by field and office staff.
- Real-time job status, labor-cost tracking per crew and job, and reporting the office no longer had to assemble by hand.

**Result:** the first step away from compiling reports by hand. Features shipped on biweekly cycles, working directly with operations.

### Phase 2: Production reporting on Airtable (Sep 2025)

**Problem.** Time was only half the picture. Operations also needed production: how many feet were bored, how much fiber was pulled, and how many handholes were set and splices made, per subcontractor, per job, per day.

**What I built:**
- A **Next.js** front end over **Airtable**, packaged as an installable **PWA** so crews could file daily production from their phones.
- Dashboards for PMs and executives on top of it.

Airtable was the right call for getting adoption fast. It was the wrong long-term foundation for permissions, reporting performance and data integrity.

### Phase 3: Rebuilt on Postgres (Aug 2026 – present)

I moved the platform onto **Supabase Postgres**. This phase is most of the commit history.

**Migration**
- A custom ETL pipeline: **extract → transform → audit → generate SQL → apply → verify**, with integrity tests at the end.
- About **4,800 entries and 218 projects** moved off Airtable with every count reconciled.
- Auth moved from NextAuth to **Google Workspace SSO** on Supabase Auth, limited to an allow-list of company email domains.

**One permission model, enforced everywhere**
- Six roles: `field`, `cm`, `pm`, `executive`, `admin`, `super_admin`.
- All of them are defined in a **single capability table**. That table drives five layers:
  1. middleware path gates;
  2. API route guards that re-read the live user row;
  3. services that scope which rows a caller can see;
  4. Postgres **row-level security** evaluated under the caller's JWT;
  5. the UI.
- A lint rule keeps all database access inside one data-layer folder, so no component can bypass the model.

**Reporting in the database**
- Dashboard slices, facets and project summaries are **SQL functions**, not loops in JavaScript, and the RLS policies are tuned for them.
- Executives get day, week and month breakdown matrices, by-PM views, charts, CSV export and client-side PDF reports.
- PM and CM scorecards sit alongside them.

**Built for how the field actually works**
- **Emergency jobs:** an after-hours outage call creates the project *and* its first production entry in one transaction. The office tidies up the details the next morning.
- Projects with no production for **21 days** are put on hold automatically.
- Project codes (`CUSTOMER-YEAR-NNNN`) are allocated under an advisory lock, so two people can never get the same code.

**An admin grid people actually like**
- A spreadsheet-style **MUI X DataGrid** with server-side pagination and sorting, per-cell saves, optimistic updates with rollback and page prefetching.
- Its columns are generated from PostgREST's OpenAPI schema, so a new database column shows up without UI work.

**Tested where it matters**
- Test suites cover the capability table, the cache-invalidation graph, the database relationships against the query keys, and RLS policies probed with forged claims (**35/35**).
- There are also API smoke tests and browser checks for the query cache and the admin grid.

## Stack

| Layer | Tech |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, MUI 7 and MUI X DataGrid, TanStack Query 5 |
| Data | Supabase Postgres 17, PostgREST, row-level security, SQL functions, `pg_trgm` |
| Auth | Supabase Auth with Google Workspace OAuth and a domain allow-list |
| Reports | Client-side PDF (jsPDF), CSV export |
| Ops | Vercel, LogRocket, Node test runner, Puppeteer |
| Phase 1 | React, Redux, Node.js/Express, MySQL |

## What I learned

1. **Ship on the tool people will adopt, then migrate.** Airtable got crews filing entries in weeks. Postgres made the numbers trustworthy. Doing it in the other order would have meant a perfect system nobody used.
2. **Put the rules in one place and enforce them in every layer.** Once roles live in a single table, adding a seat or changing what a PM can see is a one-line change that the database itself enforces.
3. **Aggregate in SQL.** Moving totals out of the application and into SQL functions made dashboards faster and turned "why is this number different?" into a query anyone can read.
4. **Requirements show up through use.** Biweekly releases let operations turn "are jobs profitable?" into specific reports after they had seen working ones.

---

Built Oct 2024 – present at Jacqueline Construction (Wylie, TX) by **Muhammad Talha (TJ)**. Happy to talk through field-operations software, Postgres RLS or migrations off Airtable.
