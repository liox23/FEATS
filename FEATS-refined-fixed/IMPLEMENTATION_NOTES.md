# FEATS implementation notes

## Changes in this revision

### First administrator setup
- Removed the setup-code requirement from the first-administrator signup API and UI.
- The first administrator is activated automatically and receives the next generated `ADV-####` staff ID.
- Additional staff accounts no longer require an applicant-entered staff code. They remain pending until an active administrator approves them; approval generates the next `OFC-####` or `ADV-####` ID.
- The signup transaction now writes the user record and commits it before returning success. This also fixes a persistence gap in the previous signup handler.
- Staff IDs are generated centrally at approval, avoiding an unavailable signup field and preventing applicant-selected ID collisions.

### Staff registration and fee permissions
- Removed the staff-code requirement from subsequent staff signup; staff IDs are generated when an administrator approves the account.
- Administrators and collectors can publish and assign fees. Server-side authorization enforces the same rule.
- Collectors still handle payment verification and event operations; this change does not grant administrators those collector-only actions.

## Authentication form feedback
- Removed the setup-code input from the registration page.
- Added a short first-admin explanation on the bootstrap screen.
- Changed authentication error styling to normal document flow, with wrapping and a subtle error panel. This avoids fixed grid-row placement causing overlapping or displaced error messages.

### Files changed
- `server.cjs` — bootstrap logic, signup transaction persistence, staff-code collision validation.
- `index.html` — removed setup-code field and added first-admin note.
- `script.js` — removed setup-code payload and displays the bootstrap note.
- `management.js` — simplified bootstrap UI synchronization.
- `style.css` — responsive authentication error and bootstrap-note styling.
- `README.md`, `USER_GUIDE.md` — updated setup instructions.
- `tests/server.cjs`, `tests/management.cjs`, `tests/connected-browser.cjs` — adjusted tests for no-code first-admin setup.

## Local-project setup flow (current)
1. Start FEATS with an empty/new database.
2. The application detects that there is no active administrator and opens administrator registration.
3. Create the administrator using name, email, and password. No setup code or manually chosen staff ID is needed.
4. FEATS activates the account and assigns the first available ADV staff ID.
5. Future staff register without a staff code. The administrator reviews the request and approves it; FEATS then assigns the staff ID.

## Important: safer approach before real school deployment

The current no-code first-admin flow is intentionally simple for a local project/demo. It is **not sufficient as-is for an internet-accessible school deployment**: a person who reaches an uninitialized server first could attempt to claim the first administrator account.

For a real deployment, use a separate owner-controlled initialization step:
- Generate a one-time bootstrap secret during installation, or require an administrator-creation command to run on the server computer.
- Restrict the bootstrap action to localhost or an authenticated deployment console; do not expose an open first-admin registration endpoint to the school network or internet.
- Perform the “no active administrator?” check and creation atomically in the database transaction, as the signup handler now does.
- Permanently close bootstrap after the first administrator is created; do not allow reset through ordinary signup.
- Require HTTPS, secure session-cookie settings, server/network access controls, backups, and a reviewed privacy/data-retention policy before storing real student and payment data.

The safer initialization can be added later without changing the normal staff approval workflow or existing user records.

## Validation performed
- `node --check server.cjs`
- `node --check script.js`
- `node --check management.js`
- `node tests/server.cjs` — PASS
- `node tests/management.cjs` — PASS

The project declares Node.js `>=24`. The above server test scripts also passed under the available Node.js 22 runtime in this workspace, but use Node.js 24+ for the intended supported environment. The connected Chrome browser test was updated but not run in this environment.
