# Migrate to Multi-Tenant Gifting Platform

This plan outlines the architecture and steps required to transform the Birthday Gift Reveal application from a single-experience configuration into a multi-tenant platform. Users will be able to sign up, manage their own gift experiences, and share unique links with celebrants.

## User Review Required

> [!IMPORTANT]
> - All existing `data/gifts.json` data will be migrated into a "demo" experience within `data/gift_experiences.json` and the original `data/gifts.json` file will be deleted.
> - The application will require `flask-bcrypt` to securely handle user passwords.
> - The root route `/` will be completely replaced by the public marketing landing page. The birthday experience will move to `/g/<share_code>`.

## Open Questions

> [!WARNING]
> - Should I install the Python dependencies (`flask-bcrypt`) directly into your current environment during execution?
> - For the `editor.html` (where users build their gift experience), should I reuse parts of the existing `admin.css`/`admin.js` or write completely new ones in `dashboard.css`/`dashboard.js`? The specification mentions `dashboard.css`/`dashboard.js` but implies the editor layout is very similar to the old admin panel. I plan to put editor logic in `dashboard.js` and styling in `dashboard.css` to keep it separate from the `superadmin` assets.

## Proposed Changes

---

### Backend & Data Models

#### [MODIFY] `requirements.txt`
Add `flask-bcrypt==1.0.1`.

#### [MODIFY] `.gitignore`
Add `data/users.json` to prevent committing user data.

#### [NEW] `data/users.json`
Stores user credentials, bcrypt hashed passwords, and metadata.

#### [NEW] `data/gift_experiences.json`
Will replace `data/gifts.json`. It will store an array of experiences, each with its own `share_code`, `owner_id`, `celebrant_name`, and nested `gifts` array. We will seed a `demo` experience here.

#### [DELETE] `data/gifts.json`
Replaced by `gift_experiences.json`.

#### [MODIFY] `app.py`
- Add Bcrypt for password hashing.
- Add `login_required` and `require_superadmin` decorators.
- Implement `/api/auth/*` routes (login, signup, logout, me).
- Implement user-facing `/api/experiences/*` CRUD endpoints with owner authorization checks.
- Implement public `/api/public/<share_code>/*` endpoints (stripping financial fields).
- Implement superadmin routes.
- Update page routing: `/`, `/login`, `/signup`, `/dashboard`, `/editor`, `/editor/<exp_id>`, `/g/<share_code>`, `/superadmin`.

---

### Public & Auth Views

#### [MODIFY] `templates/index.html`
Repurpose into a marketing landing page. Pure CSS/SVG layout, Hero section, How It Works, Features, and CTAs.

#### [NEW] `templates/login.html` & `templates/signup.html`
Clean, centered authentication forms posting to the new API routes.

#### [NEW] `templates/experience.html`
Rename and modify the old `index.html` (the 4-screen birthday experience). Update API calls and JS variables to read from `share_code` and pre-fill `celebrant_name`.

#### [MODIFY] `static/js/main.js`
Update the API fetch paths from `/api/...` to `/api/public/<share_code>/...`. Extract `share_code` from the URL to load the correct experience data. Adjust the name entry screen to only ask for the "opener" name.

#### [MODIFY] `static/css/style.css`
Retain current birthday theme styling, adjust slightly if needed for the pre-filled celebrant name flow.

---

### Dashboard & Editor Views

#### [NEW] `templates/dashboard.html`
User dashboard showing a grid of their active and inactive experiences. Share code links and edit buttons.

#### [NEW] `templates/editor.html`
The new experience builder, taking the layout logic from the old `admin.html` but strictly for managing one experience at a time, enforcing ownership constraints.

#### [NEW] `static/css/dashboard.css` & `static/js/dashboard.js`
Styles and logic for the dashboard and the editor. Will include client-side QR code generation using `qrcode.js`.

---

### Superadmin View

#### [NEW] `templates/superadmin.html`
Renamed from `admin.html`. A high-level overview for platform admins (Basic Auth) to see users, experiences, and overall metrics.

#### [MODIFY] `static/js/admin.js`
Update to handle the superadmin endpoints.

## Verification Plan

### Automated Tests
- Server restart and syntax check.
- Attempt unauthorized access to `/dashboard` and `/editor` (expect redirect to login).
- Attempt unauthorized access to `/superadmin` (expect 401 Basic Auth).

### Manual Verification
- Create a new user account via `/signup`.
- Log in and verify redirection to `/dashboard`.
- Create a new gift experience in `/editor` and save a gift.
- Verify the unique `/g/<share_code>` link works in a separate session and displays the customized experience.
- Ensure financial/admin data is stripped from the public API response.
- Test the pre-seeded `/g/demo` route.
