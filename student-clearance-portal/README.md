# Student Clearance Portal (n8n)

A final-year student clearance system built as a real, working web app entirely in n8n. Students submit a request, four offices approve or decline in sequence, and everyone sees live status.

## The problem
Clearance is normally paper-based: a student carries a form between the Library, Hostel, Department and Bursary. It is slow, easy to lose, and nobody can see where a request is stuck.

## How it works
1. **Request form** - the student fills a form (name, matric number, email, department). A reference like `CLR-<timestamp>` is generated and the request is saved with the Library set to *Pending*.
2. **Office desk** (private link, protected by a key) - each office sees its pending requests and presses **Approve** or **Decline** (with a reason). Approval moves the request to the next office: Library -> Hostel -> Department -> Bursary. Final approval marks the student **Cleared**.
3. **Student status page** - students look up their reference and see each office's status and any decline reason.
4. **Overview** - management sees counts of in-progress, cleared and declined requests.

## Architecture
| Workflow file | Role |
|---|---|
| `01-live-pages.json` | Serves the portal HTML (student, office, overview views) and checks the office key |
| `02-decisions.json` | Handles Approve/Decline, updates the record, advances to the next office |
| `03-request-form.json` | Form trigger that creates the request |
| `00-starter-email-approval-version.json` | Earlier version using email + Wait-for-approval nodes (needs an SMTP credential) |

Data lives in one n8n **data table**, `clearance_requests`, with columns: `reference, student_name, matric_no, student_email, department, library_status, hostel_status, department_status, bursary_status, overall_status, decline_reason, submitted_at, cleared_at`.

Status values: `Not started`, `Pending`, `Approved`, `Declined`. Overall: `In progress`, `Cleared`, `Declined by <Office>`.

## Set it up
1. In n8n create a data table `clearance_requests` with the columns above.
2. Import the three workflows from `workflows/` and point the data-table nodes at your table (replace `YOUR_DATA_TABLE_ID`).
3. Replace `YOUR_OFFICE_KEY` (office-desk password), `YOUR-INSTANCE.app.n8n.cloud` (your n8n address) and `YOUR_FORM_WEBHOOK_ID` (shown on the form trigger's production URL).
4. Publish all three workflows.
5. Open `https://YOUR-INSTANCE.app.n8n.cloud/webhook/clearance-portal` for the main portal and add `?key=YOUR_OFFICE_KEY` for the office desk.

## Possible next steps
Email notifications to students and officers (SMTP), a proper login for offices instead of a shared key, and an audit log.
