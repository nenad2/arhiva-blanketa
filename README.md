# Arhiva blanketa – modernization

**Live:** [alpha.sicef.info](https://alpha.sicef.info) · **Stack:** Laravel 13 · Filament 5 · Tailwind CSS 4 · Alpine.js · Svelte 5 · Pest

A full rebuild of **Arhiva blanketa**, the exam archive run by SICEF, the student organization at the Faculty of Electronic Engineering in Niš. Students use it to share past exam papers. The archive now holds **4,000+ exam papers across 400+ courses**.

The legacy app was a custom PHP mini-framework (AltoRouter, Smarty, jQuery 1.9) with a secret-URL admin "login" and hard-coded credentials. It was replaced by a modern Laravel application, and all existing data and files were migrated.

> **About the source code:** the code belongs to SICEF and the repository is private. This repo shows the project: screenshots, planning documents and how it was built. I can share access to the code on request.

![Home page](screenshots/01-home.png)

## What it does

**For students**
- Browse by accreditation (2026 / 2019 / 2013), major and module, with courses grouped by semester
- Course pages with a fact sheet: course code, ECTS, semester, professors and assistants. Students can suggest corrections, which admins review before publishing.
- One fast viewer for every exam paper, built on **EmbedPDF** (PDFium/WebAssembly) in a Svelte component. Photographed exam papers are turned into PDFs on the server.
- Upload wizard with camera capture, client-side document scanning (crop, perspective correction), multi-page support, compression to a 2 MB budget and duplicate detection
- Light, dark and system themes, and a mobile-first layout
- Old URLs return 301 redirects to the new ones, so existing links and SEO keep working

**For administrators (Filament portal)**
- Real login with roles instead of a secret URL
- Approval queue, editing, attachment swap and rotation, duplicate merge and replace
- Trash bin with restore and a scheduled purge after 30 days
- Management of accreditations, majors, exam periods, fact sheets, reports and course proposals
- Email digest of papers waiting for approval

**Data migration**
- Artisan commands import the legacy MySQL database and files, the exam schedule and the teaching staff
- They handle real problems found in the old data: orphaned references (the old schema had no foreign keys), files shared between records, duplicate course names and empty slugs

| Course page | Exam viewer |
|---|---|
| ![Course page](screenshots/03-course.png) | ![Viewer](screenshots/04-viewer.png) |

| Upload wizard | Major overview |
|---|---|
| ![Upload](screenshots/05-upload-wizard.png) | ![Major](screenshots/02-major.png) |

<p align="center"><img src="screenshots/06-mobile.png" width="280" alt="Mobile view"></p>

## How it was built: AI-assisted development

The project was built with AI coding agents (**Claude** and **Gemini**). The agents wrote much of the code, and people made the decisions and reviewed every change.

1. **Plan before code.** Requirements, user stories, the data model and the migration strategy were written down first. Agents implemented against that plan, not against loose prompts. See [`docs/modernization-plan.md`](docs/modernization-plan.md) and [`docs/pdf-viewer-plan.md`](docs/pdf-viewer-plan.md).
2. **Give the agents context.** The repository has project rules for the agents (`CLAUDE.md` / `AGENTS.md`), project skills for Laravel conventions, testing and Tailwind, and Laravel Boost (MCP). Through Boost the agents can read the docs, the database schema and the logs instead of guessing.
3. **Verify everything.** I reviewed the generated code and covered it with **100+ Pest feature tests** (upload wizard, viewer, admin roles, legacy import, merging and more). The legacy import was checked against the real production database dump.
4. **Security first.** Removing the secret-URL login, moving all credentials to environment variables and keeping secrets out of the repository were explicit requirements, not afterthoughts.

### My role

My SICEF colleague **Andreja** started the project and set up its initial version. I then took over and developed most of what is there today. My main contributions:

- **Correcting the AI on the database design.** The agent's first database proposals didn't match how the faculty actually organizes its curriculum. I caught the mistakes and corrected the structure so the tables and relations reflect reality: accreditations, majors, modules and courses by semester.
- **Frontend from a UX/UI perspective.** Several components the AI generated worked but were awkward to use or visually inconsistent. Drawing on my UI/UX design background, I reworked them: layout, visual hierarchy, clarity of actions and behaviour on mobile.
- **Supervising the data migration.** I oversaw the migration from the legacy database and checked that the old exam papers, courses and files actually appear correctly on the new site.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.3+, Laravel 13, Filament 5 |
| Frontend | Blade, Tailwind CSS 4, Alpine.js, Svelte 5, Vite |
| PDF | EmbedPDF (PDFium/WASM), FPDF |
| Testing | Pest 4, Vitest |
| AI tooling | Claude, Gemini, Laravel Boost (MCP) |

---

Built for [SICEF](https://sicef.info) by Andreja and [Nenad Đorđević](https://github.com/nenad2).
