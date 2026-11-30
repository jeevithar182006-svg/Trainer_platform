# Trainer Management Platform — Project Planning Document

**Source Requirements:** [instruction.txt](instruction.txt)  
**Target Stack:** Python, Flask, Flask-SQLAlchemy, Flask-WTF, SQLite, Jinja2, HTML5, CSS3, Bootstrap 5, Bootstrap Icons, Vanilla JS (+ optional Chart.js)

---

## 1. Project Overview & Objective

Build a responsive, server-rendered web application that enables an organization to manage **trainers, students, courses, training batches, session schedules, attendance, assessments/performance, notifications, and reports (with CSV export)** under strict role-based access control.

### Key Architectural Principles
- **Monolithic Server-Rendered Flask App:** All pages are rendered by Flask using **Jinja2** templates. No separate frontend application or API-only SPA.
- **Strict Technology Compliance:**
  - **Allowed:** Python 3.x, Flask, Flask-SQLAlchemy, Flask-WTF / WTForms, Werkzeug (password hashing), SQLite, HTML5, CSS3, Bootstrap 5 (CDN or local static), Bootstrap Icons, Vanilla JavaScript (only where necessary), Chart.js (optional for dashboard charts).
  - **Strictly Prohibited:** React, Angular, Vue.js, Next.js, Tailwind CSS, Material UI, jQuery, Node.js, or any other frontend framework/UI library.
- **Database Engine:** SQLite stored at `instance/trainer_management.db`.
- **Stage-Gated Delivery:** Built step by step with verification and confirmation after each major stage, providing complete, runnable, beginner-friendly code with zero placeholders or pseudocode.

---

## 2. User Roles & Permissions Matrix

| Module / Capability | Admin | Trainer | Student |
| :--- | :---: | :---: | :---: |
| **Authentication & Profile Settings** | Full (own profile) | Full (own profile) | Full (own profile) |
| **Dashboard** | Admin KPI & Activity View | Assigned Batches & Sessions View | Enrolled Courses, Schedule & Progress View |
| **Trainer Management** | Full CRUD, search, filter, deactivate | View own trainer profile | View assigned trainer details (read-only) |
| **Student Management** | Full CRUD, search, filter | View students in assigned batches | View own student profile only |
| **Course Management** | Full CRUD & trainer assignment | View assigned courses | View enrolled courses & syllabus |
| **Batch Management** | Full CRUD, assign trainers & students, capacity | View assigned batches & rosters | View own assigned batch(es) |
| **Schedule Management** | Full CRUD across all batches | Create/edit/manage schedules for assigned batches | View schedules for assigned batches |
| **Attendance Management** | View all attendance & reports | Mark/edit attendance (`Present`, `Absent`, `Late`) for assigned batches | View own attendance records & summary |
| **Performance & Assessments** | View all assessments & performance | Create assessments, record marks, feedback, strengths/weaknesses for assigned batches | View own marks, feedback & progress |
| **Reports & CSV Export** | Generate & export all 5 report types | View/export reports for assigned batches (optional scoped access) | Not permitted (403) |
| **Notifications & Announcements** | Create/broadcast & manage notifications | Create batch announcements & view notifications | View announcements & session reminders |

> **Security Rule:** Role checks must be enforced server-side on every route via decorators (e.g., `@login_required`, `@roles_required('admin')`), and trainers/students must additionally be scoped to their assigned batches/records to prevent horizontal privilege escalation.

---

## 3. System Architecture

The application follows Flask's **Model-View-Template (MVT)** architecture (modularized cleanly so `app.py` stays maintainable while honoring the exact project structure):

1. **Configuration Layer (`config.py`)**
   - Manages `SECRET_KEY`, `SQLALCHEMY_DATABASE_URI` (`sqlite:///trainer_management.db` inside `instance/`), `SQLALCHEMY_TRACK_MODIFICATIONS = False`, session cookie security settings, and pagination/upload defaults.
2. **Data & ORM Layer (`models.py`)**
   - Defines all 11 SQLAlchemy models, foreign keys, relationships, unique constraints, and helper properties (e.g., attendance percentage, batch current enrollment count).
3. **Application & Routing Layer (`app.py` + optional `routes/` or Blueprints if modularized, or cleanly sectioned route groups in `app.py` / helper modules)**
   - Registers extensions (`db`, `csrf`), auth decorators, Jinja2 context processors (e.g., unread notification count), error handlers (`403`, `404`, `500`), CLI/seed helper for demo data, and all module routes.
4. **Form & Validation Layer (`forms.py` or Flask-WTF classes / server validators)**
   - Handles CSRF protection, field type validation, required checks, email format, date range checks (`end_date >= start_date`), capacity limits, and duplicate checks.
5. **Presentation Layer (`templates/` & `static/`)**
   - `base.html` provides the shared Bootstrap 5 shell (sidebar, top navbar, flash messages, modal container, footer).
   - Role-specific dashboards and module templates extend `base.html`.
   - `static/css/style.css` holds custom theme variables, sidebar styling, card polish, and responsive tweaks.
   - `static/js/script.js` uses Vanilla JS for sidebar toggle on mobile, confirmation modal wiring, live table search/filter helpers, and optional Chart.js initialization.

---

## 4. Database Schema & Relationships

### Required Tables (11 Tables)

1. **`users` (`Users`)**
   - `id` (PK, Integer)
   - `username` (String, Unique, Not Null)
   - `email` (String, Unique, Not Null)
   - `password_hash` (String, Not Null)
   - `full_name` (String, Not Null)
   - `role` (String: `'admin' | 'trainer' | 'student'`, Not Null)
   - `is_active` (Boolean, Default `True`)
   - `created_at` (DateTime)
   - `updated_at` (DateTime)

2. **`trainers` (`Trainers`)**
   - `id` (PK, Integer)
   - `user_id` (FK -> `users.id`, Unique, Not Null)
   - `phone` (String)
   - `specialization` (String, Not Null)
   - `skills` (Text)
   - `experience_years` (Integer / Float)
   - `joining_date` (Date)
   - `qualification` (String)
   - `status` (String: `'Active' | 'Inactive'`, Default `'Active'`)
   - `bio` (Text, optional)

3. **`students` (`Students`)**
   - `id` (PK, Integer)
   - `user_id` (FK -> `users.id`, Unique, Not Null)
   - `phone` (String)
   - `address` (Text)
   - `date_of_birth` (Date, optional)
   - `enrollment_date` (Date, Not Null)
   - `guardian_contact` (String, optional)
   - `status` (String: `'Active' | 'Inactive' | 'Graduated'`, Default `'Active'`)

4. **`courses` (`Courses`)**
   - `id` (PK, Integer)
   - `title` (String, Unique/Not Null)
   - `code` (String, Unique, optional)
   - `description` (Text)
   - `duration` (String, e.g., `"12 Weeks"` or hours)
   - `syllabus` (Text)
   - `level` (String: `'Beginner' | 'Intermediate' | 'Advanced'`)
   - `trainer_id` (FK -> `trainers.id`, Nullable)
   - `is_active` (Boolean, Default `True`)
   - `created_at` (DateTime)

5. **`batches` (`Batches`)**
   - `id` (PK, Integer)
   - `name` (String, Unique, Not Null)
   - `course_id` (FK -> `courses.id`, Not Null)
   - `trainer_id` (FK -> `trainers.id`, Nullable)
   - `capacity` (Integer, Not Null)
   - `start_date` (Date, Not Null)
   - `end_date` (Date, Not Null)
   - `status` (String: `'Upcoming' | 'Ongoing' | 'Completed' | 'Cancelled'`, Default `'Upcoming'`)
   - `created_at` (DateTime)

6. **`batch_students` (`BatchStudents`)** — *Association table between Batches and Students*
   - `id` (PK, Integer)
   - `batch_id` (FK -> `batches.id`, Not Null)
   - `student_id` (FK -> `students.id`, Not Null)
   - `enrolled_at` (DateTime)
   - `status` (String: `'Active' | 'Dropped' | 'Completed'`, Default `'Active'`)
   - **Constraint:** `UniqueConstraint('batch_id', 'student_id')`

7. **`schedules` (`Schedules`)**
   - `id` (PK, Integer)
   - `batch_id` (FK -> `batches.id`, Not Null)
   - `trainer_id` (FK -> `trainers.id`, Not Null)
   - `session_date` (Date, Not Null)
   - `start_time` (Time, Not Null)
   - `end_time` (Time, Not Null)
   - `topic` (String, Not Null)
   - `description` (Text, optional)
   - `mode` (String: `'Online' | 'Classroom'`, Default `'Classroom'`)
   - `location_or_link` (String, Not Null)
   - `status` (String: `'Scheduled' | 'Completed' | 'Cancelled'`, Default `'Scheduled'`)

8. **`attendance` (`Attendance`)**
   - `id` (PK, Integer)
   - `schedule_id` (FK -> `schedules.id`, Not Null)
   - `batch_id` (FK -> `batches.id`, Not Null)
   - `student_id` (FK -> `students.id`, Not Null)
   - `marked_by` (FK -> `users.id`, Not Null)
   - `date` (Date, Not Null)
   - `status` (String: `'Present' | 'Absent' | 'Late'`, Not Null)
   - `remarks` (String, optional)
   - `marked_at` (DateTime)
   - **Constraint:** `UniqueConstraint('schedule_id', 'student_id')` (prevents duplicate attendance for the same session & student)

9. **`assessments` (`Assessments`)**
   - `id` (PK, Integer)
   - `title` (String, Not Null)
   - `batch_id` (FK -> `batches.id`, Not Null)
   - `course_id` (FK -> `courses.id`, Not Null)
   - `trainer_id` (FK -> `trainers.id`, Not Null)
   - `assessment_type` (String: `'Quiz' | 'Assignment' | 'Project' | 'Exam'`)
   - `max_marks` (Float, Not Null)
   - `assessment_date` (Date, Not Null)
   - `description` (Text)

10. **`performance` (`Performance`)**
    - `id` (PK, Integer)
    - `assessment_id` (FK -> `assessments.id`, Not Null)
    - `student_id` (FK -> `students.id`, Not Null)
    - `batch_id` (FK -> `batches.id`, Not Null)
    - `marks_obtained` (Float, Not Null)
    - `grade` (String, optional)
    - `feedback` (Text)
    - `strengths` (Text)
    - `weaknesses` (Text)
    - `recorded_by` (FK -> `users.id`, Not Null)
    - `recorded_at` (DateTime)
    - **Constraint:** `UniqueConstraint('assessment_id', 'student_id')`

11. **`notifications` (`Notifications`)**
    - `id` (PK, Integer)
    - `title` (String, Not Null)
    - `message` (Text, Not Null)
    - `notification_type` (String: `'Session' | 'Announcement' | 'Update' | 'Alert'`)
    - `target_role` (String: `'all' | 'admin' | 'trainer' | 'student'`, Default `'all'`)
    - `user_id` (FK -> `users.id`, Nullable — for user-specific alerts)
    - `batch_id` (FK -> `batches.id`, Nullable — for batch-specific updates)
    - `created_by` (FK -> `users.id`, Not Null)
    - `is_read` (Boolean, Default `False`)
    - `created_at` (DateTime)

### Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o| TRAINERS : "has profile"
    USERS ||--o| STUDENTS : "has profile"
    USERS ||--o{ NOTIFICATIONS : "creates/receives"
    TRAINERS ||--o{ COURSES : "assigned to"
    TRAINERS ||--o{ BATCHES : "leads"
    COURSES ||--o{ BATCHES : "runs as"
    BATCHES ||--o{ BATCH_STUDENTS : "enrolls"
    STUDENTS ||--o{ BATCH_STUDENTS : "joins"
    BATCHES ||--o{ SCHEDULES : "has"
    TRAINERS ||--o{ SCHEDULES : "teaches"
    SCHEDULES ||--o{ ATTENDANCE : "records"
    STUDENTS ||--o{ ATTENDANCE : "has"
    BATCHES ||--o{ ASSESSMENTS : "evaluates"
    COURSES ||--o{ ASSESSMENTS : "covers"
    TRAINERS ||--o{ ASSESSMENTS : "creates"
    ASSESSMENTS ||--o{ PERFORMANCE : "scores"
    STUDENTS ||--o{ PERFORMANCE : "achieves"
```

---

## 5. Project Folder Structure

Based on the required layout in [instruction.txt](instruction.txt), expanded to cover all 12 core modules cleanly:

```text
trainer_management/
├── app.py                      # Flask application entry point, routes, auth decorators, CLI/seed
├── config.py                   # Configuration classes (Config, DevelopmentConfig)
├── models.py                   # All 11 SQLAlchemy database models & relationships
├── forms.py                    # Flask-WTF / WTForms validation classes (if using Flask-WTF)
├── seed.py                     # Demo data generator (admin, trainers, students, courses, batches, etc.)
├── requirements.txt            # Pinned Python packages (Flask, Flask-SQLAlchemy, Flask-WTF, etc.)
├── instance/
│   └── trainer_management.db   # SQLite database (auto-created on first run)
├── templates/
│   ├── base.html               # Master layout (sidebar, top navbar, flash alerts, footer)
│   ├── login.html              # Login page
│   ├── register.html           # Registration page
│   ├── admin_dashboard.html    # Admin overview + KPIs + attendance stats + recent activity
│   ├── trainer_dashboard.html  # Trainer assigned batches, upcoming sessions & quick actions
│   ├── student_dashboard.html  # Student courses, trainer info, schedule, attendance & progress
│   ├── trainers/               # list.html, create.html, edit.html, view.html
│   ├── students/               # list.html, create.html, edit.html, view.html
│   ├── courses/                # list.html, create.html, edit.html, view.html
│   ├── batches/                # list.html, create.html, edit.html, view.html (manage roster)
│   ├── schedules/              # list.html, create.html, edit.html
│   ├── attendance/             # list.html, mark.html, report.html
│   ├── performance/            # assessments.html, assessment_form.html, record_marks.html, student_progress.html
│   ├── notifications/          # list.html, create.html
│   ├── reports/                # index.html, trainer_report.html, student_report.html, course_report.html, batch_report.html, attendance_summary.html
│   ├── profile/                # settings.html, change_password.html
│   └── errors/                 # 403.html, 404.html, 500.html
└── static/
    ├── css/
    │   └── style.css           # Custom Bootstrap 5 theme, sidebar, cards, print/responsive styles
    ├── js/
    │   └── script.js           # Vanilla JS: sidebar toggle, modal delete wiring, table filters, charts
    └── images/
        └── default_avatar.png  # Default profile avatar / brand logo
```

---

## 6. Module-by-Module Functional Specification

1. **Authentication & Authorization**
   - Password hashing via `werkzeug.security.generate_password_hash` and `check_password_hash`.
   - Login with email or username; role-based redirect after login (`/admin/dashboard`, `/trainer/dashboard`, `/student/dashboard`).
   - Registration defaults to `Student` (or controlled role selection/admin creation for trainers to keep production semantics secure).
   - Session management with permanent/timeout handling and inactive-user check (`is_active == True`).
   - Logout clears session and redirects to `/login`.

2. **Role-Specific Dashboards**
   - **Admin Dashboard:** Summary KPI cards (Total Trainers, Total Students, Total Courses, Active Batches), Upcoming Sessions table, Attendance Statistics (Present/Absent/Late breakdown + optional Chart.js bar/doughnut chart), Recent Activities feed, Quick-action buttons.
   - **Trainer Dashboard:** Assigned Batches count & list, Today/Upcoming Sessions with quick "Mark Attendance" button, Pending Assessments, Recent Student Activity.
   - **Student Dashboard:** Enrolled Courses & Batch info, Assigned Trainer card, Upcoming Sessions with meeting link/classroom, Attendance percentage progress bar, Recent Assessment marks & feedback, Unread Notifications.

3. **Trainer Management (Admin)**
   - List with search (name/email/skills) and filters (specialization, status: Active/Inactive).
   - Create trainer (creates linked `User` with role `'trainer'` + `Trainer` profile).
   - Edit trainer details, view detailed profile (assigned courses & batches), soft-deactivate/reactivate trainer.

4. **Student Management (Admin + Trainer read-only for assigned)**
   - List with search (name/email/phone) and filters (batch, status).
   - Create student (creates linked `User` with role `'student'` + `Student` profile, optional initial batch enrollment respecting capacity).
   - Edit student details, view full student card (batches, attendance %, assessment history).

5. **Course Management**
   - Create, edit, view, and delete/archive courses.
   - Fields: name/title, description, duration, syllabus (structured text or module outline), level (`Beginner`/`Intermediate`/`Advanced`), assigned primary trainer.
   - Guard deletion if active batches reference the course (show friendly warning or soft-deactivate).

6. **Batch Management**
   - Create/edit batches tied to a course and trainer, with `capacity`, `start_date`, `end_date`, `status`.
   - Assign/remove students via `BatchStudents` with real-time capacity enforcement (`enrolled_count < capacity`).
   - Validation: `end_date >= start_date`, capacity >= current active enrollments.

7. **Schedule Management**
   - Create/edit/cancel sessions tied to a batch and trainer: `session_date`, `start_time`, `end_time`, `topic`, `mode` (`Online`/`Classroom`), `location_or_link`.
   - Validation: `end_time > start_time`; optional trainer double-booking check on overlapping date/time.
   - Auto-create or display upcoming session notifications.

8. **Attendance Management**
   - Trainer selects an assigned batch and session (`Schedule`) to mark every enrolled student as `Present`, `Absent`, or `Late` with optional remarks in one bulk form submission.
   - Updates existing records cleanly if re-submitted for the same session (`UniqueConstraint('schedule_id', 'student_id')`).
   - Admins view organization-wide attendance reports filtered by batch, trainer, student, or date range.

9. **Performance Tracking**
   - Trainers/Admins create `Assessments` for a batch/course (`Quiz`, `Assignment`, `Project`, `Exam`, `max_marks`, `assessment_date`).
   - Record/update per-student `Performance`: `marks_obtained` (validated `0 <= marks <= max_marks`), auto-calculated percentage/grade, `feedback`, `strengths`, `weaknesses`.
   - Student progress page displays chronological scores, average %, and qualitative feedback.

10. **Reports & CSV Export**
    - Dedicated report views + `?export=csv` (or `/reports/<type>/export`) returning `text/csv` with `Content-Disposition: attachment`:
      1. **Trainer Report:** Trainer details, specialization, assigned courses/batches, total sessions delivered.
      2. **Student Report:** Student details, enrolled batches, attendance %, average assessment score.
      3. **Course Report:** Course metadata, assigned trainer, batch count, enrolled students count.
      4. **Batch Report:** Batch capacity vs. enrolled count, dates, status, trainer, completion rate.
      5. **Attendance Summary:** Filterable by batch/date range showing Present, Absent, Late counts and attendance %.

11. **Notifications**
    - Displays upcoming sessions (next 48h/7d), admin/trainer announcements, and important updates.
    - Top navbar bell badge showing unread/active notification count.
    - Mark-as-read action and admin/trainer announcement composer.

12. **Profile Settings**
    - Any logged-in user can update basic profile info (name, phone/bio/address depending on role) and change password (requires verifying current password + matching new password).

---

## 7. UI/UX Design Plan (Bootstrap 5 + Bootstrap Icons)

- **Layout Shell (`base.html`):**
  - Fixed/collapsible left sidebar (`250px` on desktop, Bootstrap Offcanvas drawer on tablet/mobile) with role-aware navigation links and active-state highlighting.
  - Top navigation bar with page title/breadcrumb, notification bell dropdown, and user profile menu (Profile Settings, Logout).
- **Visual System:**
  - Clean slate/indigo corporate palette (`#0f172a` sidebar, `#4f46e5` primary accent, `#f8fafc` content background, `#ffffff` cards with subtle borders/shadows).
  - Consistent typography (system UI / Google Fonts `Inter` fallback), generous spacing (`p-4`, `g-3`), semantic status badges (`bg-success`, `bg-warning`, `bg-danger`, `bg-secondary`).
- **Components:**
  - KPI stat cards with Bootstrap Icons.
  - Responsive tables (`table-responsive`, hover rows, action dropdowns/buttons).
  - Reusable delete/deactivate confirmation modal driven by Vanilla JS `data-*` attributes.
  - Dismissible Bootstrap alerts for Flask `flash()` messages (`success`, `danger`, `warning`, `info`).

---

## 8. Step-by-Step Implementation Plan

Following the development sequence in [instruction.txt](instruction.txt), with confirmation checkpoints after each major stage:

### Stage 1: Architecture, Folder Structure & Environment Setup
- Create the complete `trainer_management/` directory tree and placeholder structure.
- Author `requirements.txt` (`Flask`, `Flask-SQLAlchemy`, `Flask-WTF`, `WTForms`, `email-validator`, `Werkzeug`).
- Author `config.py` and verify virtual environment setup + `pip install -r requirements.txt` on Windows/VS Code.
- **Checkpoint 1:** Confirm folder layout and package installation.

### Stage 2: Database Models & Seed Data
- Implement all 11 SQLAlchemy models, constraints, and relationships in `models.py`.
- Initialize `app.py` with SQLAlchemy + automatic `instance/trainer_management.db` table creation.
- Create `seed.py` with realistic demo records (1 Admin, 3 Trainers, 8 Students, 4 Courses, 4 Batches, BatchStudents, Schedules, Attendance, Assessments, Performance, Notifications).
- **Checkpoint 2:** Run DB creation & seeding; verify all 11 tables and relationships.

### Stage 3: Base Layout, Authentication & Role Dashboards
- Build `base.html`, `static/css/style.css`, `static/js/script.js`, and error templates (`403.html`, `404.html`, `500.html`).
- Implement `login.html`, `register.html`, password hashing, session handling, and `@login_required` / `@roles_required` decorators.
- Build `admin_dashboard.html`, `trainer_dashboard.html`, and `student_dashboard.html` with live DB metrics.
- **Checkpoint 3:** Test login/logout/registration and verify role redirects & access guards.

### Stage 4: Core Entity Management (Trainers, Students, Courses, Batches)
- Build forms, routes, and templates for:
  - `trainers/` (list with search/filter, create, edit, view, deactivate/activate)
  - `students/` (list with search/filter, create, edit, view)
  - `courses/` (list, create, edit, view, delete)
  - `batches/` (list, create, edit, view, assign trainer, enroll/remove students with capacity validation)
- **Checkpoint 4:** Verify all CRUD operations, search/filter queries, and capacity/date validations.

### Stage 5: Operational Modules (Schedules, Attendance, Performance)
- Build `schedules/` (CRUD sessions, time validation, trainer/batch scoping).
- Build `attendance/` (bulk mark Present/Absent/Late per schedule, admin attendance view).
- Build `performance/` (create assessments, record student marks/strengths/weaknesses/feedback, student progress view).
- **Checkpoint 5:** Verify trainer-scoped attendance marking, duplicate-prevention, and student progress visibility.

### Stage 6: Reporting, CSV Export, Notifications & Profile Settings
- Build `reports/` (Trainer, Student, Course, Batch, Attendance Summary) with filter forms and downloadable CSV export.
- Build `notifications/` (upcoming session alerts, announcements, mark-as-read).
- Build `profile/` (update profile details and secure password change).
- **Checkpoint 6:** Test CSV downloads, notification badges, and profile/password updates.

### Stage 7: End-to-End Verification, Security Audit & Run Guide
- Execute full CRUD + RBAC permission test matrix across Admin, Trainer, and Student accounts.
- Verify responsive layouts on desktop, tablet, and mobile viewports.
- Document exact Windows + VS Code setup and run commands (`python -m venv venv`, `venv\Scripts\activate`, `pip install -r requirements.txt`, `python seed.py`, `python app.py`).

---

## 9. Verification & Testing Matrix

| Test Area | What to Verify |
| :--- | :--- |
| **RBAC Enforcement** | Student accessing `/trainers/create` or `/reports/` receives `403 Forbidden`; Trainer cannot edit batches/schedules not assigned to them. |
| **Form & Business Validation** | Duplicate email/username rejected; `end_date < start_date` rejected; enrolling beyond batch `capacity` blocked; `marks_obtained > max_marks` rejected. |
| **Data Integrity** | Re-marking attendance for the same `(schedule_id, student_id)` updates rather than duplicates; deactivating a trainer preserves historical batch/course records. |
| **CSV Exports** | Each of the 5 reports downloads valid UTF-8 CSV with headers and filtered rows. |
| **UI Responsiveness** | Sidebar collapses into offcanvas on mobile; tables scroll cleanly inside `.table-responsive`; zero console errors and zero prohibited libraries. |
