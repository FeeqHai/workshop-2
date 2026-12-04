# iPetro – Equipment Inspection Management System

A web app that takes plant equipment inspections off paper. Inspectors plan and carry out inspections, attach photos and notes, and submit reports. Supervisors review and approve them, and admins manage users and keep an audit trail.

Built by a five-person student team for the UTeM Workshop 2 course (Nov 2025 to Jan 2026).

## What it does

| Area | What users can do |
| --- | --- |
| **Equipment** | Register equipment and keep its details in one place, with live updates |
| **Inspection planning** | Schedule inspections on a calendar and assign them to inspectors |
| **Inspection execution** | Fill in inspection forms on site, upload photos, and write rich-text notes. Save drafts and preview them before submitting |
| **Reports** | Submit reports, generate print-ready A4 reports (PDF through the browser's print), and browse inspection history |
| **Supervisor review** | Monitor tasks, and approve or reject submitted reports with a reason |
| **Administration** | Manage users and roles, activate or deactivate accounts, force password resets, and view audit logs |
| **Sessions** | Logs out idle users, allows one active login per user, and lets admins force a logout |
| **Notifications & storage** | In-app notifications and a file manager for shared documents |
| **Look and feel** | Light and dark themes |

## Roles

| Role | Main screens |
| --- | --- |
| **Inspector** | Equipment, inspection plan, inspection forms and execution, report submission, history |
| **Supervisor** | Everything an inspector sees, plus task monitoring and supervisor review |
| **Admin** | User management, audit logs, settings, document upload |

The app shows each role only its own pages. Server-side access rules are written in `firestore.rules`.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite 7, React Router 7 |
| UI | Mantine 8 (core, dates, forms, modals, notifications, dropzone, Tiptap rich text), Tabler icons |
| Calendar and charts | FullCalendar, Chart.js |
| Backend | Firebase Authentication, Cloud Firestore, Cloud Storage |
| Server functions | Firebase Cloud Functions (Node 20), for example removing a user completely |

## How it's built

```
src/
├── auth/         Login, forgot and reset password
├── components/   Shared UI: layout (header, sidebar), image upload, inspection views
├── hooks/        For example useIdleTimer for session timeouts
├── pages/        One file per screen, plus admin/ and supervisor/ sub-folders
├── routes/       router.jsx: all routes, behind a PrivateRoute login check
├── services/     All Firebase reads and writes (inspection, equipment, user, audit, notification, settings)
└── firebase.jsx  Firebase setup
functions/        Cloud Functions
docs/             Developer notes: user management, sessions, testing guide, git workflow
```

Pages never talk to Firebase directly. They call a service in `src/services/`, which keeps the database code in one place.

## Run it locally

You need Node.js 20 or later and access to a Firebase project.

```bash
git clone https://github.com/FeeqHai/workshop-2.git
cd workshop-2
npm install
npm run dev        # starts the app at http://localhost:5173
```

Other scripts:

```bash
npm run build      # production build in dist/
npm run preview    # serve the production build
npm run lint       # ESLint
```

To use your own Firebase project, replace the config in `src/firebase.jsx`. Then deploy the rules and functions with the Firebase CLI:

```bash
firebase deploy --only firestore:rules,functions
```

## Documentation

- [User management](docs/USER_MANAGEMENT.md)
- [Session management](docs/SESSION_MANAGEMENT.md)
- [Testing guide](docs/TESTING_GUIDE.md)
- [Git workflow](docs/git-workflow.md)
- [Project analysis](docs/project_analysis.md)

## Team

Developed by a team of five on GitHub, with feature branches and pull requests. See the [contributors](https://github.com/FeeqHai/workshop-2/graphs/contributors).
