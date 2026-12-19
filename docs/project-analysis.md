# Project analysis

## What it is

FEBBMS (February Blood Management System) is a blood donation website written in plain PHP with MySQL. People can:

- register as a blood donor (an admin approves the profile before it is public),
- post a blood request (patient, blood group, bags needed, hospital, district) protected by a request password,
- search donors by blood group and district,
- send a "donate" offer on a request (at most 3 bags per donor per request),
- manage their own profile and password from a dashboard,
- recover a forgotten password by email (PHPMailer over SMTP).

An admin panel (`admin/`, based on the Start Bootstrap "SB Admin 2" template) lists donors and requests, approves or blocks donors, edits and deletes requests, and shows simple charts.

The site texts can be rebranded through `init.php` (the author's own guide shows a Bangladeshi organisation, "Ahoban Blood", as an example). District data is Bangladesh (`layout/assets/resource/bd_district.json`).

## History

- Author: Al Mamun (GitHub `asifulmamun`), Kuliarchar/Mithamain, Kishoreganj, Bangladesh.
- Work started in 2019 (first commit message: "deleted old files from 2019 to today then new files and push to github").
- Git history: 11 commits, all by asifulmamun, from 2022-04-18 to 2022-05-17. The last commit is "old work pending", so the project stopped mid-way.
- The old README calls it version 2.3.2; `package.json` says 1.0.0.

## Stack

| Part | Technology |
|---|---|
| Server | PHP (plain, no framework), `mysqli` with prepared statements in most places, PHP sessions |
| Database | MySQL / MariaDB, schema in `documentation/db.sql` |
| Mail | PHPMailer 6.5.1 (vendored in `configuration/vendor/`, Composer) |
| Public UI | Material Design Lite (CSS compiled from SCSS, JS vendored), one CSS file per page |
| Admin UI | SB Admin 2: Bootstrap 4, jQuery, DataTables, Chart.js, Font Awesome (vendored in `admin/vendor/`) |
| Styles | SCSS in `layout/assets/sass/` and `admin/scss/`, compiled CSS is committed |
| Tooling | npm + gulp (root `gulpfile.js` is an empty default task; `admin/gulpfile.js` is the SB Admin 2 build) |

There are no tests and no CI.

## Status

Working prototype with most flows written, last touched in May 2022. All 59 PHP files pass `php -l` on PHP 8.3 (checked 2026-12-20). The app was not run against a database during this analysis (no MySQL server in the analysis environment).

## Known issues

These are recorded only. Nothing was fixed; each needs a task first.

### Security

1. **Anyone can reset any account's password.** The POST branch of `forgot_pass.php` changes the password for whatever `email` is posted; it never checks the reset token (the token is only checked when the form is shown).
2. **Admin pages are not protected on the server.** `admin/config/permission.php` prints a JavaScript alert and redirect for guests and non-admins but does not stop the script, so the PHP below it still runs. `admin/process-donor.php` (approve/block donor) and `admin/process-request.php` (delete request) can be called by anyone who knows the URL, since they change data from plain GET parameters.
3. **Role is a row count, not the role column.** In `login.php`, `$_SESSION['role']` is set to the number of matching rows in `users`, so any donor listed in `users` becomes an admin whatever `users.role` says.
4. **Passwords are hashed with unsalted MD5** (`login.php`, `layout/templates/become-donor/data.php`, `layout/templates/request-blood/data.php`, `layout/templates/dashboard/edit_password_update.php`, `forgot_pass.php`). The reset token is also an MD5.
5. **Guessable reset token:** `forgot_pass.php` builds the token from the email plus `rand(1,9999)`, so there are only 9,999 possible tokens per email.
6. **Reflected XSS:** `forgot_pass.php` echoes `$_GET['email']` into an input value without escaping.
7. **State changes over GET with no CSRF token** in the admin process pages and `details-request-blood-process.php`.
8. **Table and column names are put straight into SQL** in the helper classes in `configuration/config.php` and `admin/config/info.php`. Today they are called with fixed strings only, but the helpers are unsafe if ever passed user input.
9. **A sample DB username and password are committed** in `configuration/conn-sample.php` (local development values). The real `configuration/conn.php` is git-ignored. Do not reuse those values anywhere; treat them as exposed.

### Bugs

1. `documentation/db.sql` fails to import: `users.donor_id` has no type (`` `donor_id` (11) NOT NULL ``). It needs `int(11)`.
2. `configuration/mail.php` loads the Composer autoloader from `$conifg` (typo), which is undefined, so password reset mail fails. The variable set in `init.php` is `$config`.
3. `layout/templates/global/header.php` reads `$facebook_business_domain_verify`, which `init-sample.php` never defines (PHP warning on every page).
4. `layout/templates/dashboard/edit_ume.php` loads district data from a hardcoded `http://localhost/febbms/...` URL, so it breaks on any other host or path.
5. `admin/gulpfile.js` requires `./package.json` and many gulp plugins that are not in the repo; it is a leftover from SB Admin 2 and will not run as is.
6. `login-facebook.php` is a placeholder (`<!-- hello -->`) for a future Facebook login.
7. Several helper functions put `->close()` after `return`, so statements are never closed (harmless, but dead code).

### Housekeeping

- `admin/vendor/` holds about 1,800 vendored files (mostly Font Awesome sources). They are third-party and should not be edited.
- `configuration/vendor/` (PHPMailer) is committed, so `composer install` is optional.
- `init.php` and `configuration/conn.php` are git-ignored and must be created from the samples.
