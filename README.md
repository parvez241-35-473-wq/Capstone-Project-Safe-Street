# SafeStreet

SafeStreet is a community-powered civic-tech web application that lets citizens report road and public safety hazards — potholes, broken streetlights, waterlogging, open manholes, damaged roads, and traffic signal failures — and track their status until they're resolved.

## Features

**Public**
- Landing page with clear calls to action
- Interactive live map (Leaflet + OpenStreetMap) with color-coded status markers, search, and category/status filters
- Hazard detail pages with photo, location, description, and upvoting

**Citizens (authenticated)**
- Dashboard with report counts and recent activity
- Report a hazard: title, description, category, address, map-based location picker, "detect my location," photo upload
- My Reports: search, view, delete your own reports
- Notifications for status changes on your reports
- Profile management

**Admins**
- Dashboard with totals, category/status breakdown charts (bar + pie), and recent reports
- Manage all reports: search, filter, change status, delete
- Manage users: search, view report counts, delete (self-deletion blocked)

## Tech Stack

**Frontend:** React, Vite, JavaScript (JSX, no TypeScript), Tailwind CSS, React Router, TanStack React Query, React Leaflet + OpenStreetMap, Recharts, lucide-react

**Backend:** Node.js, Express.js, PostgreSQL (`pg`), bcryptjs, jsonwebtoken, multer, cors, dotenv, Zod

**Package manager:** npm only (no pnpm)

## Project Structure

```
safestreet/
├── package.json                # root scripts
├── .env.example
├── artifacts/
│   ├── api-server/              # Express backend
│   │   ├── package.json
│   │   ├── uploads/              # uploaded hazard images
│   │   └── src/
│   │       ├── index.js          # server entry point
│   │       ├── app.js            # express app + middleware
│   │       ├── db/                # connection, schema.sql, setup.js, seed.js
│   │       ├── lib/               # jwt.js, logger.js
│   │       ├── middlewares/       # auth.js, adminOnly.js
│   │       └── routes/            # auth, hazards, users, notifications, admin
│   └── safestreet/               # React frontend
│       ├── package.json
│       ├── vite.config.js
│       └── src/
│           ├── main.jsx, App.jsx, index.css
│           ├── contexts/AuthContext.jsx
│           ├── components/layout, components/ui
│           ├── pages/             # all route pages
│           └── lib/               # api.js, utils.js
```

## Prerequisites

- Node.js 18+
- npm 9+
- PostgreSQL 13+ running locally (or accessible via connection string)

## Installation

From the project root:

```bash
npm install
```

This installs root dependencies and, via the `postinstall` script, installs dependencies in both `artifacts/api-server` and `artifacts/safestreet`.

If you prefer to do it manually:

```bash
npm install --prefix artifacts/api-server
npm install --prefix artifacts/safestreet
```

## PostgreSQL Setup

1. Create a database:

```bash
createdb safestreet
```

Or from `psql`:

```sql
CREATE DATABASE safestreet;
```

2. Copy the environment file and edit it with your credentials:

```bash
cp .env.example .env
```

```
DATABASE_URL=postgresql://postgres:password@localhost:5432/safestreet
SESSION_SECRET=replace-with-a-long-random-secret
PORT=8080
```

`SESSION_SECRET` is used to sign JWTs — use a long, random string in any real deployment.

3. Create the schema:

```bash
npm run db:setup
```

4. Seed demo data:

```bash
npm run db:seed
```

## Running Locally

Open two terminals from the project root.

**Terminal 1 — backend:**
```bash
npm run server
```
Runs on `http://localhost:8080`.

**Terminal 2 — frontend:**
```bash
npm run client
```
Runs on `http://localhost:5173`. Vite proxies all `/api` requests to the backend, so the frontend never needs to know the backend's port directly.

Open `http://localhost:5173` in your browser.

## Demo Accounts

| Role    | Email                  | Password    |
|---------|-------------------------|-------------|
| Citizen | alice@example.com       | password123 |
| Citizen | bob@example.com         | password123 |
| Admin   | admin@safestreet.gov    | admin123    |

## npm Commands

| Command             | Description                                      |
|----------------------|---------------------------------------------------|
| `npm install`        | Install all dependencies (root + both workspaces) |
| `npm run server`     | Start the Express API (with auto-restart)          |
| `npm run client`     | Start the Vite dev server                          |
| `npm run db:setup`   | Create database tables from schema.sql             |
| `npm run db:seed`    | Populate the database with demo data               |
| `npm run build`      | Build the production frontend bundle               |

## API Endpoints

All routes are prefixed with `/api`.

**Auth**
- `POST /api/auth/register` — `{ fullName, email, password }`
- `POST /api/auth/login` — `{ email, password }`

**Hazards**
- `GET /api/hazards` — list, supports `?search=&category=&status=`
- `GET /api/hazards/:id` — single hazard detail
- `GET /api/hazards/my` — current user's reports (auth required)
- `GET /api/hazards/stats` — public aggregate stats
- `POST /api/hazards` — create a report (auth required)
- `PUT /api/hazards/:id` — edit (owner or admin; only admin can change `status`)
- `DELETE /api/hazards/:id` — delete (owner or admin)
- `POST /api/hazards/:id/upvote` — toggle upvote (auth required)
- `POST /api/hazards/:id/image` — upload/replace hazard photo, multipart form field `image` (owner or admin)

**Users**
- `GET /api/users/me` — current user profile
- `PUT /api/users/me` — update full name

**Notifications**
- `GET /api/notifications` — current user's notifications
- `PUT /api/notifications/:id/read` — mark one as read

**Admin** (admin role required)
- `GET /api/admin/stats` — dashboard totals + breakdowns
- `GET /api/admin/users` — all users with report counts
- `DELETE /api/admin/users/:id` — delete a user (self-deletion blocked)

## Authentication Details

- Passwords are hashed with bcryptjs before storage; hashes are never returned in API responses.
- Login issues a JWT signed with `SESSION_SECRET`, valid for 7 days.
- The frontend stores the token under `localStorage["safestreet_token"]` and the user under `localStorage["safestreet_user"]`, and sends `Authorization: Bearer <token>` on authenticated requests.
- Invalid or expired tokens are detected on app load (a profile fetch fails) and the stored session is cleared automatically.
- Admins are redirected to `/admin` after login; citizens to `/dashboard`. Route guards prevent citizens from reaching `/admin/*` and prevent admins from reaching citizen-only pages.

## Business Rules Enforced by the API

- Anyone can view public hazards and the live map.
- Only authenticated users can create reports.
- Citizens can edit/delete only their own reports; admins can edit/delete any report.
- Only admins can change a report's `status`; doing so creates a notification for the report's owner.
- Each user can upvote a hazard once; upvoting again removes the vote (toggle).
- Uploaded files must be images and are capped at 5MB.
- Admins cannot delete their own account; no one can delete another user's account except an admin.

## Troubleshooting

**"password authentication failed" / can't connect to Postgres**
Double-check `DATABASE_URL` in `.env` matches your local Postgres user, password, host, and port.

**`npm run db:setup` fails with "database does not exist"**
Create the database first: `createdb safestreet` (or via `psql`).

**Frontend loads but API calls fail with 404/network errors**
Make sure the backend (`npm run server`) is running on port 8080 — the Vite dev server proxies `/api` to `http://localhost:8080`.

**Image upload fails**
Confirm the file is an image and under 5MB. Uploaded files are stored in `artifacts/api-server/uploads/` and served from `/api/uploads/<filename>`.

**Port already in use**
Change `PORT` in `.env` for the backend, or stop the process using port 5173/8080.

**JWT errors after changing `SESSION_SECRET`**
Any tokens issued before the change become invalid. Log out and log back in.

## License

MIT
