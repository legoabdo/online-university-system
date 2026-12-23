# Online University System

A working full-stack web application for **students, instructors and administrators**, built from the attached SRS, Use-Case, Class and Sequence diagrams.

## ⚠️ Read first: stack differences from the brief

The build environment had **no .NET SDK, no PostgreSQL/SQL Server and no npm registry access**, so the preferred stack could not be compiled or run there. Rather than ship untested code, the closest functional stack was used (the SRS itself allows "ASP.NET Core / Node.js"):

| Requested | Delivered | Notes |
|---|---|---|
| ASP.NET Core + EF Core | **Node.js 22 + TypeScript** (run natively, zero dependencies) | Same layering: routes → services → persistence. |
| PostgreSQL / SQL Server | **SQLite** (`node:sqlite`) with versioned SQL migrations | Schema uses only portable SQL (FKs, CHECK, UNIQUE, indexes) and ports to PostgreSQL with small type changes. |
| React + TS + Vite + Tailwind + TanStack Query + Lucide | **Vanilla ES-module SPA**, hand-written CSS design system, inline Lucide-style SVG icons | No build step. **Not React/Tailwind.** |
| Argon2id / bcrypt | **scrypt** (memory-hard, built into Node) | Documented deviation from NFR-04. |
| Swagger UI | **OpenAPI 3 JSON generated from the live route table** + a simple docs page | `/openapi.json`, `/api-docs`. |

An ASP.NET Core/EF Core port was **not** produced (it could not be tested here).

## Run it

Requires **Node.js ≥ 22.18** (no `npm install` needed).

```bash
cp .env.example .env        # optional; defaults work
npm start                   # http://localhost:3000  (creates DB + demo data on first run)
npm run seed                # wipe and reload demo data
npm test                    # 119 end-to-end API tests on a temporary database
```

Data lives in `data/` (SQLite file, uploads, auto-generated signing secret). It is git-ignored.

## Demo accounts

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@ous.edu` | `Admin@12345` |
| Instructor (Mathematics) | `omar.fathy@ous.edu` | `Instructor@123` |
| Instructor (Computer Science) | `sara.hassan@ous.edu` | `Instructor@123` |
| Instructor (Business) | `laila.nour@ous.edu` | `Instructor@123` |
| Student (CS101 completed, certificate) | `ahmed.ali@lum.edu.eg` | `Student@123` |
| Student (failed CS101 — prerequisite test) | `youssef.adel@lum.edu.eg` | `Student@123` |
| Student (financial hold — enrollment blocked) | `fady.nabil@lum.edu.eg` | `Student@123` |

Seeded edge cases: **CS250** is full (waitlist), **BU210** has a closed registration window, **CS201/BU101** are paid, **CS301** is an unpublished draft, `OUS-DEMO-CERT-0001` is a valid certificate code.

## What is implemented (mapped to the SRS)

- **Auth** — register (institutional email, duplicate check), login, lock after 5 failures for 15 min, remember-me, forgot/reset password, role redirects, active/inactive check.
- **Student** — dashboard with charts, searchable/filterable catalog, enrollment per the sequence diagram (availability → prerequisites → registration window → financial hold → confirm), waitlist with auto-promotion, learning space (modules, lessons, materials, progress), assignment submission with versions and late tagging, exams (timer, answers never sent to client), grades + GPA, payments, certificates.
- **Instructor** — dashboard, own courses only, modules/lessons CRUD, material upload/edit/delete, assignments (draft/publish, deadline, max score, late policy, reference file), grading with feedback and late penalty, exams with auto-grading, announcements, live-session scheduling, finalize course grades.
- **Admin** — dashboard + pending tasks, users (search/filter/create/edit/activate/deactivate/roles), courses (create/edit/publish/assign instructor/capacity/prerequisites with cycle detection/archive; courses with students can't be deleted — archive offered, as in the SRS), audit log.
- **Cross-cutting** — notifications (center, unread count, read/read-all), toasts, confirmation dialogs, skeletons, empty/error states, responsive collapsible sidebar, breadcrumbs, keyboard-accessible modals.

### Decisions where the documents were inconsistent
- SRS names both MySQL and PostgreSQL → SQLite delivered (see above).
- Class diagram links *Enrollment → Assignment*; modelled correctly as *Course → Assignment* with submissions linked to student + assignment.
- Added entities not in the diagram: Submission, Grade, Material, Notification, Payment, AuditLog, VirtualSession, Announcement, ExamQuestion/Attempt.
- Passing mark 60 % (used for prerequisites and certificates). Final grade = mean percentage of graded assignments and exams. GPA on a 4.0 scale, credit-weighted.
- Late penalty is per assignment (default 10 %); grades store both raw and penalty-adjusted score.

## Security
scrypt password hashing; HttpOnly + SameSite=Strict signed-JWT cookie; mandatory `X-Requested-With` header and Origin check on mutations (CSRF); server-side role checks on every route plus object-level ownership checks (instructors → own courses, students → own submissions/enrollments); parameterised SQL only; output escaping in the UI (auto-escaping template tag) and strict CSP (`script-src 'self'`); upload validation of extension, size **and file signature**, random storage names, `nosniff` + sandboxed downloads; rate limiting on auth/enrollment/payment/upload endpoints; generic error messages (no stack traces); no secrets in code (`JWT_SECRET` env or generated `data/.secret`).

## External integrations — honest status
- **Payments**: `PaymentGateway` interface with a **sandbox** adapter only. No Stripe/PayPal calls; no card data is accepted or stored. Failure and retry flows work.
- **Virtual classroom**: sessions can be scheduled and "joined" (access check + room code). **No video is streamed**; Zoom/WebRTC is not connected.
- **File storage**: `FileStorage` interface with a local-disk adapter; an S3 adapter would implement the same three methods.
- **Email**: none configured. Password-reset links are printed to the server log and (outside production) shown in the UI.

## Known limitations
Single-node SQLite (no horizontal scale); sessions are stateless JWTs without server-side revocation; certificates are rendered on-page (print to PDF) rather than generated as PDF files; exam timing is enforced on the server by window/duration but there is no proctoring; the UI is English/LTR only; `npm audit`-style dependency scanning is moot (no dependencies).

## Layout
```
server/  index.ts (HTTP, headers, errors) · routes.ts · lib/ (http, security, storage) · services/ (auth, enrollment, learning, admin, dashboards, common) · db/ (migrations, seed)
web/     index.html · css/app.css · js/ (main router/shell, api, ui toolkit) · js/pages/ (auth, common, student, instructor, admin)
tests/   e2e.ts
```
