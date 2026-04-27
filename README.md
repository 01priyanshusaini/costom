# PathLab Pro — Pathology Lab Management System

A premium, offline-first desktop-feel web app for running a pathology lab end-to-end:

- Patients, test catalog, visits, billing, lab reports (printable PDF via the browser)
- Dashboard with revenue chart and live stats
- Settings (lab info, doctor info & signature, currency)
- Backup / restore via JSON, plus a destructive reset

Runs **completely offline** on your computer. Stores all data in a single SQLite file under `data/pathlab.db`.

---

## Requirements

- **Node.js 18 or newer** ([download](https://nodejs.org/))
  - Verify with `node -v`
- That's it. No database server. No internet. No cloud.

> Windows users: Node's official installer is all you need. The first install will compile a tiny native module (`better-sqlite3`); make sure you allow Node to run during the install.

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. (Optional) Seed sample data — patients, tests, visits, bills, reports
npm run seed

# 3. Start the app
npm run dev
```

Then open **http://localhost:5173** in your browser.

**Default login:** `admin` / `admin123`

---

## What the commands do

| Command         | What it does                                                                                         |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| `npm install`   | Installs all dependencies (frontend + backend in one go).                                            |
| `npm run dev`   | Starts the API server (port `5000`) and the Vite frontend (port `5173`) together. Opens at `5173`.   |
| `npm run seed`  | Populates the database with 8 lab tests, 6 patients, and 6 sample visits/bills/reports.              |
| `npm run build` | Builds the frontend and compiles the server into `dist/`.                                            |
| `npm start`     | Runs the production build. Serves the API + the built frontend on the same port (default `5000`).    |

> The database (`data/pathlab.db`) is created automatically on first run. You don't have to run any migrations manually.

---

## Configuration (optional)

Copy `.env.example` to `.env` to override defaults:

```bash
cp .env.example .env       # macOS / Linux
copy .env.example .env     # Windows
```

| Variable          | Default                | Purpose                                                       |
| ----------------- | ---------------------- | ------------------------------------------------------------- |
| `PORT`            | `5000`                 | Port the API/server runs on.                                  |
| `CLIENT_PORT`     | `5173`                 | Port the dev frontend runs on (dev mode only).                |
| `DATABASE_FILE`   | `./data/pathlab.db`    | Path to the SQLite database file.                             |
| `ADMIN_USERNAME`  | `admin`                | Username for the bootstrap admin account.                     |
| `ADMIN_PASSWORD`  | `admin123`             | Password for the bootstrap admin account.                     |

The app will run fine **without any `.env` file** — every variable has a safe default.

---

## Folder structure

```
pathlab-pro/
├── data/                     # SQLite database lives here (auto-created)
├── public/                   # Static assets served by the dev server
├── server/                   # Express + Drizzle backend (TypeScript)
│   ├── index.ts              # entrypoint — boots HTTP server
│   ├── app.ts                # Express app
│   ├── db/                   # SQLite connection, schema, migrations, seed
│   ├── lib/                  # auth, id/code helpers, logger
│   └── routes/               # HTTP routes for every feature
├── src/                      # React + Vite frontend
│   ├── api/                  # Generated API client (React Query hooks)
│   ├── components/           # UI + layout components
│   ├── hooks/                # use-toast, use-currency, etc.
│   ├── lib/                  # shared frontend utils
│   └── pages/                # one file per page (login, dashboard, etc.)
├── index.html
├── package.json              # single source of truth — deps + scripts
├── vite.config.ts
├── tailwind.config.ts
└── README.md
```

---

## Production build

```bash
npm run build
npm start
```

This produces a self-contained `dist/` plus a `dist/public` folder of static frontend assets. The Node server (`dist/server/index.js`) serves both the API and the UI on a single port.

---

## Backup, restore, reset

Inside the app, the **Backup** page lets you:

- **Download** a full JSON snapshot of every record (patients, tests, visits, bills, reports, settings).
- **Restore** by uploading a previously downloaded snapshot — this **replaces** all data.
- **Reset** the database — deletes everything except the admin user and reinitializes settings.

Or just copy `data/pathlab.db` to back it up — it's a single file.

---

## Troubleshooting

- **"Cannot find module 'better-sqlite3'" or build error during install** — make sure Node 18+ is installed. On Windows, run `npm install` again from a fresh terminal. On Linux you may need `sudo apt install build-essential python3` once.
- **Port already in use** — set `PORT=5050` (or any free port) in `.env`.
- **Forgot the password / admin locked out** — stop the app, delete `data/pathlab.db`, restart. The admin account will be recreated. (You'll lose all data.)

---

## Tech under the hood

- **Frontend**: React 18, Vite, Wouter (routing), TanStack Query, Tailwind CSS, shadcn/ui, Recharts, Framer Motion
- **Backend**: Express, Drizzle ORM
- **Database**: SQLite (via `better-sqlite3`) — single file, zero install
- **Auth**: simple bearer-token sessions stored in DB; passwords hashed with SHA-256 + per-user salt
