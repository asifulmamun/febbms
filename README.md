# FEBBMS - February Blood Management System

A blood donation website in plain PHP and MySQL. Donors register and get approved by an admin, people in need post blood requests, anyone can search donors by blood group and district, and logged-in donors can offer to donate on a request. An admin panel manages donors and requests.

> Status: unfinished prototype, last worked on in May 2022. It has known security problems (see [docs/project-analysis.md](docs/project-analysis.md#known-issues)). Do not put it on a public server as is.

## Features

- Donor registration with admin approval (pending / approved)
- Blood requests with a request password so the requester can edit later
- Donor search by blood group, globally or by district (Bangladesh districts)
- Donate offers on a request (up to 3 bags per donor per request)
- Donor dashboard: profile, edit profile, change password, change mobile/email
- Password reset by email (PHPMailer over SMTP)
- Admin panel (SB Admin 2): donor lists, approve/block, request lists, edit/delete, charts
- Rebrandable site name, description, logo and menu in `init.php`

## Who made it and when

- Author: Al Mamun ([asifulmamun](https://github.com/asifulmamun)), Kuliarchar/Mithamain, Kishoreganj, Bangladesh. Web: https://asifulmamun.info
- Started in 2019; this repository's history has 11 commits by asifulmamun, from 18 April 2022 to 17 May 2022.
- Version in the original README: 2.3.2.

## Tech stack

PHP (plain, `mysqli`), MySQL / MariaDB, PHPMailer 6.5.1, Material Design Lite, SCSS, SB Admin 2 (Bootstrap 4, jQuery, DataTables, Chart.js).

## Run it locally

### 1. Requirements

- PHP 7.4 or newer with the `mysqli` extension (all files pass `php -l` on PHP 8.3)
- MySQL or MariaDB
- Either PHP's built-in server or XAMPP / WAMP / LAMP
- Optional: an SMTP account for password-reset mail

### 2. Get the code

```bash
git clone https://github.com/asifulmamun/febbms.git
cd febbms
```

With XAMPP, put the folder in `htdocs/` instead.

### 3. Create the database

1. Create an empty database, for example `febbms`, with `utf8mb4` or `utf8` collation.
2. Open `documentation/db.sql`. The `users` table line `` `donor_id` (11) NOT NULL `` has no column type, so the import fails at that table. It needs to read `` `donor_id` int(11) NOT NULL `` before you import.
3. Import the file with phpMyAdmin or:

```bash
mysql -u YOUR_USER -p febbms < documentation/db.sql
```

### 4. Configure

```bash
cp init-sample.php init.php
cp configuration/conn-sample.php configuration/conn.php
```

- In `configuration/conn.php`, set `$servername`, `$username`, `$password`, `$dbname` to your database. Fill the `$smtp_*` and `$sender_mail` values if you want password-reset mail.
- In `init.php`, set the site name, short name, description and logo. If the site lives in a sub-folder, set `$actual_home_link` (for example `$actual_link . '/febbms/'`).
- Both files are git-ignored. Do not commit them.

### 5. Start the site

```bash
php -S localhost:8000
```

Open http://localhost:8000/ (or http://localhost/febbms/ with XAMPP).

### 6. Make an admin

1. Register through **Registration** (`become-donor.php`).
2. Approve yourself and grant admin in the database:

```sql
UPDATE becomedonor SET profileStatus = 1 WHERE email = 'you@example.com';
INSERT INTO users (donor_id, role) SELECT id, 1 FROM becomedonor WHERE email = 'you@example.com';
```

3. Log in at `login.php`. Admins are sent to `/admin/`.

### 7. Logo and slider (optional)

Create `layout/assets/img/uploads/` (git-ignored). Put your logo there and set `$logo_link` in `init.php`. Put three or more images in `layout/assets/img/uploads/slider/` to replace the default slider.

### 8. Styles (optional)

Public styles are SCSS in `layout/assets/sass/<page>/style.scss`, compiled to `layout/assets/css/<page>/style.css` (compiled CSS is committed). Use any Sass compiler, for example:

```bash
npx sass layout/assets/sass/index/style.scss layout/assets/css/index/style.css
```

## Project layout

| Path | What it is |
|---|---|
| `*.php` in root | Public pages |
| `layout/templates/` | Page parts and shared header, nav, footer |
| `layout/assets/` | SCSS, compiled CSS, JS, images, district data |
| `configuration/` | Helpers, DB/SMTP config sample, mail wrapper, PHPMailer |
| `admin/` | Admin panel |
| `documentation/` | Author's original install notes and DB schema |
| `docs/` | Analysis, architecture, structure, plans, tasks, logs |

Full file map: [docs/structure.md](docs/structure.md). Architecture: [docs/architecture.md](docs/architecture.md).

## Known issues

The main ones, all listed with file names in [docs/project-analysis.md](docs/project-analysis.md#known-issues):

- The password-reset form changes any account's password without checking the token.
- Admin pages redirect guests only in the browser; the server code still runs.
- Passwords are stored as unsalted MD5.
- Password-reset mail fails because of a variable typo in `configuration/mail.php`.
- `documentation/db.sql` needs the `users.donor_id` type fixed before import.

## For AI agents

Read [AGENTS.md](AGENTS.md).

## Contact

Al Mamun - hello@asifulmamun.info - https://github.com/asifulmamun
