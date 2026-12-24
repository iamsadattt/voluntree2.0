# Voluntree 2.0

A Django-based volunteer management platform that connects **Volunteers**, **NGOs (Organizations)**, and **Platform Administrators** around event discovery, volunteer registration workflows, NGO verification, and event certificate issuance.

---

## Table of Contents

- [Overview & User Roles](#overview--user-roles)
- [Features](#features)
- [Architecture & Project Structure](#architecture--project-structure)
- [Tech Stack](#tech-stack)
- [Data Models](#data-models)
- [Core Workflows](#core-workflows)
- [URL Routes Reference](#url-routes-reference)
- [Prerequisites](#prerequisites)
- [Installation & Local Setup](#installation--local-setup)
- [Deploying to Vercel](#deploying-to-vercel)
- [Creating an Admin Account](#creating-an-admin-account)
- [Running the Test Suite](#running-the-test-suite)
- [Media & Static Assets](#media--static-assets)
- [Configuration Notes](#configuration-notes)
- [Known Limitations & Implementation Notes](#known-limitations--implementation-notes)

---

## Overview & User Roles

Voluntree uses a custom Django user model (`accounts.User`) extending `AbstractUser` with a `user_type` field supporting three roles:

| Role | `user_type` | Default Landing After Login | Capabilities |
| --- | --- | --- | --- |
| **Volunteer** | `volunteer` | `/events/` | Register, edit profile (bio, skills, interests, availability, photo), browse/search upcoming events, apply & withdraw, view public NGO profiles, view/preview/download earned certificates. |
| **NGO / Organization** | `ngo` | `/events/` | Register (starts as `pending`), edit organization profile & upload verification documents, create/edit/delete events with certificate templates (once `approved`), approve/reject volunteer applications, assign approved certificates to approved volunteers. |
| **Admin** | `admin` | `/admin-panel/dashboard/` | Access custom Admin Panel: view platform statistics, approve/reject NGOs, approve/reject & delete certificate templates, search & delete volunteers/NGOs/events, and edit `PlatformSettings`. Also supports Django's built-in `/admin/`. |

Unauthenticated visitors see the marketing/landing page at `/` and can browse public upcoming events (`/events/`), event details (`/events/<pk>/`), and public volunteer/NGO profiles.

---

## Features

### Public & Core (`core`)
- Responsive landing page with hero stats counter animation, features showcase, about section, and call-to-action links.
- Role-aware redirect on `/` for authenticated users (`admin` -> Admin Dashboard; `volunteer`/`ngo` -> Event List).

### Accounts & Profiles (`accounts`)
- Role-selection sign-up flow (`/accounts/register/`) routing to dedicated Volunteer and NGO registration forms.
- Unique email enforcement across all users (`User.email`) and unique registration numbers for NGOs (`NGO.registration_number`).
- Volunteer profile management: personal info, bio, date of birth, phone, address/city/country, comma-separated skills and interests, availability, profile picture upload, and tracked `hours_completed` / `events_completed`.
- NGO profile management: organization info, logo, website, contact info, address, comma-separated focus areas, verification document upload (`PDF`, `DOC`, `DOCX`), and approval status badge (`pending`, `approved`, `rejected`).
- Uploading a new verification document automatically moves an `approved` NGO back to `pending` for re-verification.
- Public profile views for both volunteers and NGOs.

### Events & Registrations (`events`)
- Public upcoming event listing (`/events/`) filtering out past events (`date >= timezone.now()`), with keyword search (title, description, location) and status filtering (`published`, `ongoing`, `completed`).
- Detailed event view showing banner image, NGO info, date/time, location, required skills tags, capacity/spots remaining, approved volunteer list, and role-specific actions.
- Event CRUD restricted to the owning `approved` NGO (with required certificate template upload on creation; optional replacement on edit, triggering admin re-approval).
- Volunteer event registration with duplicate, past-event, and full-capacity checks.
- Volunteer withdrawal flow and dedicated `My Events` dashboard (excludes withdrawn registrations).
- NGO registration management page to review volunteer profiles and approve/reject applications (enforcing `max_volunteers` capacity).

### Certificates (`certificates`)
- One-to-one certificate template attached to each `Event` (`Certificate`), validated for allowed extensions (`.pdf`, `.doc`, `.docx`, `.jpg`, `.jpeg`, `.png`) and max file size (10 MB).
- Admin approval gate before NGOs can distribute a certificate template.
- Bulk assignment UI (`/certificates/event/<event_id>/assign/`) with "Select All" support, restricted to the owning NGO and approved volunteers, preventing duplicate assignments.
- Volunteer certificate gallery (`/certificates/my-certificates/`) with download links and an inline PDF preview modal in client-side JavaScript.

### Custom Admin Panel (`admin_panel`)
- Protected by `@login_required` and `@user_passes_test(is_admin)` (`user.user_type == 'admin'`).
- **Dashboard**: Counts for total volunteers, total/approved/pending NGOs, total/upcoming events, aggregate volunteer hours, pending NGO alert banner, recent volunteers/NGOs, and upcoming published events table.
- **NGO Approvals**: Tabbed status filter (`pending`, `approved`, `rejected`, `all`), verification document links, and approve/reject/revoke actions.
- **Certificate Approvals**: Status filter tabs, search by event or NGO name, newest/oldest sorting, PDF preview/download links, and approve/reject-and-delete actions.
- **Users, NGOs & Events Management**: Searchable tables, status filtering on events, deletion actions (cascading where applicable), and event detail management view with inline certificate approval controls.
- **Platform Settings**: Singleton `PlatformSettings` model (`pk=1`, deletion disabled) exposing site info, email, event, registration, NGO, notification, and maintenance configuration fields.

---

## Architecture & Project Structure

```text
voluntree2.0/
├── .env.example                    # Example environment variables for local/production
├── .gitignore
├── README.md
├── requirements.txt                # Includes voluntree/requirements.txt
├── requirements-dev.txt            # Production deps + Selenium testing deps
└── voluntree/
    ├── .python-version             # Pins Python 3.12 for Vercel
    ├── requirements.txt            # Production dependencies (read by Vercel)
    ├── manage.py
    ├── db.sqlite3                  # Pre-existing local SQLite database file (ignored in git)
    ├── voluntree/                      # Django project configuration
    │   ├── __init__.py
    │   ├── asgi.py
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgi.py
    ├── core/                           # Landing page & authenticated redirects
    │   ├── apps.py
    │   ├── urls.py
    │   ├── views.py
    │   └── tests/
    │       └── test_views.py           # Selenium tests
    ├── accounts/                       # Custom User, VolunteerProfile, NGO auth & profiles
    │   ├── admin.py
    │   ├── apps.py
    │   ├── forms.py
    │   ├── models.py
    │   ├── urls.py
    │   ├── views.py
    │   ├── migrations/
    │   ├── templates/accounts/
    │   └── tests/                      # Unit (models, forms) & Selenium (views) tests
    ├── events/                         # Event CRUD & volunteer registration workflows
    │   ├── admin.py
    │   ├── apps.py
    │   ├── forms.py
    │   ├── models.py
    │   ├── urls.py
    │   ├── views.py
    │   ├── migrations/
    │   ├── templates/events/
    │   └── tests/                      # Unit (models, forms) & Selenium (views) tests
    ├── certificates/                   # Event certificate templates & volunteer assignments
    │   ├── admin.py
    │   ├── apps.py
    │   ├── forms.py
    │   ├── models.py
    │   ├── urls.py
    │   ├── views.py
    │   ├── migrations/
    │   ├── templates/certificates/
    │   └── tests/                      # Selenium tests
    ├── admin_panel/                    # Custom admin dashboard, approvals & settings
    │   ├── admin.py
    │   ├── apps.py
    │   ├── models.py
    │   ├── urls.py
    │   ├── views.py
    │   ├── migrations/
    │   ├── templates/admin_panel/
    │   └── tests/                      # Unit (models) & Selenium (views) tests
    ├── templates/
    │   ├── base.html                   # Shared layout for public, volunteer, and NGO pages
    │   └── core/home.html              # Landing page template
    ├── static/
    │   ├── css/                        # Page-scoped vanilla CSS (base, home, and per-app)
    │   └── js/                         # Page-scoped vanilla JS (no build step required)
    └── media/                          # Uploaded files (profiles, events, certificates)
        ├── certificates/templates/
        ├── events/
        └── profiles/
            ├── ngos/
            └── volunteers/
```

---

## Tech Stack

- **Backend**: Python (3.12+ / 3.13; IDE config targets Python 3.13), Django 5.2 (migrations generated with Django 5.2.6 / 5.2.7)
- **Database**: SQLite locally (fallback), PostgreSQL (via `DATABASE_URL` + `dj-database-url` + `psycopg[binary]`, e.g. Neon Postgres) in production
- **Frontend**: Django Templates, vanilla CSS, vanilla JavaScript (no Node.js / npm build pipeline)
- **Media Handling**: Pillow (`ImageField` support) + local filesystem in dev, Cloudflare R2 / S3-compatible object storage (`django-storages[s3]`) in production
- **Testing**: Django `TestCase` / `LiveServerTestCase`, Selenium, `webdriver-manager` (Chrome)

---

## Data Models

### `accounts`
- **`User`** *(extends `AbstractUser`)*
  - `user_type`: `'volunteer' | 'ngo' | 'admin'`
  - `email`: unique `EmailField`
- **`VolunteerProfile`** *(OneToOne -> `User`, `related_name='volunteer_profile'`)*
  - `phone`, `date_of_birth`, `bio`, `profile_picture` (`profiles/volunteers/`), `address`, `city`, `country`, `skills` (comma-separated), `interests` (comma-separated), `availability`, `hours_completed` (default `0`), `events_completed` (default `0`), `created_at`, `updated_at`
- **`NGO`** *(OneToOne -> `User`, `related_name='ngo_profile'`)*
  - `organization_name`, `registration_number` (unique), `description`, `logo` (`profiles/ngos/`), `website`, `phone`, `email`, `address`, `city`, `country`, `focus_areas` (comma-separated), `verification_document` (`ngo_documents/`), `status` (`'pending' | 'approved' | 'rejected'`, default `'pending'`), `approved_at`, `created_at`, `updated_at`

### `events`
- **`Event`** *(ForeignKey -> `NGO`, `related_name='events'`)*
  - `title`, `description`, `image` (`events/`), `date`, `location`, `required_skills` (comma-separated), `max_volunteers`, `status` (`'published' | 'ongoing' | 'completed'`, default `'published'`), `created_at`, `updated_at`
  - Helper methods: `get_registered_count()`, `get_pending_count()`, `get_available_spots()`, `is_full()`, `is_past()`, `has_certificate()`, `get_certificate_status()`
- **`EventRegistration`** *(ForeignKey -> `Event`, ForeignKey -> `User`; unique on `(event, volunteer)`)*
  - `status` (`'pending' | 'approved' | 'rejected' | 'withdrawn'`, default `'pending'`), `applied_at`, `updated_at`

### `certificates`
- **`Certificate`** *(OneToOne -> `Event`, `related_name='certificate'`)*
  - `certificate_file` (`certificates/templates/`), `status` (`'pending' | 'approved' | 'rejected'`, default `'pending'`), `uploaded_at`, `approved_at`, `rejected_at`
- **`CertificateAssignment`** *(ForeignKey -> `Certificate`, ForeignKey -> `User`; unique on `(certificate, volunteer)`)*
  - `assigned_at`

### `admin_panel`
- **`PlatformSettings`** *(singleton enforced with `pk=1`; `delete()` is a no-op; accessed via `PlatformSettings.load()`)*
  - Site info (`site_name`, `site_tagline`, `site_description`)
  - Email config (`admin_email`, `support_email`, `noreply_email`, `send_welcome_email`, `send_approval_emails`, `send_event_reminders`)
  - Event config (`require_event_approval`, `max_event_duration`, `min_volunteers_per_event`, `max_volunteers_per_event`, `event_cancellation_hours`, `auto_complete_events`)
  - Registration config (`allow_volunteer_registration`, `allow_ngo_registration`, `require_email_verification`, `min_volunteer_age`)
  - NGO config (`require_ngo_verification`, `auto_approve_verified_ngos`, `ngo_approval_time`)
  - Notification config (`enable_push_notifications`, `enable_sms_notifications`, `notify_on_new_event`, `notify_on_event_update`)
  - Maintenance (`maintenance_mode`, `maintenance_message`)

---

## Core Workflows

```text
1. NGO Onboarding
   NGO signs up (status = pending)
     -> Admin reviews at /admin-panel/ngo-approvals/
     -> Approved (status = approved, approved_at set)
     -> NGO can now create events

2. Event & Registration Lifecycle
   Approved NGO creates event + uploads certificate template (cert status = pending)
     -> Volunteer discovers event at /events/ and applies (registration status = pending)
     -> NGO reviews at /events/<pk>/manage/ and approves/rejects
     -> Approved volunteers can withdraw via /events/registration/<pk>/withdraw/

3. Certificate Approval & Distribution
   Admin reviews uploaded template at /admin-panel/certificates/ (or /admin-panel/event/<id>/detail/)
     -> If approved: NGO assigns certificate to approved volunteers at /certificates/event/<event_id>/assign/
     -> Volunteers view/download at /certificates/my-certificates/
     -> If rejected: Certificate record is deleted and NGO must upload a replacement
```

---

## URL Routes Reference

### Core & Django Admin
| Path | Name | Access | Description |
| --- | --- | --- | --- |
| `/` | `landing` | Public | Home page for guests; role-based redirect when logged in |
| `/admin/` | — | Staff / Superuser | Built-in Django admin interface |

### Accounts (`/accounts/`)
| Path | Name | Access | Description |
| --- | --- | --- | --- |
| `/accounts/register/` | `register` | Guest | Choose Volunteer or NGO sign-up |
| `/accounts/register/volunteer/` | `register_volunteer` | Guest | Volunteer registration form |
| `/accounts/register/ngo/` | `register_ngo` | Guest | NGO registration form |
| `/accounts/login/` | `login` | Guest | User login |
| `/accounts/logout/` | `logout` | Any | Log out and redirect to login |
| `/accounts/profile/` | `profile` | Authenticated | Own profile (redirects admin to dashboard) |
| `/accounts/profile/edit/volunteer/` | `edit_profile_volunteer` | Volunteer | Edit volunteer profile & avatar |
| `/accounts/profile/edit/ngo/` | `edit_profile_ngo` | NGO | Edit NGO profile, logo & verification doc |
| `/accounts/volunteer/<int:user_id>/` | `view_volunteer_profile` | Public | View a volunteer's public profile |
| `/accounts/ngo/<int:ngo_id>/` | `view_ngo_profile` | Public | View an NGO's public profile |

### Events (`/events/`)
| Path | Name | Access | Description |
| --- | --- | --- | --- |
| `/events/` | `event_list` | Public | Upcoming events list with search & status filter |
| `/events/<int:pk>/` | `event_detail` | Public | Event details & role-specific actions |
| `/events/create/` | `event_create` | Approved NGO | Create event with required certificate template |
| `/events/<int:pk>/edit/` | `event_edit` | Owning NGO | Edit event & optionally replace certificate |
| `/events/<int:pk>/delete/` | `event_delete` | Owning NGO | Confirm and delete event |
| `/events/<int:pk>/register/` | `event_register` | Volunteer | Submit registration application |
| `/events/registration/<int:pk>/withdraw/` | `event_withdraw` | Owning Volunteer | Withdraw from event |
| `/events/my-events/` | `my_events` | Volunteer | View active registrations |
| `/events/ngo-events/` | `ngo_events` | NGO | Manage NGO's created events |
| `/events/<int:pk>/manage/` | `manage_registrations` | Owning NGO | Review volunteer applications |
| `/events/registration/<int:pk>/approve/` | `approve_registration` | Owning NGO | Approve volunteer registration |
| `/events/registration/<int:pk>/reject/` | `reject_registration` | Owning NGO | Reject volunteer registration |

### Certificates (`/certificates/`)
| Path | Name | Access | Description |
| --- | --- | --- | --- |
| `/certificates/my-certificates/` | `my_certificates` | Volunteer | View, preview, and download assigned certificates |
| `/certificates/event/<int:event_id>/assign/` | `assign_certificates` | Owning NGO | Assign approved event certificate to approved volunteers |

### Admin Panel (`/admin-panel/`)
| Path | Name | Access | Description |
| --- | --- | --- | --- |
| `/admin-panel/dashboard/` | `admin_dashboard` | Admin | Platform metrics & recent activity |
| `/admin-panel/ngo-approvals/` | `admin_ngo_approvals` | Admin | Filter & review NGO registrations |
| `/admin-panel/ngo/<int:ngo_id>/approve/` | `admin_approve_ngo` | Admin (POST) | Approve an NGO |
| `/admin-panel/ngo/<int:ngo_id>/reject/` | `admin_reject_ngo` | Admin (POST) | Reject/revoke an NGO |
| `/admin-panel/ngo/<int:ngo_id>/detail/` | `admin_ngo_detail` | Admin | NGO detail & verification view |
| `/admin-panel/users/` | `admin_users` | Admin | List & search volunteers |
| `/admin-panel/user/<int:user_id>/detail/` | `admin_user_detail` | Admin | Volunteer detail & registration history |
| `/admin-panel/user/<int:user_id>/edit/` | `admin_user_edit` | Admin | Placeholder route *(coming soon)* |
| `/admin-panel/user/<int:user_id>/delete/` | `admin_user_delete` | Admin (POST) | Delete a volunteer user |
| `/admin-panel/ngos/` | `admin_ngos` | Admin | List & search NGOs |
| `/admin-panel/ngo/<int:ngo_id>/edit/` | `admin_ngo_edit` | Admin | Placeholder route *(coming soon)* |
| `/admin-panel/ngo/<int:ngo_id>/delete/` | `admin_ngo_delete` | Admin (POST) | Delete an NGO and its user account |
| `/admin-panel/events/` | `admin_events` | Admin | List, search & filter events |
| `/admin-panel/event/<int:event_id>/detail/` | `admin_event_detail` | Admin | View event details, registrations & certificate actions |
| `/admin-panel/event/<int:event_id>/edit/` | `admin_event_edit` | Admin | Placeholder route *(coming soon)* |
| `/admin-panel/event/<int:event_id>/delete/` | `admin_event_delete` | Admin (POST) | Delete an event |
| `/admin-panel/certificates/` | `admin_certificate_approvals` | Admin | Review, search & sort certificate templates |
| `/admin-panel/certificate/<int:certificate_id>/approve/` | `admin_approve_certificate_action` | Admin (POST) | Approve certificate template |
| `/admin-panel/certificate/<int:certificate_id>/reject/` | `admin_reject_certificate_action` | Admin (POST) | Reject & delete certificate template |
| `/admin-panel/certificate/<int:certificate_id>/detail/` | `admin_certificate_detail` | Admin | Certificate template & assignment details |
| `/admin-panel/event/<int:event_id>/certificate/approve/` | `admin_approve_certificate` | Admin (POST) | Legacy certificate approval endpoint (used by `admin_event_detail.html`) |
| `/admin-panel/event/<int:event_id>/certificate/reject/` | `admin_reject_certificate` | Admin (POST) | Legacy certificate rejection/deletion endpoint (used by `admin_event_detail.html`) |
| `/admin-panel/settings/` | `admin_settings` | Admin | Update singleton `PlatformSettings` |

---

## Prerequisites

- **Python** 3.12 or 3.13 (project IDE settings reference Python 3.13)
- **pip** (and `venv` recommended)
- **Google Chrome** *(only required to run the Selenium end-to-end test suites)*

---

## Installation & Local Setup

1. **Clone the repository and navigate to the project root:**

   ```bash
   git clone <repository-url>
   cd voluntree2.0
   ```

2. **Create and activate a virtual environment:**

   - **Windows (PowerShell):**
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Install dependencies:**

   - Runtime only:
     ```bash
     pip install -r requirements.txt
     ```
   - Runtime + Selenium browser test tools:
     ```bash
     pip install -r requirements-dev.txt
     ```

4. **Set local environment variable `DEBUG=True`** (defaults to `False` for production safety):

   - **Windows (PowerShell):**
     ```powershell
     $env:DEBUG="True"
     ```
   - **macOS / Linux:**
     ```bash
     export DEBUG=True
     ```

   *(See [.env.example](.env.example) for all supported environment variables.)*

5. **Move into the Django project directory and verify setup:**

   ```bash
   cd voluntree
   python manage.py check
   python manage.py migrate
   ```

   *(Note: A pre-populated `voluntree/db.sqlite3` may exist locally. Leave `DATABASE_URL` unset to use SQLite, or set `DATABASE_URL` to target PostgreSQL.)*

6. **Run the development server:**

   ```bash
   python manage.py runserver
   ```

   Open http://127.0.0.1:8000/ in your browser.

---

## Deploying to Vercel

The project is pre-configured for Vercel's native Django runtime (Python 3.12 via `voluntree/.python-version`, `voluntree/requirements.txt`, automatic `collectstatic` into `STATIC_ROOT`, PostgreSQL via `DATABASE_URL`, and Cloudflare R2 / S3-compatible media storage via `django-storages`).

1. **Provision a PostgreSQL database** (e.g., [Neon](https://neon.tech/)) and copy the `DATABASE_URL`.
2. **Provision a Cloudflare R2 bucket** (or any S3-compatible bucket) for persistent image/PDF uploads:
   - Create an R2 bucket (e.g., `voluntree-media`) and an API token with read/write permissions for that bucket.
   - Note your endpoint URL: `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`.
   - *(Optional)* Enable a public `r2.dev` subdomain or custom domain and set `AWS_S3_CUSTOM_DOMAIN`. If omitted, Django generates temporary signed URLs automatically.
3. **Run migrations and create your admin user against PostgreSQL:**
   ```powershell
   $env:DATABASE_URL="postgresql://..."
   cd voluntree
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py shell -c "from accounts.models import User; u = User.objects.get(username='YOUR_ADMIN'); u.user_type = 'admin'; u.save()"
   ```
4. **Push to GitHub and import into Vercel:**
   - Set **Root Directory** to `voluntree`.
   - Confirm Framework Preset detects **Django**.
   - Add the environment variables from [.env.example](.env.example): `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS=.vercel.app`, `CSRF_TRUSTED_ORIGINS=https://*.vercel.app`, `DATABASE_URL`, `AWS_STORAGE_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_ENDPOINT_URL`, `AWS_S3_REGION_NAME=auto` (and optional `AWS_S3_CUSTOM_DOMAIN`).
5. **Deploy** and smoke-test `/`, `/events/`, auth forms, file uploads, and `/admin-panel/dashboard/`.

---

## Creating an Admin Account

Because the custom Admin Panel checks `request.user.user_type == 'admin'`, a superuser created via `createsuperuser` must also have `user_type='admin'` set:

```bash
cd voluntree
python manage.py createsuperuser
```

Then assign `user_type = 'admin'` using Django shell (replace `YOUR_USERNAME`):

```bash
python manage.py shell -c "from accounts.models import User; u = User.objects.get(username='YOUR_USERNAME'); u.user_type = 'admin'; u.save()"
```

Alternatively, log in at `/admin/`, open your user record, set **User Type** to **Admin**, and save. You can then sign in at `/accounts/login/` and be redirected to `/admin-panel/dashboard/`.

---

## Running the Test Suite

Run commands from inside the `voluntree/` directory.

### Unit Tests (no browser required — 16 tests)

```bash
python manage.py test accounts.tests.test_models accounts.tests.test_forms events.tests.test_models events.tests.test_forms admin_panel.tests.test_models
```

### Selenium End-to-End Tests (requires Google Chrome & internet access for ChromeDriver download)

```bash
# Run all tests (unit + Selenium)
python manage.py test

# Or run an individual Selenium suite
python manage.py test core.tests.test_views
python manage.py test accounts.tests.test_views
python manage.py test events.tests.test_views
python manage.py test certificates.tests.test_views
python manage.py test admin_panel.tests.test_views
```

> **Note:** `certificates/tests/test_models.py` currently contains a duplicate copy of `CertificateFlowsTests` from `certificates/tests/test_views.py`, so running the full `python manage.py test` suite runs those 4 browser tests twice (41 test cases total: 16 unit + 25 Selenium).

---

## Media & Static Assets

- **Static files** live under `voluntree/static/` (`css/` and `js/`), collected into `STATIC_ROOT` (`voluntree/staticfiles/`) on deploy (served automatically by Vercel CDN).
- **Uploaded media files** use `django-storages[s3]` (Cloudflare R2 or any S3-compatible bucket) whenever `AWS_STORAGE_BUCKET_NAME` is configured, and fall back to local `voluntree/media/` (served at `/media/` when `DEBUG=True`) for local development:
  - Volunteer profile pictures: `profiles/volunteers/`
  - NGO logos: `profiles/ngos/`
  - NGO verification documents: `ngo_documents/`
  - Event images: `events/`
  - Certificate templates: `certificates/templates/`

---

## Configuration Notes

`voluntree/voluntree/settings.py` reads configuration from environment variables (see [.env.example](.env.example)):

- `SECRET_KEY`: set a strong random key in production (insecure fallback is for local development only)
- `DEBUG`: defaults to `False` (set `DEBUG=True` locally)
- `ALLOWED_HOSTS`: comma-separated; defaults to `.vercel.app,localhost,127.0.0.1`
- `CSRF_TRUSTED_ORIGINS`: comma-separated; defaults to `https://*.vercel.app`
- `DATABASE_URL`: PostgreSQL URL via `dj-database-url` (`conn_max_age=0`, `ssl_require=True`); falls back to local SQLite when unset
- `AWS_STORAGE_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_ENDPOINT_URL`, `AWS_S3_REGION_NAME`, optional `AWS_S3_CUSTOM_DOMAIN`: enables Cloudflare R2 / S3-compatible `S3Storage` (`default_acl=None`, `signature_version='s3v4'`, `file_overwrite=False`)
- `SECURE_PROXY_SSL_HEADER`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`: enabled automatically when `DEBUG=False`
- `AUTH_USER_MODEL = 'accounts.User'`, `LOGIN_URL = 'login'`, `LOGIN_REDIRECT_URL = 'landing'`, `LOGOUT_REDIRECT_URL = 'landing'`, `TIME_ZONE = 'UTC'`

---

## Known Limitations & Implementation Notes

This repository reflects the current state of the application and includes the following items worth knowing before extending or deploying:

- **Placeholder Admin Edit Views**: `admin_user_edit`, `admin_ngo_edit`, and `admin_event_edit` display `"Edit functionality coming soon!"` and their links are commented out in the admin templates.
- **`PlatformSettings` Not Yet Enforced**: Settings saved at `/admin-panel/settings/` are persisted in the database, but flags such as `maintenance_mode`, `allow_volunteer_registration`, `require_event_approval`, email triggers, and volunteer min/max limits are not yet enforced by middleware or views.
- **Volunteer Hours Tracking**: `VolunteerProfile.hours_completed` and `events_completed` are stored on the model and summed on the Admin Dashboard, but are not automatically updated when events finish. Note that the dashboard card displays the subtitle `"Completed this month"` while summing all stored hours.
- **Certificate Rejection Behavior**: Rejecting a certificate in the Admin Panel deletes the `Certificate` record so the NGO must upload a replacement, rather than retaining a record with `status='rejected'`.
- **Direct POST Parsing in Profile Edits**: `edit_profile_volunteer` and `edit_profile_ngo` update model fields directly from `request.POST` and `request.FILES` without Django `ModelForm` validation.
- **GET-Triggered Actions**: `user_logout`, `event_register`, `event_withdraw`, `approve_registration`, and `reject_registration` do not restrict the HTTP method to `POST` in the view logic (event/registration buttons do submit POST forms with CSRF tokens, while logout uses a link).
- **Pagination Templates Only**: Admin list templates include pagination HTML blocks, though the views currently return unpaginated querysets.
- **Previously Tracked Dev Files**: `.gitignore` excludes `voluntree/db.sqlite3` and `voluntree/media/` for future commits, though previously committed copies remain tracked in Git history until untracked with `git rm --cached`.
- **PDF Preview Fallback**: `voluntree/static/js/certificates/my_certificates.js` uses native `<object>`/`<iframe>` PDF embedding by default (`useGoogleViewer = false`).
