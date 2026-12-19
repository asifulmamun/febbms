# File structure

Third-party folders are summarised, not listed file by file.

```
febbms/
├── README.md                     Project readme (what it is, history, run steps)
├── AGENTS.md                     Main agent guide
├── CLAUDE.md                     Points to AGENTS.md
├── .gitignore                    Ignores init.php, configuration/conn.php, uploads, node_modules
├── package.json / package-lock.json   npm metadata (gulp, @splidejs/splide; not used by PHP)
├── gulpfile.js                   Empty default gulp task
├── init-sample.php               Copy to init.php: paths, site name, logo, main menu
│
├── index.php                     Home: slider, latest requests, latest donors, updates
├── become-donor.php              Donor registration (form + handler in layout/templates/become-donor/)
├── request-blood.php             Post a blood request (layout/templates/request-blood/)
├── search.php                    Donor search page (global or by district)
├── search_result_become_donor.php   Paginated donor search results
├── details-donor-blood.php       One donor's public profile
├── details-request-blood.php     One request: details, donor offers, owner edit by request password
├── details-request-blood-process.php   GET endpoint: donate offer (max 3 per donor per request), session check
├── dashboard.php                 Donor dashboard: profile, edit profile, edit password, edit mobile/email
├── login.php                     Login by mobile or email; admins go to ./admin
├── login-facebook.php            Placeholder for a future Facebook login
├── logout.php                    Ends the session
├── forgot_pass.php               Password reset by email token
│
├── page/
│   ├── contact.php
│   ├── privacy-policy.php
│   └── terms-condition.php
│
├── configuration/
│   ├── config.php                Helpers: style(), main_menu(), countDonar(), blood_group(), dyas_Calculate(), get_user_info(), Logged_user_info
│   ├── conn-sample.php           Copy to conn.php: MySQL and SMTP settings
│   ├── mail.php                  push_mail() over PHPMailer
│   ├── composer.json / composer.lock   phpmailer/phpmailer 6.5.1
│   └── vendor/                   Composer autoloader + PHPMailer (committed)
│
├── layout/
│   ├── templates/
│   │   ├── global/               header.php, nav.php, footer.php, slider.php, share.php
│   │   ├── index/                request_blood.php, donor_blood.php, update_blood.php (home columns)
│   │   ├── become-donor/         content.php (form), data.php (insert)
│   │   ├── request-blood/        content.php (form), data.php (insert)
│   │   ├── search/               global_search.php, district_search.php
│   │   └── dashboard/            profile, edit_profile(+_update), edit_password(+_update), edit_ume
│   └── assets/
│       ├── sass/                 _global/, lib/_material-design-lite/, one folder per page with style.scss
│       ├── css/                  Compiled CSS, one folder per page (style.css)
│       ├── js/                   global/global.js, index/app.js, lib/material-design-lite/material.min.js
│       ├── img/default/          Logos, slider images, reset-mail header
│       └── resource/bd_district.json   Bangladesh districts
│
├── admin/                        Admin panel (SB Admin 2)
│   ├── init.php                  Session, paths, includes config/permission.php
│   ├── index.php                 Dashboard (counters, charts)
│   ├── config/
│   │   ├── conn.php              Loads ../configuration/conn.php
│   │   ├── info.php              Site_info (name, logo, counts), User_info
│   │   └── permission.php        Guest/non-admin redirect (client-side only)
│   ├── page-total_donors.php, page-total_donors-approved.php, page-total_donors-pending.php, page-total_donors-list.php
│   ├── page-edit_user.php        Edit a donor
│   ├── page-blood_request.php, page-blood_request-list.php, page-edit_blood_request.php
│   ├── process-donor.php         GET: set donor profileStatus
│   ├── process-request.php       GET: delete a request (action=0)
│   ├── templates/                content-index.php, global/header.php, nav.php, footer.php (charts)
│   ├── js/                       sb-admin-2(.min).js, customized.js
│   ├── css/style.css             Compiled admin CSS
│   ├── scss/                     SB Admin 2 SCSS sources
│   ├── img/                      undraw SVG illustrations
│   ├── gulpfile.js               SB Admin 2 build (missing its package.json; does not run)
│   └── vendor/                   bootstrap, jquery, jquery-easing, datatables, chart.js, fontawesome-free (~1,800 files)
│
├── documentation/                Author's original notes
│   ├── documentation.md          Install and customisation steps
│   ├── dev.md                    gulp setup notes
│   └── db.sql                    Database schema (4 tables)
│
├── docs/                         Project docs (see docs/index.md)
└── skills/task-log-manage/SKILL.md   Task and log workflow
```
