# Waya case studies

Work done as QA at a fintech company, shared with permission. **Everything is described at architecture level; no real data, credentials, names or internal figures are included.**

## 1. Engineering performance dashboard (n8n + PostgreSQL)
**Goal:** give leadership a live view of engineering delivery instead of manual spreadsheets.
**How:** a webhook triggers n8n, which calls KPI SQL functions in PostgreSQL, then a Code node assembles the results into an HTML dashboard page.
**Outcome:** one link shows current KPIs; no manual compiling.

## 2. Daily and month-end engineering reports
**Goal:** produce consistent daily and month-end performance reports quickly.
**How:** Python scripts turn the KPI data into charts and summary reports for the MD.
**Outcome:** repeatable reports with the same layout every period.

## 3. QA traceability matrices and test results reporting
**Goal:** prove every requirement/user story has test coverage and report results clearly.
**How:** per-product traceability matrices mapping user stories to test cases, plus a QA test results report (pass/fail/blocked, failed-test details) shared as a spreadsheet and an HTML report.
**Outcome:** visible coverage, clear status for stakeholders, and a defect trail.

## 4. AI QA testing agent
**Goal:** speed up UI test creation and execution.
**How:** built with an AI engineer; Playwright drives browser tests while an AI agent helps generate and maintain them.
**Outcome:** faster test authoring on merchant-dashboard flows (work in progress).
