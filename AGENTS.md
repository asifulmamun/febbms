# febbms - agent guide

FEBBMS (February Blood Management System) is a plain PHP + MySQL blood donation website with a public site (donor registration, blood requests, donor search, donate offers, dashboard, password reset) and an admin panel. It was written by Al Mamun (`asifulmamun`); the git history runs from April to May 2022 and stops at "old work pending".

## Stack

- Plain PHP (no framework), `mysqli`, PHP sessions, MySQL / MariaDB
- PHPMailer 6.5.1 (Composer, vendored in `configuration/vendor/`)
- Public UI: Material Design Lite, SCSS per page compiled to `layout/assets/css/<page>/style.css`
- Admin UI: SB Admin 2 (Bootstrap 4, jQuery, DataTables, Chart.js, Font Awesome) vendored in `admin/vendor/`

## Hard rules

1. Do not change app code unless a task asks for it. Docs-only changes are the default.
2. Never print or copy credentials found in the code (see "Known issues" in [docs/project-analysis.md](docs/project-analysis.md)). Refer to them by file only.
3. Never commit `init.php` or `configuration/conn.php`; they hold real settings and are git-ignored.
4. Do not edit third-party code in `admin/vendor/` or `configuration/vendor/`.
5. When you change styles, edit the SCSS and recompile; do not hand-edit compiled CSS only.
6. Keep existing file names (`dyas_Calculate`, `countDonar`, `search_result_become_donor.php`, etc.); pages and templates include each other by these names.
7. Code comments and technical docs in English.

## Commands

| Task | Command |
|---|---|
| Syntax check all PHP | `find . -name '*.php' -not -path './.git/*' -not -path '*/vendor/*' -exec php -l {} \;` |
| Quick local server | `php -S localhost:8000` from the repo root, then open `http://localhost:8000/` (needs `init.php`, `configuration/conn.php` and the database) |
| Admin panel | `http://localhost:8000/admin/` (log in as a donor whose id is in the `users` table) |

There are no tests, no CI and no working build script. See the README for full setup.

## Where things are

- Public pages: repo root (`index.php`, `become-donor.php`, `request-blood.php`, `search.php`, `details-*.php`, `dashboard.php`, `login.php`, `forgot_pass.php`)
- Page parts: `layout/templates/<page>/`, shared layout in `layout/templates/global/`
- Helpers and DB: `configuration/config.php`, `configuration/conn.php` (from `conn-sample.php`), `configuration/mail.php`
- Site settings and menu: `init.php` (from `init-sample.php`)
- Admin: `admin/` (`init.php`, `config/`, `page-*.php`, `process-*.php`, `templates/`)
- Database schema: `documentation/db.sql`
- Author's original install notes: `documentation/documentation.md`

## Docs and workflow

- Map of docs: [docs/index.md](docs/index.md)
- Analysis and known issues: [docs/project-analysis.md](docs/project-analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Full file structure: [docs/structure.md](docs/structure.md)
- Plans: `docs/plans/` ([index](docs/plans/index.md))
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)
- Skills: `skills/<name>/SKILL.md`

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, or writing a log |
