<div align="center">

<img src="docs/media/orbit-banner.svg" alt="Orbit: Employee Lifecycle Portal" width="900">

**One portal for the whole employee journey, from first day to last.**<br>
HR onboards people, approves leave and weekly timesheets, and runs exits.<br>
Employees log time, book leave and track their own checklists.

![Java 21](https://img.shields.io/badge/Java-21-1e2430?style=flat-square&labelColor=f2c744)
![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot-4-1e2430?style=flat-square&labelColor=f2c744)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-UI-1e2430?style=flat-square&labelColor=f2c744)
![MySQL 8](https://img.shields.io/badge/MySQL-8%20%2B%20Flyway-1e2430?style=flat-square&labelColor=f2c744)
![Spring Security](https://img.shields.io/badge/Spring%20Security-sessions%20%2B%20roles-1e2430?style=flat-square&labelColor=f2c744)

<img src="docs/media/hero.gif" alt="A weekly time card fills up hour by hour and is stamped Approved" width="900">

[See it working](#see-it-working) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Reference](#reference)

</div>

---

## See it working

### Sign in
Your account's role decides where you land, not the side you click. Password fields have show/hide and a Caps Lock warning.

<img src="docs/media/login.gif" alt="Split sign-in for the People team and employees" width="100%">

### HR overview
What needs attention today: leave to decide, timesheets to approve, resignations and new joiners.

<img src="docs/media/hr-dashboard.gif" alt="HR overview dashboard" width="100%">

### Weekly timesheet
Pick a project, log hours, submit the week. The server enforces the rules: quarter-hour steps, at most 24 h a day, no future dates.

<img src="docs/media/timesheet.gif" alt="Employee logging hours on the weekly time card" width="100%">

### Review, approve, export
HR approves with an optional note or sends the week back with a reason, then exports the week to CSV for payroll.

<img src="docs/media/approval.gif" alt="HR approving a timesheet" width="100%">

### Leave
Balances, holidays and one approval queue. The balance is deducted when HR approves.

<img src="docs/media/leave.gif" alt="Applying for leave and HR approving it" width="100%">

### Offboarding
HR can't complete the exit until every clearance task is done. Then sign-in is switched off.

<img src="docs/media/offboarding.gif" alt="Exit clearance and completing a separation" width="100%">

### Dark mode
Follows the system setting or your choice, with no light flash on load.

<img src="docs/media/dark-mode.gif" alt="Switching to dark mode" width="100%">

> Every name, email and number in these clips is made-up demo data. For a click-through tour of every phase, open [`docs/portal-walkthrough.html`](docs/portal-walkthrough.html) in a browser.

---

## How it works

<div align="center">
<img src="docs/media/request-flow.svg" alt="Animated diagram: a request goes from the browser through Spring Security, the controller, the service and JPA to MySQL, and back" width="900">
</div>

The things worth knowing:

- **Security runs first.** Form login with BCrypt passwords and server-side sessions (one session per user). CSRF is enabled. URL rules by role, plus `@PreAuthorize` on services. New accounts must change their temporary password before they can do anything else (`MustChangePasswordFilter`).
- **You can't act as someone else.** Employee self-service always gets the user from `CurrentUserService`, never from an id in the request.
- **The database schema is versioned.** Flyway migrations `V1`–`V7` own every table, and Hibernate only *validates* the schema (`ddl-auto: validate`).
- **Errors depend on who asked.** Browser pages get a styled 404/400 page (`UiExceptionHandler`). API calls get JSON `ApiErrorResponse` with `400 / 401 / 403 / 404 / 409 / 422` (`GlobalExceptionHandler`).
- **Every important action is recorded.** Logins, lifecycle changes, approvals and balance updates go to `audit_log`. Email is optional and off by default. A mail outage never rolls back a business transaction.

<div align="center">
<img src="docs/media/lifecycle.svg" alt="Animated state machine: ONBOARDING to ACTIVE to NOTICE_PERIOD to EXITED" width="900">
<br><br>
<img src="docs/media/workflows.svg" alt="Animated approval flows for timesheets and leave" width="900">
</div>

<details>
<summary><b>The exact rules</b> (onboarding, leave, offboarding, timesheets)</summary>

1. **Onboarding.** Creating an employee sets `ONBOARDING`, creates a linked login with a 12-character temporary password (shown to HR once) and copies the onboarding task templates. When HR verifies the last task, the employee becomes `ACTIVE`.
2. **Leave.** Only Mon–Fri count, and holidays are skipped. The request is blocked for an overlap (`409`), not enough balance (`422`), a past start date, a span across two years, or HR approving their own leave (`403`). Approval updates the request and deducts the balance in one `@Transactional`. Rejection needs a comment.
3. **Offboarding.** Only `ACTIVE` employees with no open requests can resign. When HR accepts, the employee moves to `NOTICE_PERIOD` and exit tasks are created. Withdrawing the resignation goes back to `ACTIVE`. Completing needs zero pending exit tasks. It then sets `EXITED` and disables the login, ends active sessions and cancels pending leave, all in one go. Records are never hard-deleted.
4. **Timesheets.** Hours go in quarter-hour steps, at most 24 h a day, with no future dates. Each entry has a work location (`ON_SITE` / `WFH`) and a billing type (`MONETIZED` / `NON_MONETIZED`). A week goes `DRAFT → SUBMITTED → APPROVED`, or `REJECTED` with a required comment and then resubmitted. HR manages the projects (charge codes) and gets a weekly roll-up and a payroll CSV export.

</details>

---

## Quick start

**You need:** JDK 21, MySQL 8 on `localhost:3306` (the `employee_db` database is created automatically), and nothing else. The Maven wrapper is included.

**1. Set the first HR account.** There are no built-in credentials. If no HR account exists yet, the app refuses to start without these:

```powershell
$env:DEFAULT_HR_EMAIL = "you@example.com"; $env:DEFAULT_HR_PASSWORD = "<choose-a-strong-password>"   # 8+ characters
```

**2. Run it** from `managment/`:

```bash
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

**3. Open** <http://localhost:8080/login> and sign in with that HR account. You can unset the two variables once the account exists.

**Tests** run on in-memory H2 in MySQL mode, with the same Flyway migrations: `./mvnw test`

---

## Reference

<details>
<summary><b>Configuration</b> (environment variables)</summary>

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `SERVER_PORT` | `8080` | HTTP port |
| `DB_URL` | `jdbc:mysql://localhost:3306/employee_db?...` | MySQL connection string |
| `DB_USERNAME` / `DB_PASSWORD` | `root` / `password` | MySQL credentials |
| `SEED_HR_ENABLED` | `true` | Create the first HR account if none exists |
| `DEFAULT_HR_EMAIL` / `DEFAULT_HR_PASSWORD` | *(none, required on first start)* | First HR account (password 8+ characters) |
| `APP_BRAND_NAME` / `APP_BRAND_TAGLINE` | `Orbit` / `Employee Lifecycle Portal` | Name shown in titles, sidebar and login |
| `APP_MAIL_ENABLED` | `false` | Turn on email notifications |
| `APP_MAIL_FROM` | `no-reply@orbit.local` | Sender address |
| `MAIL_HOST` / `MAIL_PORT` | `localhost` / `1025` | SMTP server |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | *(empty)* | SMTP credentials |
| `MAIL_SMTP_AUTH` / `MAIL_SMTP_STARTTLS` | `false` | SMTP auth and STARTTLS |

</details>

<details>
<summary><b>Roles</b></summary>

| Role | Can do | Lands on |
| :--- | :--- | :--- |
| `HR` | Dashboard, employee directory and soft exit, timesheet approvals, roll-up and CSV, projects, leave queue, holidays, leave types and balances, onboarding and exit templates, audit trail | `/ui/hr/dashboard` |
| `EMPLOYEE` | Own dashboard, weekly timesheet, profile (phone only), leave balances and requests, onboarding tasks, resignation and exit tasks | `/ui/me/dashboard` |

</details>

<details>
<summary><b>UI routes and REST API</b></summary>

**Shared:** `GET /login`, `GET /dashboard` (redirects by role), `GET|POST /change-password`, `POST /logout`, `GET /api/csrf`.

**HR** (`/ui/hr/**` and `/api/hr/**`, `ROLE_HR`)

| Area | Web UI | REST API |
| :--- | :--- | :--- |
| Dashboard & audit | `/dashboard`, `/audit-logs` | `GET /dashboard`, `GET /audit-logs` |
| Employees | `/employees`, `/employees/new`, `/employees/{id}`, `/employees/{id}/edit`, `POST .../status`, `POST .../deactivate` | `GET/POST /employees`, `GET/PUT/DELETE /employees/{id}`, `GET /employees/search` |
| Leave & calendar | `/holidays`, `/leave-types`, `/leave-balances/allocate`, `/leave-balances/bulk-grant`, `/leaves`, `POST /leaves/{id}/approve\|reject` | `CRUD /holidays`, `CRUD /leave-types`, `GET/PUT /leave-balances`, `POST /leave-balances/bulk-grant`, `GET /leave-requests`, `POST /leave-requests/{id}/approve\|reject` |
| Onboarding | `/onboarding`, `/onboarding/employees/{employeeId}`, `POST /onboarding/tasks/{taskId}/complete\|verify`, `/onboarding/templates` | `CRUD /onboarding/templates`, `GET /onboarding/overview`, `GET /onboarding/employees/{employeeId}/tasks`, `POST /onboarding/tasks/{taskId}/complete\|verify` |
| Timesheets & projects | `/timesheets?week=`, `/timesheets/{id}`, `POST /timesheets/{id}/approve\|reject`, `/timesheets/export?week=`, `/projects`, `POST /projects/{id}/active` | `GET /timesheets?week=`, `GET /timesheets/{id}`, `POST /timesheets/{id}/approve\|reject`, `GET/POST /projects`, `PATCH /projects/{id}/active?value=` |
| Offboarding | `/separations`, `/separations/{id}`, `POST /separations/{id}/accept\|reject\|start-clearance\|complete`, `/separations/templates` | `CRUD /exit-templates`, `GET /separations`, `GET /separations/{id}`, `POST /separations/{id}/accept\|reject\|start-clearance\|complete`, `POST /exit-tasks/{taskId}/complete\|verify` |

**Employee** (`/ui/me/**` and `/api/me/**`, `ROLE_EMPLOYEE`)

| Area | Web UI | REST API |
| :--- | :--- | :--- |
| Portal & account | `/dashboard`, `/profile`, `POST /profile/phone` | `GET /account`, `GET /dashboard`, `GET /profile` |
| Timesheet | `/timesheet?week=`, `POST /timesheet/entries`, `POST /timesheet/entries/{id}/delete`, `POST /timesheet/submit` | `GET /projects`, `GET /timesheet?week=`, `POST /timesheet/entries`, `DELETE /timesheet/entries/{id}`, `POST /timesheet/submit?week=` |
| Leave | `/leaves`, `POST /leaves/{id}/cancel` | `GET /holidays`, `GET /leave-types`, `GET /leave-balances`, `GET/POST /leaves`, `POST /leaves/{id}/cancel` |
| Onboarding | `/onboarding`, `POST /onboarding/tasks/{taskId}/complete` | `GET /onboarding/tasks`, `POST /onboarding/tasks/{taskId}/complete` |
| Separation | `/separation`, `POST /separation/{id}/withdraw`, `POST /separation/tasks/{taskId}/complete` | `GET/POST /separations`, `GET /separations/current`, `POST /separations/{id}/withdraw`, `POST /separations/tasks/{taskId}/complete` |

**Calling the API with curl.** CSRF stays on, so mutating calls (`POST`, `PUT`, `DELETE`) need the token:

```bash
# 1. Get a CSRF token and keep the session cookie
curl -c cookies.txt -u "$HR_EMAIL:$HR_PASSWORD" http://localhost:8080/api/csrf
# -> {"headerName":"X-CSRF-TOKEN","parameterName":"_csrf","token":"<TOKEN>"}

# 2. Send it back with the cookie
curl -b cookies.txt -u "$HR_EMAIL:$HR_PASSWORD" -H "Content-Type: application/json" \
  -H "X-CSRF-TOKEN: <TOKEN>" http://localhost:8080/api/hr/dashboard
```

Example requests and responses for the employee endpoints:
[create](docs/screenshots/post_employee.svg) ·
[list](docs/screenshots/get_all_employees.svg) ·
[get by id](docs/screenshots/get_employee_by_id.svg) ·
[update](docs/screenshots/put_update_employee.svg) ·
[delete](docs/screenshots/delete_employee.svg)

</details>

<details>
<summary><b>Database schema</b> (Flyway V1–V7 and ER diagram)</summary>

| Migration | Adds |
| :--- | :--- |
| `V1` | `employee` (self-referencing `manager_id`) |
| `V2` | `users` (optional 1:1 link to `employee`, so pure HR admins are possible) |
| `V3` | `holiday`, `leave_type` (3 seeded), `leave_balance`, `leave_request` |
| `V4` | `onboarding_task_template` (4 seeded), `onboarding_task` |
| `V5` | `separation_request`, `exit_task_template` (4 seeded), `exit_task` |
| `V6` | `audit_log` (`ON DELETE SET NULL` to `users`) |
| `V7` | `project` (`INT-BENCH`, `INT-LEARN` seeded), `timesheet` (one per employee and week), `timesheet_entry` |

```mermaid
erDiagram
    employee ||--o{ employee : "manager_id"
    employee ||--o| users : "employee_id"
    employee ||--o{ leave_balance : "employee_id"
    leave_type ||--o{ leave_balance : "leave_type_id"
    employee ||--o{ leave_request : "employee_id"
    leave_type ||--o{ leave_request : "leave_type_id"
    users ||--o{ leave_request : "reviewed_by"
    employee ||--o{ onboarding_task : "employee_id"
    users ||--o{ onboarding_task : "verified_by"
    employee ||--o{ separation_request : "employee_id"
    separation_request ||--o{ exit_task : "separation_request_id"
    employee ||--o{ exit_task : "employee_id"
    users ||--o{ exit_task : "verified_by"
    users ||--o{ audit_log : "actor_user_id"
    employee ||--o{ timesheet : "employee_id"
    users ||--o{ timesheet : "reviewed_by"
    timesheet ||--o{ timesheet_entry : "timesheet_id"
    project ||--o{ timesheet_entry : "project_id"

    employee {
        bigint employee_id PK
        int employee_code UK
        varchar first_name
        varchar last_name
        varchar email UK
        varchar phone_no
        varchar department
        varchar designation
        decimal salary
        date joining_date
        varchar status
        bigint manager_id FK
        date exit_date
    }
    users {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar role
        boolean enabled
        boolean must_change_password
        bigint employee_id FK
    }
    holiday {
        bigint id PK
        date holiday_date UK
        varchar name
    }
    leave_type {
        bigint id PK
        varchar name UK
        int yearly_quota
        boolean carry_forward
    }
    leave_balance {
        bigint id PK
        bigint employee_id FK
        bigint leave_type_id FK
        int leave_year
        int allocated
        int used
    }
    leave_request {
        bigint id PK
        bigint employee_id FK
        bigint leave_type_id FK
        date start_date
        date end_date
        int days
        varchar status
        bigint reviewed_by FK
    }
    onboarding_task_template {
        bigint id PK
        varchar title
        varchar owner
        int due_after_days
    }
    onboarding_task {
        bigint id PK
        bigint employee_id FK
        varchar title
        varchar owner
        varchar status
        date due_date
        bigint verified_by FK
    }
    separation_request {
        bigint id PK
        bigint employee_id FK
        date requested_last_day
        date approved_last_day
        varchar status
    }
    exit_task_template {
        bigint id PK
        varchar title
        varchar owner
        int due_after_days
    }
    exit_task {
        bigint id PK
        bigint employee_id FK
        bigint separation_request_id FK
        varchar title
        varchar owner
        varchar status
        date due_date
        bigint verified_by FK
    }
    audit_log {
        bigint id PK
        bigint actor_user_id FK
        varchar actor_email
        varchar action
        varchar entity_type
        bigint entity_id
        varchar details
        timestamp created_at
    }
    project {
        bigint id PK
        varchar code UK
        varchar name
        varchar client_name
        varchar default_billing_type
        boolean active
    }
    timesheet {
        bigint id PK
        bigint employee_id FK
        date week_start
        varchar status
        timestamp submitted_at
        bigint reviewed_by FK
        varchar reviewer_comment
    }
    timesheet_entry {
        bigint id PK
        bigint timesheet_id FK
        bigint project_id FK
        date work_date
        decimal hours
        varchar work_location
        varchar billing_type
        varchar description
    }
```

</details>

<details>
<summary><b>Code layout</b></summary>

```text
managment/src/main/java/employee/managment/
├── audit/          audit_log entity, AuditService, AuthAuditListener, HR audit UI/REST
├── auth/           SecurityConfig, MustChangePasswordFilter, user details, sessions, passwords
├── common/         shared enums, ApiErrorResponse, global + UI exception handlers
├── dashboard/      HR and employee dashboards, KPI summaries
├── employee/       Employee, EmployeeStatus, EmployeeService, HR + self-service controllers
├── leave/          holidays, leave types, balances, requests, WorkingDaysCalculator
├── notification/   EmailNotificationService (only when app.mail.enabled=true)
├── onboarding/     task templates, tasks, OnboardingService
├── separation/     separation requests, exit task templates and tasks, SeparationService
└── timesheet/      projects, timesheets, entries, TimesheetService, CSV export
```

UI: Thymeleaf templates with one stylesheet (`static/css/style.css`): graphite on steel with a signal-yellow accent, Bricolage Grotesque + Geist, Phosphor icons. The sidebar, theme toggle and the weekly time card are shared fragments (`fragments/navbar.html`, `fragments/timecard.html`). Password show/hide and the Caps Lock warning live in `static/js/orbit.js`.

</details>
