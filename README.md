# Taskflow — full-stack task management

A complete, runnable task manager with a responsive frontend and a Node.js backend. Create an account, sign in, and manage your own tasks. No packages, database service, or API keys are required.

## Requirements

- Node.js 18 or later: https://nodejs.org/
- A modern browser (Chrome, Firefox, Edge, Safari)

## Run locally

1. Extract the ZIP and open a terminal in the `taskflow` folder (the folder containing `package.json`).
2. Run:

   ```bash
   npm start
   ```

3. Visit **http://localhost:3000** in your browser.
4. Select **Create an account**. Use any valid email format and a password of at least 8 characters. No email is sent. Then add your first task.

No `npm install` is required. The first server start creates `data/db.json`; accounts and tasks are stored there between restarts. Sessions are kept in memory, so you must sign in again after restarting the server. Press `Ctrl+C` to stop it.

## Features

- Register, sign in, and sign out. Passwords are salted and hashed with Node's scrypt, never stored in plain text.
- Private per-user tasks, with server-side ownership checks.
- Create, view, edit, complete/reopen, and delete tasks; add descriptions, status, priority, and due dates.
- Search and filter by status; responsive layout for desktop and mobile.
- Task counts and form validation on the client and server.
- Cookie-based sessions, SameSite and HttpOnly cookies, origin checks for browser writes, and a basic in-memory authentication rate limit.

Updates appear immediately in the active browser after an action. WebSockets and cross-device live updates are not implemented; reload to see changes made in another browser.

## Project layout

```
taskflow/
├── backend/
│   ├── server.js        # HTTP server, API, authentication, persistence
│   └── server.test.js   # Automated API tests
├── frontend/
│   ├── index.html       # Application markup
│   ├── styles.css       # Responsive styling
│   └── app.js           # UI interactions and API integration
├── data/                # db.json is created automatically at runtime
├── package.json
└── README.md
```

## API

All request and response bodies use JSON. Authenticated routes use the session cookie returned by registration/login. `PUT /api/tasks/:id` replaces the editable task fields.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | `{name, email, password}`; creates an account and signs in |
| POST | `/api/auth/login` | `{email, password}`; signs in |
| POST | `/api/auth/logout` | Signs out |
| GET | `/api/auth/me` | Current user |
| GET, POST | `/api/tasks` | List or create your tasks |
| GET, PUT, DELETE | `/api/tasks/:id` | Read, replace or delete your task |

A task uses `title` (required, up to 120 characters), `description` (up to 2000 characters), `status` (`todo`, `in-progress`, `done`), `priority` (`low`, `medium`, `high`), and `dueDate` (empty string or `YYYY-MM-DD`). The API returns `id`, `userId`, `createdAt`, and `updatedAt` as well.

## Test

```bash
npm test
```

The tests use a temporary data file and cover registration, login, validation, CRUD, and ownership isolation. They do not modify your local data.

## Configuration and deployment notes

- `PORT` changes the server port (default `3000`). `HOST` changes the bind address (default `127.0.0.1`). For example: `PORT=4000 npm start` on macOS/Linux.
- `DATA_FILE` optionally sets the path to the JSON database. Back up this file to preserve accounts and tasks. Do not commit it to version control.
- This is an educational single-process local application. The JSON store and in-memory sessions/rate limiter are not suitable for multiple server processes or high traffic. A server restart invalidates sessions.
- To expose it beyond your computer, use HTTPS with `COOKIE_SECURE=true`, a persistent database/session store, robust rate limiting, production monitoring, and a deployment/security review. Never expose the JSON data file publicly.
