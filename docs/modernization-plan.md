> Original planning document written before implementation, used to steer the AI coding agents. Security-sensitive details of the legacy system are redacted.

# Requirements

### Overview & Goals
Modernize the SICEF test archive ("Arhiva blanketa") — a site where students upload photographed/scanned exam papers (blanketi) to share with others. The legacy app is a custom PHP mini-framework (AltoRouter + Smarty 5 + PDO wrapper, jQuery 1.9) with a dated UI, an unversioned admin folder, secret-URL "login" (`[redacted].php`), and hard-coded SMTP credentials.

**Goal:** rebuild as a fresh **Laravel** application (served via Laravel Herd) with a sleek **Tailwind CSS + Alpine.js** UI, a modern client-side document scanner, a unified viewing experience, and a proper **Filament** admin portal — while migrating all existing data and files and preserving old URLs.

### Scope
**In scope**
- New Laravel app; migration of MySQL data (`bl_faculties`, `bl_categories`, `bl_exams`, `bl_exam_categories`, `bl_exam_periods`, `bl_tests`) and the sharded `storage/` files into the new structure.
- **Accreditations & Majors architecture**: Accreditations (e.g., 2013, 2019, 2024), Majors (studijski programi / smerovi), and Submajors (submodules / moduli) with parent-child relationships.
- **Accreditation switcher**: button group / tab component to seamlessly toggle active accreditation and filter visible majors.
- **Semester accordions**: Major pages group courses into Semester 1–8 accordions (rendering only non-empty semesters), followed by submajors with their respective semester accordions under distinct submajor headings.
- **Migration scripts & path**: Artisan command `import:legacy-database` and SQL migration guidelines mapping legacy categories to a default accreditation (`Akreditacija 2013`), connecting courses to semesters, and copying sharded files to modern storage.
- Modern responsive UI using the logo colour palette (yellow + blue / yellow + orange tokens with WCAG compliance).
- Unified test viewer: **EmbedPDF** for PDFs (including image tests via derived PDFs), **Google Drive embeddable viewer** only for `.doc`/`.docx`.
- Stepped upload wizard with in-browser camera capture, client-side document scanning (crop, deskew/perspective correction), quality-preserving compression, multi-page support, prefill from course page, and duplicate-detection flow.
- New test types: `zadaci` (practical/written tasks), `usmeni` (oral), `pitanja` (theory questions) — colour-coded badges.
- Public reporting of inaccurate/misclassified tests.
- **Course fact sheets**: each exam (course) page shows a fact card at the top — course code(s), ECTS, semester, professors/assistants, and Moodle/Teams classroom links with enrollment keys; content is admin-maintained, with a public suggestion form moderated by admins.
- Filament admin portal: real login, admin user management, full test CRUD, attachment swap, approval queue, duplicate merge/replace, report handling, 30-day trash bin with scheduled purge, plus management of accreditations, majors, exam periods, and faculties.
- Security cleanup: remove secret-URL login, debug scripts; move SMTP credentials and all secrets to `.env`; email notifications via Laravel Mail/queue.

**Out of scope**
- The WordPress integration (already disabled in legacy code).
- The legacy Android API endpoints (`android_id` hack) — replaced by the responsive web app; a compat shim is not planned unless requested.
- Multi-faculty expansion (schema keeps `faculties`, UI defaults to primary faculty `elfak`).

### User Stories
- As a **student**, I want to switch between different study accreditations (e.g. 2019 vs 2024) with a button group/tab so I only see courses relevant to my curriculum.
- As a **student**, I want to click on a major (smer) and see all its courses organized by semester (1–8) in collapsible accordions, along with separate sections for its submajors (moduli).
- As a **student**, I want to browse courses and preview tests in a clean, fast viewer so I can prepare for exams on any device.
- As a **student**, I want a guided, stepped upload flow with camera capture and automatic page cropping so submitting a test takes under a minute.
- As a **student**, I want to add a test directly from a course page with course/category prefilled.
- As a **student**, I want to be warned when a test for that exam/period/year already exists, view it, and decide whether to submit mine anyway.
- As a **student**, I want to report a wrongly classified or inaccurate test.
- As a **student**, I want to see key course facts (code, ECTS, professors, Moodle/Teams enrollment keys) at the top of the course page so I don't have to hunt for them elsewhere.
- As a **student**, I want to suggest corrections or additions to a course fact sheet so the info stays current, knowing an admin reviews it first.
- As an **administrator**, I want to manage accreditations, majors, submodules, and exam periods directly from the Filament admin portal.
- As an **administrator**, I want a password-protected portal where I can approve, edit, replace, merge, and trash tests, manage other admin accounts, and handle reports.
- As an **administrator**, I want deleted tests to sit in a trash bin for 30 days so mistakes (or rogue deletions) are reversible.

### Functional Requirements
1. **Browsing:** home lists categories (smerovi) → category lists exams → exam page lists approved tests grouped by year, each with a colour-coded type badge (`zadaci`, `usmeni`, `pitanja`) and format icon; downloads increment `dl_num`.
2. **Viewer:** consistent full-width viewer page; PDFs and image tests render via EmbedPDF (image tests through their derived PDF); `.doc`/`.docx` fall back to the Google Drive viewer iframe; download button always available.
3. **Upload wizard steps:** (1) tips screen — lay the paper flat, good lighting, avoid shadows, all pages; (2) capture/select — camera capture with live edge detection, or file picker for images/PDF/doc; multi-page management (add, reorder, retake, remove); (3) categorization — course (searchable), test type, exam period, year — prefilled when launched from a course page; (4) duplicate check + confirm.
4. **Scanning & compression (client-side):** page edge detection, perspective correction, JPEG encoding at quality ≈0.95; resolution reduced stepwise only if needed to fit the 2 MB per-test budget; server re-validates size/type only.
5. **Multi-page handling:** original page images stored as attachments; a single derived PDF per image test is produced for viewing/download.
6. **Duplicates:** if an approved test exists for the same exam+period+year+type, show it inline (viewer) and let the uploader proceed anyway; such submissions are flagged for admins to *replace* or *merge pages* with the existing test.
7. **Reports:** any visitor can report a test (reason category + optional comment); reports appear in the admin portal.
8. **Moderation:** new uploads are unapproved by default; admins get an email notification; approval queue in Filament.
9. **Trash bin:** deleting a test soft-deletes it; a daily scheduled job permanently purges tests (and files) trashed more than 30 days ago; admins can restore.
10. **Fact sheet display:** exam page opens with a fact card showing course code, ECTS, semester, staff (professors/assistants with roles) and classroom entries (platform badge, link, copy-to-clipboard enrollment key); empty fields/sections are hidden; card collapses gracefully when no facts exist.
11. **Fact sheet suggestions:** a "Predloži izmenu" action on the fact card opens a form (which fact, proposed value, optional comment); submissions are rate-limited, stored as open suggestions, and reviewed in the admin portal (apply or dismiss) before anything changes publicly.

### Non-Functional Requirements
- Mobile-first responsive UI, but desktop layouts must use available width (multi-column listings, side-by-side viewer metadata).
- WCAG AA contrast for the yellow-based palette; keyboard-accessible wizard and viewer.
- Uploads capped at 2 MB per test after client compression; server enforces the cap.
- Old URL patterns (`/[:faculty]/[i:id]-[*:slug]`, `/[:faculty]/pregled/[i:id]`, `/elfak/smer/...`, `/elfak/ispit/...`) return 301 redirects to new URLs to preserve SEO.
- No secrets in the repository; everything via `.env`.

# Technical Design

### Current Implementation (reference)
- Entry: `index.php` → `autoload.php` → `Router` (AltoRouter wrapper) → `modules/*.module.php` → `Template` (Smarty 5) → `templates/*.tpl`.
- Data: PDO wrapper `classes/DB.class.php`; tables `bl_faculties`, `bl_categories` (tree via `parent_id`), `bl_exams`, `bl_exam_categories`, `bl_exam_periods`, `bl_tests` (`filename`, `oral`, `written`, `approved`, `dl_num`, `view_num`, `ip`, `browser`).
- Schema confirmed by the provided DDL dump (`sicef_arhiva-blanketa.sql`): InnoDB, `utf8_unicode_ci`, **primary keys only — no foreign keys or secondary indexes**; `bl_tests.created` is a unix-timestamp `int`; `ip` is `varchar(15)` (IPv4-only, includes private `192.168.x.x` values); `browser` is a full UA string; ~2,400 test rows with gaps in `test_id` (hard-deleted rows); 17 exam periods (rokovi + kolokvijumi); single faculty `elfak`; file extensions in use: `pdf`, `jpg`, `jpeg`, `doc`, `docx`.
- Known data quirks (from the dump): a few unapproved rows reference **nonexistent `ep_id` values** (e.g., 63, 192 — orphaned since there are no FKs); some `filename` values are **shared by two different tests** (same md5 stem, sometimes different extensions); many `bl_categories.slug` values are empty strings; `bl_exams` contains duplicate names (e.g., "Telekomunikacije" appears as ids 45, 64, 80).
- Files: single file per test in `storage/{test_id % 16 + 1}/{md5(time)}.ext` (`Conf::get('storage_dir')`, `num_dirs`).
- Upload: `modules/Upload.module.php` — single form, PHPMailer with hard-coded SMTP creds, Android hack via `android_id == [redacted]`.
- Viewer: `preview-{type}.tpl`; PDFs and docs both go through Google Drive viewer; images shown as `<img>`.
- Admin: external unversioned `[redacted]` folder; auth = secret URL setting `[redacted session flag]`.

### Key Decisions
1. **Accreditations & Majors Data Model**:
   - `accreditations` table (`id`, `faculty_id`, `name`, `slug`, `year`, `is_active`, `position`).
   - `categories` (or `majors`) table (`id`, `faculty_id`, `accreditation_id`, `parent_id`, `name`, `slug`, `position`):
     - Top-level records (`parent_id = null`) represent primary **Majors** (e.g. *Računarstvo i informatika*, *Elektronika*).
     - Child records (`parent_id = major_id`) represent **Submajors / Submodules** (e.g. *Softversko inženjerstvo*, *Računarske mreže*).
   - `category_exam` pivot table (`exam_id`, `category_id`, `semester` 1..8 nullable, `is_mandatory` bool, `position`):
     - Allows assigning courses to specific semesters per major/submajor curriculum.
2. **Accreditation Tab UI & Semester Accordions**:
   - On the homepage / study programmes index, an Alpine.js button group / segmented tab switcher allows users to toggle the active accreditation (e.g., `Akreditacija 2024`, `Akreditacija 2019`, `Akreditacija 2013`), instantly filtering visible major cards without full page reloads.
   - On the major detail page, courses are grouped into semesters (1 to 8) using Alpine-powered collapsible accordions. Semesters with 0 courses are automatically hidden.
   - Submajors (submodules) are displayed immediately underneath the main major's common semesters, each headed with the submajor title and containing its own dedicated semester accordions (e.g. Semesters 5–8).
3. **Full Laravel rewrite** (served via Laravel Herd) — auth, validation, queues, scheduler, Eloquent and Filament come for free; legacy data imported via one-off artisan commands.
4. **Blade + Alpine.js + Tailwind CSS** for the public site (Vite build). Interactive pieces (accreditation tabs, semester accordions, upload wizard, scanner, viewer chrome) are lightweight Alpine components.
5. **Client-side scanning pipeline**: `jscanify` (OpenCV.js) for edge detection + perspective correction, canvas JPEG encoding q≈0.95, stepwise downscale only if the 2 MB test budget is exceeded. Server does validation only (mime, size, dimensions, page count).
6. **Originals + derived PDF**: each image page is stored as an `attachments` row; the derived per-test PDF is assembled by **losslessly embedding** the client-processed JPEGs into a PDF container (no image re-encoding — pure file assembly done server-side with FPDF).
7. **Unified viewer = EmbedPDF everywhere except Word docs.** Image tests are viewed through their derived PDF, giving one consistent viewer UI. Google Drive iframe remains only for `.doc`/`.docx`.
8. **Filament** for the admin portal at `/admin` (Filament's auth guard, Resources for Accreditations, Majors/Categories, Exams, Tests, Users, Reports, and `SoftDeletes` trash).
9. **Test types as an enum** `type: zadaci|usmeni|pitanja` (PHP backed enum + DB JSON column). Badges colour-coded: `zadaci`=blue/orange, `usmeni`=yellow, `pitanja`=green.
10. **Course fact sheets = hybrid structured model, moderated crowdsourcing.** Scalar facts live as nullable columns on `exams` (`course_code`, `ects`, `semester`); repeatable items live in `exam_staff` and `exam_classrooms`. Student suggestions are submitted via `exam_fact_suggestions` and moderated in Filament.

### Proposed Changes & Data Models
**New Laravel Schema (Taxonomy & Tests)**
```php
// accreditations
id, faculty_id, name:string, slug:string, year:smallint, is_active:bool, position:smallint, timestamps

// categories (majors & submajors)
id, faculty_id, accreditation_id:foreignId, parent_id:nullable->categories, name:string, slug:string, position:smallint, timestamps

// exams
id, name:string, slug:string, course_code:nullable, ects:nullable, semester:nullable, timestamps

// category_exam (pivot)
id, exam_id:foreignId->exams, category_id:foreignId->categories, semester:tinyint(1..8)->nullable, is_mandatory:bool, position:smallint, timestamps

// tests
id, exam_id, ep_id, year:smallint, types:json, source_format:enum(pdf,images,doc), derived_pdf_path:nullable, approved:bool, duplicate_of_test_id:nullable, dl_num:int, ip, user_agent, created_at, updated_at, deleted_at

// attachments
id, test_id, position:int, path, mime, size_bytes, width, height, created_at
```

### Legacy Migration Strategy
**1. Accreditation & Taxonomy Migration (`import:legacy-database`)**
- Create or fetch default legacy accreditation: `Akreditacija 2013 (Stari program)` on the primary faculty (`elfak`).
- Read `bl_categories` from legacy database:
  - Top-level categories (`parent_id = 0` or null) mapped as primary **Majors** linked to the legacy accreditation.
  - Subcategories (`parent_id > 0`) mapped as **Submajors / Submodules** with `parent_id` pointing to the imported parent major.
- Read `bl_exams` and `bl_exam_categories`:
  - Create `exams` records.
  - Populate `category_exam` pivot with corresponding `exam_id`, `category_id`, and carry over `semester` if present on exam/category.
- Map `bl_exam_periods` to `exam_periods`.
- Map `bl_tests` to `tests` (mapping `written=1` to `zadaci`, `oral=1` to `usmeni`, both to `["zadaci", "usmeni"]`).
- Create initial `attachments` record for each test pointing to its migrated file location.

**2. Storage File Migration (`import:legacy-files`)**
- Legacy path: `storage/{test_id % 16 + 1}/{filename}`.
- Destination: `storage/app/tests/{test_id}/{filename}`.
- For image formats (`.jpg`, `.jpeg`, `.png`), queue `BuildDerivedPdf` to generate the lossless single PDF container for EmbedPDF viewing.

**3. Admin Accreditation Management**
- Administrators can create new accreditations (e.g. *Akreditacija 2019*, *Akreditacija 2024*) in Filament under `/admin/accreditations`.
- When creating or editing majors/submodules, admins choose which accreditation they belong to.
- Courses can be attached to majors with explicit semester assignments (1 to 8).

### Proposed Changes
**New Laravel app structure (key files)**
```
app/
  Enums/TestType.php
  Models/{Faculty,Category,Exam,ExamPeriod,Test,Attachment,Report,User,
          ExamStaff,ExamClassroom,ExamFactSuggestion}.php
  Http/Controllers/{HomeController,CategoryController,ExamController,
                    TestViewController,TestDownloadController,
                    UploadWizardController,ReportController,
                    FactSuggestionController,LegacyRedirectController}.php
  Http/Requests/{StoreTestRequest,StoreReportRequest,StoreFactSuggestionRequest}.php
  Services/{DerivedPdfService,DuplicateFinder,TestFileStore}.php
  Jobs/BuildDerivedPdf.php
  Console/Commands/{ImportLegacyDatabase,ImportLegacyFiles,PurgeTrashedTests}.php
  Filament/Resources/{TestResource,UserResource,ReportResource,
                      ExamResource,ExamFactSuggestionResource}.php
  Notifications/NewTestSubmitted.php
resources/
  views/{layouts,home,category,exam,viewer,upload/*}.blade.php
  js/{app.js, wizard/{scanner.js,pageManager.js,compressor.js}, viewer/embedpdf.js}
  css/app.css (Tailwind + palette tokens)
routes/web.php  (new routes + legacy 301 redirects)
```

**Upload wizard (Alpine multi-step component)**
- Step 1 *Uputstvo*: illustrated tips (flat surface, even lighting, no shadows, fill the frame, one page per photo).
- Step 2 *Slikaj ili izaberi*: `getUserMedia` camera view with jscanify live contour overlay → capture → perspective-corrected preview with manual corner adjustment; or `<input type=file accept=image/*,application/pdf,.doc,.docx>` (mobile browsers open camera/gallery natively via `capture` attribute). Page list with drag-reorder (SortableJS or Alpine sort plugin), retake, delete. PDFs/docs skip scanning and are single-attachment.
- Step 3 *Kategorizacija*: searchable course select (Alpine combobox over a JSON endpoint reusing `list_exams` logic), type badges as toggle chips, period + year selects. Prefill via query params (`/upload?exam=ID`) emitted by the "Dodaj blanket" button on exam pages.
- Step 4 *Provera duplikata + slanje*: POST metadata to `/upload/check-duplicate`; if hit, render the existing test inline in EmbedPDF and require explicit "Pošalji svejedno" — submission then carries `duplicate_of_test_id` so admins see a merge/replace prompt.

**Compression policy (client)**
- Target: total test ≤ 2 MB. Per page budget = 2 MB / pageCount.
- Encode at q=0.95, long edge capped at 2600 px initially (readable A4 at ~220 DPI). If page exceeds budget: reduce long edge in 15% steps (min 1600 px), keeping q≥0.9; only then lower quality toward 0.85. Show a warning if the floor is hit.

**Viewer page**
- `TestViewController` renders metadata header (exam, period, year, type badges, report button) + viewer area.
- EmbedPDF (`@embedpdf/core` snippet via Vite/CDN) pointed at `/tests/{id}/file` which serves the derived PDF (image tests) or the original PDF. `.doc/.docx` → Google Drive iframe as today (file must be publicly reachable — same as current behaviour).

**Course fact sheet (exam page)**
- Fact card partial (`resources/views/exam/_fact-sheet.blade.php`) at the top of the exam page: course code, ECTS, semester chips; staff list grouped by role; classroom rows with platform badge (Moodle/Teams), link, and copy-to-clipboard enrollment key (Alpine `navigator.clipboard`); empty sections hidden.
- "Predloži izmenu" opens an Alpine modal → POST `/exams/{id}/fact-suggestions` (`FactSuggestionController`, `StoreFactSuggestionRequest`): kind select (code/ECTS/semester/staff/classroom/other), proposed value, comment; honeypot + per-IP rate limit; stored with `open` status — never mutates the exam directly.
- Legacy `bl_exams` has only `name`/`slug`, so all fact fields start empty — filled in by admins post-launch and grown via approved suggestions.

**Reports**
- `reports` table: `test_id`, `reason` enum (`pogresna_klasifikacija`, `pogresan_predmet`, `los_kvalitet`, `duplikat`, `ostalo`), `comment`, `ip`, `status` (`open|resolved|dismissed`). Modal form on viewer/exam pages, honeypot + rate limit.

**Filament admin (`/admin`)**
- Filament auth (session guard on `users`); `UserResource` (admins create other admins; `is_admin` flag or single-role for now).
- `TestResource`: table with filters (approved, type, exam, has-report, duplicates), inline approve action, edit form for all metadata, attachment manager (upload/replace/reorder pages → re-triggers `BuildDerivedPdf`), *merge into existing test* action (moves attachment pages, trashes the duplicate), soft-delete → "Korpa" (trash) tab with restore/force-delete.
- `ReportResource`: list, link to test, resolve/dismiss.
- `ExamResource`: edit exam name/slug/categories plus the fact sheet — scalar fields and Filament repeaters for staff and classrooms (with enrollment keys).
- `ExamFactSuggestionResource`: queue of open suggestions with exam link and proposed payload; actions *apply* (opens/edits the exam's fact sheet, marks suggestion `applied`) or *dismiss*.
- Dashboard widgets: pending approvals, open reports, open fact suggestions, storage used (replaces `[debug script]`).
- `PurgeTrashedTests` command in `schedule()` daily: force-deletes tests where `deleted_at < now()-30d` and removes their files.

### Data Models / Contracts
```php
// tests
id, exam_id, ep_id, year:smallint, types:json /* ["zadaci","pitanja"] */,
source_format:enum(pdf,images,doc), derived_pdf_path:nullable,
approved:bool, duplicate_of_test_id:nullable, dl_num:int, view_num:int,
ip:varchar(45) /* IPv6-ready; legacy column is varchar(15) */,
user_agent, created_at, updated_at, deleted_at /* SoftDeletes */
// + real FK constraints and indexes on exam_id, ep_id, approved, deleted_at
//   (legacy schema has primary keys only)

// attachments (page originals / single original file)
id, test_id, position:int, path, mime, size_bytes, width, height, created_at

// exams — fact sheet scalars (new nullable columns)
course_code:nullable, ects:tinyint nullable, semester:tinyint nullable

// exam_staff
id, exam_id, name, role:enum(professor,assistant), position:int, timestamps

// exam_classrooms
id, exam_id, platform:enum(moodle,teams,other), name:nullable, url:nullable,
enrollment_key:nullable, position:int, timestamps

// exam_fact_suggestions
id, exam_id, kind:enum(code,ects,semester,staff,classroom,other),
payload:json /* proposed value(s) */, comment:nullable, ip,
status:enum(open,applied,dismissed), timestamps

// enum TestType: Zadaci|Usmeni|Pitanja  (labels + badge colour helper)
```
Upload submit contract (multipart POST `/upload`):
`exam_id, ep_id, year, types[], pages[] (files, ordered) | file (pdf/doc), duplicate_of_test_id?` → 201 with redirect to success page.

### Architecture Diagram
```mermaid
graph TD
  subgraph Browser
    W[Upload wizard Alpine] --> S[jscanify scan and compress]
    V[Viewer page] --> E[EmbedPDF]
    V --> G[Google Drive iframe doc/docx]
  end
  S -->|processed JPEG pages + metadata| C[Laravel: StoreTestRequest validation]
  C --> A[(attachments + tests, MySQL)]
  C --> J[Job: BuildDerivedPdf lossless wrap]
  J --> F[(storage/app/tests)]
  E -->|GET /tests/id/file| F
  AD[Filament /admin] --> A
  AD --> F
  CRON[Scheduler daily] --> P[PurgeTrashedTests >30d]
  P --> A
  P --> F
```

### Migration & Cutover
- `ImportLegacyDatabase`: connects to old DB (second connection in `config/database.php`), copies faculties/categories/exams/periods, maps each `bl_tests` row → `tests` (+ one `attachments` row), maps `written/oral` → `types`; converts unix `created` → `created_at`; carries over `dl_num` and `view_num`; preserves original `test_id`s (gaps allowed) so legacy 301 redirects resolve.
- Import sanitization (quirks confirmed in the DDL dump): rows referencing nonexistent `ep_id` (e.g., 63, 192) are skipped-and-logged (all such rows are unapproved); duplicate `filename` collisions across tests are resolved by the per-test directory layout (`tests/{id}/…`); empty `bl_categories.slug` values are regenerated from `name` (`Str::slug`); duplicate exam names are imported as-is (distinct ids) and left for admins to merge later.
- `ImportLegacyFiles`: resolves legacy path `storage/{id%16+1}/{filename}` → copies into `storage/app/tests/{new_id}/…`; queues `BuildDerivedPdf` for image tests.
- Legacy URLs: routes replicating the four old patterns → 301 to new canonical URLs.
- Cutover: deploy new app to the docroot, keep old app archived; remove debug scripts, `[redacted].php` from production.

### Risks
- **OpenCV.js payload (~8 MB WASM)**: lazy-load jscanify only on wizard step 2; provide non-scan fallback (plain photo upload) if WASM fails/slow networks.
- **2 MB budget vs multi-page tests**: budget may force visible quality loss on 5+ page tests — mitigation: warn user, allow admin-side override; consider raising the cap later (config value, not hard-coded).
- **Google viewer flakiness for docs** (known legacy issue, see comments in `preview-pdf.tpl`): keep download as primary CTA for docs; optionally convert doc→PDF server-side later (LibreOffice) as a follow-up.
- **Legacy data quirks** (tests with both `oral` and `written`, orphaned `ep_id` references, duplicate filenames, missing files on disk): no FK constraints exist in the legacy DB, so the import commands validate referential integrity themselves and log/flag bad rows instead of failing.
- **iOS Safari camera/canvas memory limits** on very high-MP captures: downscale capture canvas to the 2600 px cap immediately after capture.

# Testing

### Validation Approach
Pest/PHPUnit feature tests for all HTTP behaviour and jobs (Laravel's sqlite-in-memory + `Storage::fake()`), plus targeted browser-level checks for the Alpine wizard where feasible. Client-side scanner math (budget calculation, downscale steps) extracted into pure JS functions covered by Vitest. Each delivery stage lands with its own tests.

### Key Scenarios
- Home/category/exam pages render migrated data; exam page groups by year and shows correct type badges.
- Upload happy paths: (a) multi-image test → attachments created in order, derived PDF job queued, test unapproved, notification sent; (b) single PDF upload; (c) doc upload.
- Prefill: `/upload?exam=ID` preselects course/category.
- Duplicate flow: submitting matching exam+period+year+type returns duplicate payload; forced submit stores `duplicate_of_test_id`.
- Viewer: image test serves derived PDF at `/tests/{id}/file`; pdf test serves original; doc test renders Google iframe; download increments `dl_num` and sets a proper filename.
- Reports: stored with reason/status; rate limiting kicks in.
- Fact sheet: exam page renders code/ECTS/staff/classroom data when present and hides empty sections; suggestion form stores an open `exam_fact_suggestions` row and is rate-limited; suggestions never mutate the exam directly.
- Admin fact sheets: `ExamResource` edits scalars and staff/classroom repeaters; applying a suggestion marks it `applied`; dismissing keeps the exam unchanged.
- Admin: unauthenticated `/admin` redirects to login; approve action publishes a test; attachment replace/reorder rebuilds derived PDF; merge action moves pages and trashes duplicate; trash restore works.
- Purge job: force-deletes only tests trashed >30 days and removes their files (`Storage::fake` assertion).
- Legacy URLs 301 to new canonical URLs.

### Edge Cases
- Upload over 2 MB total, wrong mime, zero pages, page count > limit → 422 with messages.
- Test row whose file is missing on disk → graceful 404 error page, not a PHP error.
- Migration: legacy row with both `written` and `oral` → both types; row with missing file → flagged, not imported silently; row with orphaned `ep_id` (63/192 exist in the dump) → skipped and logged; two legacy tests sharing the same `filename` → both imported intact into separate `tests/{id}/` directories; empty category slug → regenerated.
- Year sanity (>current or <2000) rejected by validation (mirrors legacy clamping).
- Trashed/unapproved tests are invisible on all public routes including direct file URLs.
- Exam with zero fact data renders without an empty fact card; malformed suggestion payload (missing value, unknown kind) → 422.

### Test Changes
- New test suite from scratch (legacy app has none): feature tests per controller (including `FactSuggestionController`), unit tests for `DuplicateFinder`, `DerivedPdfService`, `TestType` enum, purge command, import commands (against fixture data), Vitest specs for `compressor.js` budget logic.

# Delivery Steps

### ✓ Step 1: Scaffold Laravel app, design system and base layout
A new Laravel app runs under Herd with Tailwind/Alpine, the logo-derived palette, and a responsive base layout.

- Create the new Laravel app (e.g. `blanketi-new` alongside the legacy root) with Vite, Tailwind CSS and Alpine.js.
- Sample colours from `templates/images/sicef-logo.png`, define palette tokens in `resources/css/app.css` (present yellow+blue and yellow+orange variants, pick after WCAG contrast check).
- Build `layouts/app.blade.php`: header with logo, responsive nav, wide-screen content grid (replaces the fixed narrow `#wrapper`), footer, social links.
- Set up `.env` config, mail settings placeholder, second `legacy` DB connection.
- Add Pest + Vitest tooling and CI-friendly test scripts.

### ✓ Step 2: Schema, models and legacy data/file migration
New schema exists and all legacy tests, taxonomy and files are imported and browsable via tinker.

- Migrations + Eloquent models for `faculties`, `categories` (tree), `exams` (incl. fact-sheet scalars `course_code`, `ects`, `semester`), `exam_categories`, `exam_periods`, `tests` (SoftDeletes, `types` JSON, `duplicate_of_test_id`, `derived_pdf_path`), `attachments`, `reports`, `exam_staff`, `exam_classrooms`, `exam_fact_suggestions`, `users`.
- `TestType` backed enum (`zadaci`, `usmeni`, `pitanja`) with labels and badge colour mapping.
- `ImportLegacyDatabase` artisan command: copy taxonomy, map each `bl_tests` row (written→zadaci, oral→usmeni, both→both) into `tests` + one `attachments` row; preserve ids, `dl_num`/`view_num`, and unix `created` → `created_at`; sanitize quirks from the DDL dump (orphaned `ep_id` rows skipped+logged, empty category slugs regenerated, duplicate filenames isolated per test directory).
- Add proper FK constraints and indexes (legacy schema has primary keys only).
- `ImportLegacyFiles` command: resolve `storage/{id%16+1}/{filename}`, copy into `storage/app/tests/{id}/`, flag missing files.
- Feature tests for import mapping against fixture data.

### ✓ Step 3: Public browsing pages with badges and legacy redirects
Home, category and exam pages render migrated data in the new UI, with colour-coded type badges and 301s from all old URLs.

- `HomeController` (categories grid), `CategoryController` (exam list), `ExamController` (tests grouped by year) with Blade views using the new layout; multi-column layouts on desktop.
- Course fact sheet card at the top of the exam page (`exam/_fact-sheet.blade.php`): course code, ECTS, semester, staff grouped by role, classroom rows with platform badge, link and copy-to-clipboard enrollment key; empty sections hidden.
- Type badge Blade component driven by `TestType`; format icons for pdf/image/doc.
- Sidebar equivalents: latest tests + total count (port of `Helper::setup_page`) as a view composer.
- Legacy route redirects: `/[:faculty]/[id]-[slug]`, `/[:faculty]/pregled/[id]`, `/elfak/smer/...`, `/elfak/ispit/...` → 301.
- Feature tests for all pages and redirects.

### ✓ Step 4: Unified viewer with EmbedPDF and derived PDFs
Every test opens in a consistent viewer: EmbedPDF for PDFs and image tests (via derived PDF), Google Drive iframe for Word docs, plus working downloads.

- `DerivedPdfService` + `BuildDerivedPdf` job: losslessly embed attachment JPEGs into a single PDF (FPDF/Imagick, no re-encoding); backfill command for imported image tests.
- `TestViewController` + `viewer.blade.php`: metadata header (exam, period, year, badges), report button, full-width viewer.
- EmbedPDF integration in `resources/js/viewer/embedpdf.js`, loading `/tests/{id}/file` (derived or original PDF); `.doc/.docx` renders the Google Drive iframe fallback.
- `TestDownloadController`: streamed download with friendly filename (exam - year period - types), `dl_num` increment, 404 for missing/unapproved/trashed.
- Feature tests for file serving, downloads and visibility rules.

### ✓ Step 5: Stepped upload wizard with client-side scanner
Users add tests through a 4-step wizard with camera capture, automatic page scanning, multi-page management, prefill and duplicate confirmation.

- Alpine multi-step wizard at `/upload`: step 1 illustrated tips; step 2 capture/select; step 3 categorization; step 4 duplicate check + submit.
- Scanner (`resources/js/wizard/scanner.js`): lazy-loaded jscanify/OpenCV.js live edge detection over `getUserMedia`, perspective correction with manual corner adjust; graceful fallback to plain photo/file upload; `capture` attribute for native mobile camera.
- Page manager: ordered thumbnails, drag-reorder, retake, remove; PDFs/docs bypass scanning.
- `compressor.js`: q≈0.95 JPEG encoding, 2600 px cap, stepwise downscale to meet 2 MB/test budget (unit-tested with Vitest).
- Step 3: searchable course combobox (JSON endpoint), type toggle chips, period/year selects; prefill via `/upload?exam=ID` links from exam pages.
- Duplicate flow: check endpoint, inline EmbedPDF of existing test, forced submit sets `duplicate_of_test_id`.
- `StoreTestRequest` server validation (size, mime, page count, year) + `UploadWizardController@store` creating test/attachments, dispatching `BuildDerivedPdf` and `NewTestSubmitted` mail (SMTP creds from `.env`).
- Feature tests for validation, storage, duplicate handling and notification.

### ✓ Step 6: Public reporting and fact-sheet suggestions
Visitors can report wrongly added or misclassified tests, and suggest fact-sheet corrections that await admin approval.

- `reports` flow: modal Alpine form (reason select + comment) on viewer and exam list rows.
- `StoreReportRequest` + `ReportController`: honeypot, per-IP rate limiting, stores report with `open` status.
- "Predloži izmenu" modal on the fact card → `StoreFactSuggestionRequest` + `FactSuggestionController`: kind, proposed value payload, comment; honeypot + rate limit; stored as `open` suggestion (never mutates the exam directly).
- Confirmation toasts in the UI.
- Feature tests for report and suggestion submission, validation and rate limiting.

### ✓ Step 7: Filament admin portal with trash bin and scheduled purge
Admins log in at /admin to manage users, approve/edit/merge tests, handle reports, maintain course fact sheets and moderate suggestions, and recover trashed tests; a daily job purges 30-day-old trash.

- Install Filament, configure auth on `users`; seed initial admin; `UserResource` so admins can create other admin accounts.
- `TestResource`: filters (pending approval, type, exam, reported, duplicates), approve action, full metadata editing, attachment manager (swap/reorder/add pages → rebuild derived PDF), "merge into existing test" action (move pages, trash duplicate), trash tab with restore/force-delete.
- `ReportResource`: list with test links, resolve/dismiss actions.
- `ExamResource`: exam metadata plus fact-sheet editing — scalar fields (`course_code`, `ects`, `semester`) and repeaters for `exam_staff` and `exam_classrooms` (enrollment keys included).
- `ExamFactSuggestionResource`: open-suggestion queue with apply (edit exam, mark `applied`) and dismiss actions.
- Dashboard widgets for pending approvals, open reports, open fact suggestions and storage usage (replaces `[debug script]`).
- `PurgeTrashedTests` command scheduled daily: force-delete tests trashed >30 days and remove their files.
- Remove legacy insecure artifacts from the deployment plan: `[redacted].php`, debug scripts; document cutover steps (docroot swap, redirects live).
- Feature tests for auth gating, approval, merge, trash/restore and the purge job.

### ✓ Step 8: Accreditations, Majors, Semester Accordions, and Migration Path
Implement Accreditations hierarchy, major & submajor semester accordions on public pages, Filament accreditation management, and update legacy migration commands.

- Database migrations & Eloquent models for `accreditations` table (`id`, `faculty_id`, `name`, `slug`, `year`, `is_active`, `position`) and `category_exam` pivot semester column.
- Update `Category` model to belong to an `Accreditation` and have parent/child major/submajor relations.
- Homepage UI: add an Alpine.js accreditation switcher (button group/tabs) that dynamically toggles visible majors for the selected accreditation.
- Major page UI: group courses by semester (1 to 8) inside collapsible Alpine accordions, rendering only non-empty semesters.
- Submajors section: render submajors (submodules) directly below the core major semesters with clear headings and their own semester accordions.
- Filament admin: create `AccreditationResource` for managing accreditations, and update `CategoryResource` and `ExamResource` to configure accreditation assignment and semester mapping.
- Migration command & documentation: update `import:legacy-database` to create/assign a default legacy accreditation (`Akreditacija 2013`), map legacy taxonomy and attach exams to semesters; provide step-by-step SQL/artisan migration instructions.
- Feature and unit tests covering accreditation switching, semester grouping, submajor rendering, and migration verification.