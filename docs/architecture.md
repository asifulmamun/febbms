# Architecture

## Request flow (public site)

Every public page is a PHP file in the repo root. Each one follows the same pattern:

1. `require_once './init.php'` starts the session and sets paths (`$tpl`, `$tpl_global`, `$css`, `$js`, `$img`, `$config`), site name, and the main menu.
2. `$template_name = basename(__FILE__, '.php')` picks the page's own stylesheet: `layout/assets/css/<template_name>/style.css`.
3. `layout/templates/global/header.php` loads `configuration/config.php` (helpers) and `configuration/conn.php` (DB connection, SMTP settings), then prints the HTML head and `nav.php`.
4. The page includes its body parts from `layout/templates/<page>/` (for example `content.php` for the form and `data.php` for the POST handler).
5. `layout/templates/global/footer.php` prints the footer and loads Material Design Lite JS and `global.js`.

All paths are relative (`./...`), so the site works from the web root or a sub-folder. `$actual_home_link` in `init.php` holds the public base URL for links that leave the site (sharing).

## Admin flow

`admin/` is a separate mini-app:

1. `admin/init.php` starts the session, sets `$tpl`, `$tpl_global`, `$tpl_config`, then includes `admin/config/permission.php`.
2. Pages include `admin/config/conn.php` (which loads `../configuration/conn.php`) and `admin/config/info.php` (site info, counters, `User_info`).
3. `admin/templates/global/header.php`, `nav.php`, `footer.php` wrap each page (SB Admin 2 layout; charts query the DB in the footer).
4. `process-donor.php` (set `profileStatus`) and `process-request.php` (`action=0` deletes a request) are GET endpoints called with `fetch`/AJAX from inline scripts in the `page-total_donors*.php` and `page-blood_request.php` pages.

See "Known issues" in [project-analysis.md](project-analysis.md): the permission check does not stop the script.

## Auth and roles

- Login (`login.php`) takes mobile or email plus password; the password is compared as an MD5 hash against `becomedonor.password`.
- Session keys: `$_SESSION['id']` (donor id), `$_SESSION['role']` (0 = donor; above 0 = admin).
- A donor counts as admin when a row with their id exists in `users`. Admins are sent to `./admin`, donors back two pages.
- `logout.php` clears `$_SESSION['id']`, destroys the session and goes back one page.
- Password reset (`forgot_pass.php`): stores `md5(email + rand(1,9999))` in `becomedonor.token`, mails a link with `email` and `token` through `push_mail()`, then lets the user set a new password.

## Database

Schema: `documentation/db.sql` (four tables).

| Table | Purpose | Key fields |
|---|---|---|
| `becomedonor` | Donors (also the login table) | `profileStatus` (0 pending, 1 approved), `bloodGroup`, `mobile`, `email`, `password`, `district`, `lastDateOfDonate`, `token` |
| `requestblood` | Blood requests | `requeststatus` (default 1), `bloodgroup`, `requiredonatebag`, `hospitalandaddress`, `password` (lets the requester edit later) |
| `users` | Admin list | `donor_id` (FK to `becomedonor.id`), `role` |
| `donate_event` | A donor's offer on a request | `id_requestblood`, `id_becomedonor`, `status`, `req_by_id`, `accept_*`, `approved_by` |

Blood groups are stored as text; `blood_group()` in `configuration/config.php` maps ids 1 to 8 to `A(+)`, `A(-)`, `AB(+)`, `AB(-)`, `B(+)`, `B(-)`, `O(+)`, `O(-)`.

## Configuration

| File | Tracked | Holds |
|---|---|---|
| `init-sample.php` -> `init.php` | sample only | Paths, site name, description, logo, menu |
| `configuration/conn-sample.php` -> `configuration/conn.php` | sample only | MySQL host, user, password, DB name; SMTP host, port, security, user, password, sender |
| `configuration/config.php` | yes | Helper functions and `Logged_user_info` class |
| `configuration/mail.php` | yes | `push_mail()` wrapper over PHPMailer |

User uploads (logo, slider images) go in `layout/assets/img/uploads/` (git-ignored). The slider uses `uploads/slider/` when it holds three or more images, else the default images.

## Styles

- Public: SCSS per page in `layout/assets/sass/<page>/style.scss`, sharing `_global/` and the MDL library partials. Compiled CSS is committed in `layout/assets/css/<page>/style.css`. No build script is wired up; the `.sass-cache` entry in `.gitignore` suggests a Sass desktop compiler was used.
- Admin: `admin/scss/` compiles to `admin/css/style.css` (SB Admin 2).
