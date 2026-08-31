# Jacqueline Construction: Job & Time Tracking Systems

A production full-stack system serving 50+ field and office staff, reducing manual reporting effort by **70%**.

## Problem Statement

Jacqueline Construction relied on manual time tracking and job status reporting across distributed field teams. Operations faced:
- **Scattered data** across spreadsheets, text messages, and phone calls
- **Labor cost analysis paralysis** — no way to quickly understand project margins
- **Reporting overhead** — 250+ hours annually lost to manual consolidation
- **Disconnection** between field reality and office planning

## Solution

Built an end-to-end job and time-tracking platform combining:
- **Real-time tracking** — crews log work directly from the field
- **Automated aggregation** — SQL queries transform raw data into operational intelligence
- **Labor analytics** — instant visibility into job costs, per-crew productivity, and project profitability
- **Biweekly release cycle** — rapid iteration responding to business feedback

## Technical Approach

### Architecture
- **Frontend:** React + Redux for consistent state across time tracking, job status, and reporting views
- **Backend:** Node.js + Express handling real-time data ingestion and aggregation
- **Database:** MySQL with relational modeling optimized for historical queries and trend analysis
- **Deployment:** Monitored for 100% uptime (crews depend on it daily)

### Key Technical Challenges

**1. Real-time Data Accuracy Under Pressure**
- Field crews work offline; syncing when connectivity returns
- Solution: Optimistic updates on client + server-side conflict resolution ensuring no data loss

**2. Labor Cost Aggregation at Scale**
- 50+ concurrent users across multiple jobs, tracking hours against multiple cost centers
- Solution: Materialized views in MySQL pre-computing daily labor costs; queries execute in <100ms

**3. Operational Translation**
- Operations team spoke in vague terms ("we want to know if jobs are profitable")
- Solution: Direct collaboration weekly; shipped working features instead of specifications, refined based on actual use

## Results & Impact

| Metric | Impact |
|--------|--------|
| Manual reporting effort | **70% reduction** |
| Annual hours saved | **250+ hours/year** |
| Time to labor cost insight | <5 min (was 2+ days manual) |
| Feature velocity | Biweekly releases shipping |
| Staff adoption | 50+ daily active users |

## Key Learnings

### 1. Business Requirements Emerge Through Use
Gathering requirements upfront doesn't work. Real needs emerge when people use a working system. Biweekly cycles meant operations could refine "we want to know profitability" into specific reports after seeing mock data.

### 2. SQL Aggregation Outperforms Application Logic
Initially tempted to aggregate in Node.js; pushing that logic to MySQL (with proper indexes) improved performance 10x and made debugging easier.

### 3. Field Teams Need Offline-First Design
Even with cell service improving, crews still enter data offline. Optimistic updates + background sync became the core architecture.

### 4. Small Teams Can Overcome Scope Creep Through Velocity
Every stakeholder had requests; shipping fast meant feedback arrived before scope exploded. No 6-month roadmaps — just what ships in 2 weeks.

## Tech Stack Summary

- **Frontend:** React, Redux, React Router, TailwindCSS
- **Backend:** Node.js, Express, middleware for auth/logging
- **Database:** MySQL with materialized views for performance
- **DevOps:** Docker for local dev/CI consistency; EC2 for production

## Contact & Questions

Built Oct 2024 – Present at Jacqueline Construction (Wylie, TX).  
Reach out to discuss full-stack product decisions, field operations software, or labor analytics challenges.
