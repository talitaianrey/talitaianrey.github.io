# SUNN Lost & Found

A complete campus lost-and-found web application for the **State University of Northern Negros**, built with plain PHP 8 and MySQL/MariaDB. Students report lost or found items, follow the status of every report, browse approved items, and file a private ownership claim. An administrator reviews submissions, verifies ownership proof, records decisions, and keeps an audit trail.

The project deliberately avoids a framework so it can run on a standard XAMPP installation with no Composer or build step.

---

## 1. Quick start (XAMPP)

1. Start **Apache** and **MySQL** from the XAMPP Control Panel.
2. Copy the project folder to `C:\xampp\htdocs\db_talita_lost_and_found` (the repository already sits there).
3. Import the database:
   - Open <http://localhost/phpmyadmin>, or run:
     ```bat
     C:\xampp\mysql\bin\mysql.exe -u root < database\schema.sql
     C:\xampp\mysql\bin\mysql.exe -u root < database\seed_demo.sql
     ```
   - `schema.sql` creates the database, tables and categories, plus the administrator account.
   - `seed_demo.sql` is optional: it adds three student accounts, sample reports, claims and audit entries for a realistic demo.
4. Open <http://localhost/db_talita_lost_and_found/>.

If your MySQL account has a password, or the URL path is different, edit `config/config.php`:

```php
define('APP_BASE', '/db_talita_lost_and_found');
define('DB_HOST', '127.0.0.1');
define('DB_NAME', 'db_talita_lost_and_found');
define('DB_USER', 'root');
define('DB_PASS', '');
```

> **Security note:** `APP_DEBUG` is already set to `false` in `config/config.php`. Set it to `true` only while developing, and never on a public deployment.

---

## 2. Default accounts

| Role | Email | Password | Notes |
|---|---|---|---|
| Administrator | `admin@sunn.edu.ph` | `Admin@12345` | Forced to change the password at first sign-in. |
| Student | `maria@sunn.edu.ph` | `Student@12345` | Demo account (from `seed_demo.sql`). |
| Student | `juan@sunn.edu.ph` | `Student@12345` | Demo account. |
| Student | `ana@sunn.edu.ph` | `Student@12345` | Demo account. |

The administrator is redirected to **My account** and cannot use the rest of the system until the default password is replaced. This is enforced on every request.

---

## 3. What the system does

### Student features
- Register with a SUNN email, student number and private contact number.
- Report a **lost** or **found** item with category, description, location, date and (for found items) the current custody location.
- Track each report through **Pending → Approved / Rejected / Returned**, with administrator remarks.
- Browse the approved board and search/filter by type, category or keyword.
- Open an approved found item and file a **private ownership claim** describing details only the real owner would know.
- Follow claim status and read the administrator's verification notes.
- Update the private contact number and change the password.
- See a privacy explanation at **Privacy & ownership**.

### Administrator features
- Dashboard with pending reports, pending claims, student count, returned items and recent audited activity.
- Searchable/filterable queue of every report, including reporter identity and contact details.
- Approve, reject, reopen or mark reports returned, with mandatory remarks for rejections.
- Review ownership claims, compare proof with the physical item, and record verification notes.
- Verifying a claim automatically marks the found item **Returned** and rejects other pending claims.
- Full audit trail of sign-ins, report decisions, claim decisions, password changes and profile updates.
- Protection against conflicts of interest: the administrator cannot review a report they submitted themselves.

---

## 4. Ownership verification and privacy

Privacy is enforced in the query layer, not just hidden in CSS.

| Data | Student (not owner) | Reporter / claimant | Administrator |
|---|---|---|---|
| Item name, category, description, location, date, status | Yes (approved items only) | Yes | Yes |
| Reporter name, email, student number, contact | **No** | Own record only | Yes |
| Claim proof and claim contact | **No** | Own claim only | Yes |
| Admin verification notes | **No** | Own claim only | Yes |
| Audit log | No | No | Yes |

Key implementation details:

- `Report::find()` is the public-safe query: it never selects reporter identity columns.
- `Report::findWithReporter()` is only called after the controller confirms the current user is the owner or an administrator.
- Pending, rejected and returned reports are only visible to their owner and the administrator.
- A claim can only be filed by a student, on an **approved found report**, and never on a report they submitted themselves.
- The database enforces **one claim per user per item** with a unique key.
- A found item cannot be marked Returned until a claim is verified. The verification action itself closes the item.
- Pictures are not stored, so private documents and identity photos never enter the system.

---

## 5. Technology and structure

- **PHP 8.0+** (tested on PHP 8.0.30), PDO with native prepared statements.
- **MySQL 5.7+/MariaDB 10.4+**, InnoDB, `utf8mb4`.
- No framework, no Composer, no external CDN assets.
- System font stack, inline SVG icons, hand-built responsive CSS.
- Session hardening: HttpOnly, SameSite=Lax, strict mode, ID regeneration, 30-minute idle timeout.
- CSRF tokens on every POST form, output escaping with `e()`, CSP and other security headers.
- Login throttling after five failed attempts.
- Password hashing with `password_hash()` / `password_verify()`.

```text
db_talita_lost_and_found/
├─ index.php                  Front controller and route table
├─ config/
│  ├─ config.php              App constants, secure session bootstrap
│  └─ database.php            PDO singleton
├─ app/
│  ├─ core/                   Auth, Validator, helpers, view renderer
│  ├─ models/                 User, Category, Report, Claim, AuditLog
│  ├─ controllers/            Auth, Report, Claim, Admin
│  └─ views/
│     ├─ layouts/             App, public and auth layout wrappers
│     ├─ pages/               Home and privacy pages
│     ├─ auth/                Login, register, profile
│     ├─ reports/             Create, my reports, browse, detail
│     ├─ claims/              File, list, detail
│     ├─ admin/               Dashboard, queues, review panels, audit
│     └─ errors/              Error page
├─ public/assets/
│  ├─ css/app.css             Full design system and responsive rules
│  ├─ js/app.js               Navigation, flashes, password toggle, counters
│  └─ img/logo.svg, logo.png  LF logo (vector + transparent raster)
├─ database/
│  ├─ schema.sql              Tables, categories, administrator account
│  └─ seed_demo.sql           Optional demo students, reports, claims, logs
├─ docs/
│  ├─ SUNN_Lost_and_Found_Website_Guide.pptx
│  └─ screenshots/            Screenshots used in the guide
├─ README.md
└─ .htaccess                  Directory and file protection
```

---

## 6. Route map

All routes use `index.php?r=route`.

| Route | Method | Access | Purpose |
|---|---|---|---|
| `home` | GET | Public | Landing page |
| `privacy` | GET | Public | Privacy and verification policy |
| `login`, `register` | GET/POST | Guest | Authentication |
| `logout` | POST | Signed in | End session |
| `dashboard` | GET | Student | Student overview |
| `report/lost`, `report/found` | GET | Student | Report forms |
| `report/store` | POST | Student | Save a report |
| `reports` | GET | Student | My reports + filters |
| `browse` | GET | Signed in | Approved items board |
| `report/view` | GET | Owner/admin, or approved for students | Report detail |
| `claim/create`, `claim/store` | GET/POST | Student | File a claim |
| `claims`, `claim/view` | GET | Student | Own claims |
| `profile`, `profile/update`, `profile/password` | GET/POST | Signed in | Account settings |
| `admin` | GET | Admin | Admin dashboard |
| `admin/reports`, `admin/report` | GET | Admin | Report queue and review |
| `admin/report/status` | POST | Admin | Approve / reject / return |
| `admin/claims`, `admin/claim` | GET | Admin | Claim queue and review |
| `admin/claim/review` | POST | Admin | Verify / reject ownership |
| `admin/audit` | GET | Admin | Audit trail |

---

## 7. Status and decision rules

Report statuses:

- **Pending** → the student submitted it; no public visibility.
- **Approved** → visible on the approved board; found items may receive claims.
- **Rejected** → closed with an administrator remark; pending claims are rejected automatically.
- **Returned** → the item is back with its owner. For found items, this requires a verified claim.

Allowed transitions: `pending → approved|rejected`, `approved → returned|rejected`, `rejected → approved`, `returned → approved`.

Claim statuses: **Under review → Verified owner / Rejected**. Verification notes require at least 10 characters; rejection notes require at least 5.

---

## 8. Resetting the demo data

To return to the original demo state:

```bat
C:\xampp\mysql\bin\mysql.exe -u root < database\schema.sql
C:\xampp\mysql\bin\mysql.exe -u root < database\seed_demo.sql
```

This **drops and recreates** the five application tables. Do not run it on a database that contains real records.

---

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| "Database setup needed" page | Start MySQL in XAMPP, then import `database/schema.sql`. |
| `Access denied for user 'root'` | Set `DB_PASS` in `config/config.php`. |
| CSS or logo missing | Confirm the folder name matches `APP_BASE`; the app links to `/db_talita_lost_and_found/public/assets/...`. |
| 404 on every route except home | Make sure the request goes through `index.php?r=...`; the app does not use path rewriting. |
| Administrator cannot open admin pages | The seeded admin must change the default password first. |
| Locked out after failed sign-ins | Wait five minutes; throttling is stored in the session. |
| Blank page with debug on | Check `error_log` and the on-screen exception message; `APP_DEBUG` shows details. |

---

## 10. Deliverables

- **Logo:** `public/assets/img/logo.svg` (vector) and `public/assets/img/logo.png` (1024 × 1024, transparent).
- **Website guide:** `docs/SUNN_Lost_and_Found_Website_Guide.pptx` — setup, roles, workflows, privacy, database, security and troubleshooting, with speaker notes.
- **Screenshots:** `docs/screenshots/`.
- **Design reference:** the original 13-slide PDF deck supplied with the project brief.

---

## 11. Project context

This is a school project for the **State University of Northern Negros**. It is not connected to official university records. Sample names, email addresses, student numbers and contact details in `seed_demo.sql` are fictional and should be replaced before any real deployment.

