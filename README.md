[README.md](https://github.com/user-attachments/files/36319523/README.md)# FEATS — Fee, Event & Attendance Tracking System

FEATS is a role-based web application for managing student fees, payment records, campus events, and attendance in one shared workspace. It is built with a lightweight Node.js server, SQLite database, and a browser-based interface.

Students can view their personal fee and attendance records, submit payment details, and register for events. Collectors handle payment verification and event operations, while administrators oversee accounts, the official student roster, reporting, and backups.

> **Project status:** This repository contains a local/shared-server project implementation. It is suitable for demonstration and controlled testing. Review the deployment and security notes below before using it with real student or payment data.

## Contents

- [Key features](#key-features)
- [User roles](#user-roles)
- [Technology stack](#technology-stack)
- [How the system works](#how-the-system-works)
- [Requirements](#requirements)
- [Installation and setup](#installation-and-setup)
- [Running FEATS](#running-feats)
- [Network access](#network-access)
- [Testing](#testing)
- [Data storage and backups](#data-storage-and-backups)
- [Security and deployment considerations](#security-and-deployment-considerations)
- [Current limitations](#current-limitations)
- [Project structure](#project-structure)
- [License and bundled libraries](#license-and-bundled-libraries)

## Key features

### Student records and roster verification
- Student registration with name, email, Student ID, course, section, and year level.
- Administrator-managed school roster import through CSV or Excel `.xlsx`.
- Student identity verification against the imported roster.
- Official roster details become authoritative after verification.
- Student profile and personal record views.

### Fee and payment management
- Organization-wide fee creation and assignment.
- Student payment tickets with `Requested`, `Pending`, `Paid`, and `Rejected` statuses.
- GCash, Maya, and cash payment methods.
- Payment screenshot submission for supported wallet payments.
- Collector review, verification, or rejection of submitted payments.
- Printable payment receipts and transaction history.
- Payment-channel information managed by authorized staff.

### Events and attendance
- Event creation, editing, publishing, and check-in controls.
- Student event registration.
- Personal student QR codes and event QR check-in.
- QR scanning through a camera, image upload, or manual code entry.
- Duplicate attendance prevention and registration checks.
- Attendance records and monitoring lists.

### Administration and reporting
- Staff account approval and account activation/deactivation.
- Generated staff IDs after approval.
- Student roster management and verified student-record correction.
- Searchable and filterable payment and attendance records.
- CSV exports and printable views.
- In-app notifications and role-targeted announcements.
- Audit trail for successful sign-ins and record changes.
- Administrator backup creation, validation, and restore tools.
- Account password changes and administrator-assisted recovery.

## User roles

| Role | Main responsibilities |
|---|---|
| **Student** | View personal fees and transactions, submit payment details, register for events, check in, and view or export personal records. |
| **Collector / Officer** | Publish and manage fees, configure payment channels, verify or reject payments, manage events, record attendance, and view operational reports. |
| **Administrator** | Approve and disable staff accounts, manage the student roster, correct student account details, manage backups and restore, and oversee records and reports. |

Access is enforced by server-side role and ownership checks. A generated staff ID identifies an approved staff account; the ID itself does not grant access.

## Technology stack

| Component | Technology |
|---|---|
| Front end | HTML, CSS, JavaScript |
| Back end | Node.js |
| HTTP server | Node.js built-in `http` module |
| Database | SQLite using Node.js built-in `node:sqlite` |
| Authentication | Server-managed sessions and HTTP cookies |
| Password storage | Salted `scrypt` password hashes |
| QR generation | QRCode.js |
| QR scanning | jsQR |
| Excel roster support | ExcelJS |
| Automated checks | Node.js test scripts and Chrome browser tests |

The application uses locally bundled browser libraries in `assets/vendor`, so the running application does not need to download those libraries from a third-party service.

## How the system works

FEATS runs as a **shared server application**:

1. The Node.js server starts and serves the web interface and application API.
2. The server reads and updates the SQLite database stored in the project's `data` directory.
3. Students and staff open the application through a browser and connect to the same server address.
4. The server authenticates requests, checks account roles and record ownership, and persists authorized changes.
5. The browser refreshes shared records periodically so connected users can see updates.

Opening `index.html` directly or using a static development server such as VS Code Live Server does **not** start the FEATS API. Start the Node.js application instead.

## Requirements

- **Node.js 24 or newer**
- Windows is supported by the included `start.cmd` launcher and PowerShell commands.
- A modern web browser.
- Google Chrome is required for the connected browser test suite.

Check your installed Node.js version:

```powershell
node --version
```

## Installation and setup

1. Download or clone this repository.
2. Open the project folder in a terminal.
3. Confirm that Node.js 24 or newer is installed.
4. Start FEATS using the instructions below.

For example, after cloning:

```powershell
git clone <your-repository-url>
cd FEATS
```

The application can be started without installing npm dependencies because the browser libraries it needs are bundled locally. To install the declared development dependency used by the test workflow, run:

```powershell
npm.cmd install
```

Do not commit your local database, backup files, or private configuration to a public repository.

## Running FEATS

### Windows — easiest method

Double-click `start.cmd` in the project folder. Keep the terminal window open while using the application.

### Using PowerShell or the VS Code terminal

```powershell
npm.cmd start
```

The server normally runs at:

```text
http://localhost:3000
```

Open that address in your browser. If the port is already in use, stop the other process or choose another port:

```powershell
$env:PORT=3001
npm.cmd start
```

Then open `http://localhost:3001`.

To stop the server, focus the terminal and press `Ctrl+C`.

### First administrator setup

On a new, empty database, FEATS displays the first-administrator registration flow. The first administrator is activated immediately and receives an automatically generated `ADV-####` staff ID.

After the first administrator exists:
- Students can register through the student registration flow.
- Additional administrators and collectors can register without entering a staff code.
- Additional staff accounts remain pending until an active administrator reviews and approves them.
- FEATS generates the staff ID when the account is approved.

**Important:** The current first-administrator bootstrap is simplified for a local project/demo. It is not a secure public deployment initialization process. See [Security and deployment considerations](#security-and-deployment-considerations).

## Network access

By default, FEATS listens on `127.0.0.1`, so it is available only on the computer running the server.

To allow other devices on the same local network to connect, set the host before starting the server:

```powershell
$env:HOST="0.0.0.0"
npm.cmd start
```

Other devices can then open:

```text
http://<server-LAN-IP>:3000
```

Use the server computer's LAN IP address in place of `<server-LAN-IP>`. Keep the server running and ensure the devices are allowed to communicate over the local network.

Camera-based QR scanning requires **localhost or HTTPS** and browser camera permission. QR image upload and manual code entry are also available.

## Testing

Run the server and management tests:

```powershell
npm.cmd test
```

Run the connected browser tests:

```powershell
npm.cmd run test:browser
```

The browser suite uses Google Chrome on Windows and isolated temporary databases. The test workflow covers core server and management behavior, payment and attendance flows, management forms, roster import, recovery, exports, and backup/restore operations.

## Data storage and backups

The SQLite database is stored at:

```text
data/feats.sqlite
```

SQLite may also create temporary `-wal` and `-shm` files while the database is in use. Do not manually delete or edit these files while FEATS is running.

Automatic logical backups are stored in:

```text
data/backups/
```

FEATS creates a snapshot at startup and periodically while running. The latest 14 automatic snapshots are retained. Administrators can also create and download backups through the application.

Backups contain private account and organization information. Store them securely and keep separate copies in protected storage. A backup checksum helps detect corruption; it is **not encryption or a digital signature**.

The `data/` directory is ignored by Git. Keep it that way when publishing the source code.

## Security and deployment considerations

Before using FEATS with real student information or deploying it beyond a controlled local demonstration:

- Replace the simplified first-admin signup bootstrap with an owner-controlled, one-time initialization process. The current first person reaching an uninitialized server may be able to claim the first administrator account.
- Use HTTPS and configure secure session cookies with `FEATS_SECURE_COOKIES=1` when running behind HTTPS.
- Restrict network access to trusted users and devices; do not expose the development server directly to the public internet.
- Protect the SQLite database, uploaded payment proofs, backup files, and server computer with appropriate access controls.
- Establish an approved privacy, retention, and backup policy for student and payment-related data.
- Review the implementation and deployment configuration for the institution's security and operational requirements.

The application includes server-side role and ownership checks, session revocation when accounts are disabled or passwords change, password hashing, and audit logging. These controls do not replace a full security review or secure production hosting configuration.

## Current limitations

The following integrations are not implemented as live external services:

- GCash or Maya payment settlement and automatic transaction confirmation.
- Direct integration with an official registrar or student information system.
- Google sign-in.
- Outbound email or SMS notifications.
- Public production hosting and managed deployment.

Wallet transfers happen outside FEATS. Payment screenshots and transaction details are reviewed manually by authorized staff. Notifications and announcements are in-app only.

## Project structure

```text
FEATS/
├── assets/
│   ├── events/             # Built-in event cover illustrations
│   ├── payments/           # Payment channel images
│   └── vendor/             # Locally bundled browser libraries and licenses
├── data/                   # Local SQLite database and backup files (not for Git)
├── tests/                  # Server, management, and browser tests
├── index.html              # Main application interface
├── style.css               # Application styles
├── script.js               # Front-end application behavior
├── server.cjs              # Node.js HTTP server, API, and data operations
├── management.cjs          # Administrative workflows and management logic
├── management.js           # Front-end management interface behavior
├── start.cjs               # Application launcher
├── start.cmd               # Windows launcher
├── recover-account.cjs     # Server-owner account recovery utility
├── USER_GUIDE.md           # Detailed user and administrator guide
├── REQUIREMENTS.md         # Requirements coverage summary
├── IMPLEMENTATION_NOTES.md # Implementation changes and deployment notes
├── package.json            # Project metadata and npm scripts
└── README.md               # Project overview and setup instructions
```

## License and bundled libraries

No repository-wide software license is specified in the project files. Add an appropriate `LICENSE` file before distributing or reusing the project.

Third-party browser libraries are bundled locally:
- [QRCode.js](https://github.com/davidshimjs/qrcodejs) — MIT
- [jsQR](https://github.com/cozmo/jsQR) — Apache-2.0
- [ExcelJS](https://github.com/exceljs/exceljs) — MIT

Their license notices are included in `assets/vendor`. Review each dependency's license terms when redistributing the project.

