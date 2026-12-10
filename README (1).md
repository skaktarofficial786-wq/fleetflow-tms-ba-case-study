# FleetFlow – Logistics & Fleet Management System

**A self-initiated Business Analyst case study.** Prepared by **SK Aktar Ali, Business Analyst**. FleetFlow is a proposed Transport Management System (TMS) for a manufacturer with about 50 transporters and 500 vehicles that currently runs on Excel, WhatsApp, phone calls and separate tracking tools.

> **Honesty note:** This is a simulated case study. All figures (vehicles, trips, baselines, targets, transporter names) and the model results come from simulated data and were not produced by a real implementation.

## Live dashboard

Open `index.html` in a browser, or publish it with GitHub Pages (steps below). It is a single self-contained file with an animated route map, KPI dashboard, a trip simulator that shows which business rule blocks a trip, and a Ctrl/⌘ + K command search.

The same page also holds the data lab: route delay heatmap, transporter quadrant, a delay-risk calculator (logistic regression), a growth what-if simulator, flowcharts and a 17-query SQL explorer. It needs an internet connection only for web fonts.

## The business problem

| Problem | Root cause | Impact |
|---|---|---|
| Vehicle details unavailable | Manual records | Operational delays |
| Tracking not active | Consent, device or app issues | No live visibility |
| Trips remain open | No closure follow-up | Poor trip records |
| POD unavailable | Manual document collection | Payment delays |
| Freight mismatch | Separate records | Financial discrepancies |

## What the BA delivered

| # | Document | Status |
|---|---|---|
| 01 | Project Charter | Done |
| 02 | Problem Statement | Done |
| 03 | Scope Document | Done |
| 04 | Stakeholder Analysis | Done |
| 05 | Stakeholder Interview Questionnaire | Done |
| 06 | Business Requirement Document (BRD) | Done |
| 07 | As-Is Process Flow | Done |
| 08 | Root Cause Analysis | Done |
| 09 | To-Be Process Flow | Planned |
| 10 | Functional Requirement Document (FRD) | Planned |
| 11 to 25 | NFRs, business rules, user stories, diagrams, SQL, Power BI, test cases, UAT, risks, Jira backlog, final presentation | Planned |

## Key business rules

- BR-116: tracking must not start without the required driver consent.
- BR-118: GPS failure and pending consent are separate statuses.
- BR-112 and BR-113: trip closure requires unloading confirmation and mandatory POD.
- BR-114: reopening a closed trip needs authorization and an audit record.

## Target KPIs (illustrative)

| KPI | Baseline | Target |
|---|---|---|
| Tracking coverage | 70% | 95% |
| On-time delivery | 80% | 95% |
| Trip closure delay | 20% | 6% |
| Document accuracy | 85% | 98% |

## Publish on GitHub Pages

1. Create a repository, for example `fleetflow-ba-case-study`.
2. Upload `index.html` and this `README.md`.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site appears at `https://<your-username>.github.io/fleetflow-ba-case-study/`.

## Suggested repository structure

```
fleetflow-ba-case-study/
├── index.html          # dashboard and trip simulator
├── README.md
├── docs/               # BRD, FRD, charter, stakeholder analysis (PDF)
├── diagrams/           # As-Is, To-Be, ER, architecture
├── analytics/          # schema_and_queries.sql, fleetflow_pipeline.py, fleetflow.db, csv/
├── sql/                # (optional) copy of the query file
├── powerbi/            # dashboards or screenshots
└── testing/            # test cases, defect log, UAT report
```

## Tools and methods

Prepared by SK Aktar Ali, Business Analyst.

Agile (Scrum), MoSCoW prioritisation, user stories with acceptance criteria, SQL, Excel, Power BI design, Jira backlog and UAT planning.
