<!--- Learning Platform - Full-stack README --->
# Learning Platform

Professional, extensible full-stack Learning Platform for managing courses, sessions, enrollments, payments, resources and analytics.

<img width="1294" height="597" alt="Screenshot 2026-06-06 230227" src="https://github.com/user-attachments/assets/d0d504ab-caec-4a31-93a1-937604d074ed" />

## Overview

This project is a full-stack Learning Platform implemented as a monorepo with a Node/Express backend and a Vite + React frontend. It provides role-based user management, course and session management, enrollments, payments, file uploads and basic analytics.

Audience: developers and maintainers who will run, extend, or deploy the application.

## Key Features

- Role-based users: `admin`, `instructor`, `student`
- Course and session CRUD with scheduling
- Enrollment workflow and status tracking
- Payment integration (Chapa helper present)
- Resource uploads (multer)
- Attendance & session management
- Analytics caching and reporting utilities
- JWT + Passport authentication and role middleware

## Tech Stack

- Backend: Node.js, Express, Mongoose (MongoDB)
- Frontend: React, Vite, Axios
- Dev / Utilities: ESLint (frontend), nodemon (recommended), multer for uploads

## Architecture

- Monorepo layout with two main folders: `backend/` and `frontend/`.
- REST API implemented under `backend/src/routes/` with business logic in `backend/src/services/` and data models in `backend/src/models/`.
- Frontend React app lives in `frontend/src/` and consumes the backend REST API via `frontend/src/api/`.

Refer to the backend entry point at [backend/server.js](backend/server.js#L1) and the frontend entry at [frontend/src/main.jsx](frontend/src/main.jsx#L1).

## Quickstart (Development)

Prerequisites
- Node.js (v16+ recommended)
- npm or yarn
- MongoDB instance (local or remote)

Start locally

Backend

```bash
cd backend
npm install
# copy or create .env from the template below
npm run dev
```

Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the frontend dev server URL printed by Vite (commonly `http://localhost:5173`) and ensure the backend is reachable at the API base URL you configured.

## Backend Setup

- Entry: [backend/server.js](backend/server.js#L1)
- App: [backend/src/app.js](backend/src/app.js#L1)
- DB config: [backend/src/config/db.js](backend/src/config/db.js#L1)
- Passport config: [backend/src/config/passport.js](backend/src/config/passport.js#L1)

Common commands

```bash
cd backend
npm install
npm run dev    # start with nodemon (if configured)
npm start      # production start
```

## Frontend Setup

- Entry: [frontend/src/main.jsx](frontend/src/main.jsx#L1)
- API helpers: [frontend/src/api/axios.js](frontend/src/api/axios.js#L1)

Common commands

```bash
cd frontend
npm install
npm run dev
npm run build
npm run preview
```

## Environment Variables

Create a `.env` file in `backend/` and `frontend/` (frontend uses `VITE_` prefix for public variables). Below are typical variables used by the codebase — verify actual names in `backend/src/config/` and `frontend/src/api/`.

Backend `.env` (example)

```env
PORT=4000
MONGO_URI=mongodb://localhost:27017/learning-platform
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
CHAPA_PUBLIC_KEY=
CHAPA_SECRET_KEY=
UPLOAD_DIR=./upload
```

Frontend `.env` (example)

```env
VITE_API_BASE_URL=http://localhost:4000/api
VITE_SOME_PUBLIC_KEY=
```

Do not commit `.env` files to version control. Add `.env.example` to communicate required variables.

## Database & File Storage

- Database: MongoDB. Connection is configured in [backend/src/config/db.js](backend/src/config/db.js#L1).
- File uploads handled via `multer` and placed under `backend/upload/` / served from `backend/uploads/`.

Ensure `UPLOAD_DIR` exists and is writable by the server process.

## Testing

If test scripts exist, run them from each package:

```bash
cd backend && npm test
cd frontend && npm test
```

If no tests are present, consider adding unit and integration tests with Jest / Supertest (backend) and Vitest / React Testing Library (frontend).

## Deployment

Backend

- Use a process manager (PM2, systemd) or containerization (Docker) to run the Node server.
- Example production command: `NODE_ENV=production PORT=4000 node server.js` or `pm2 start server.js --name learning-backend`.

Frontend

- Build static assets with `npm run build` and serve via CDN, Nginx, or a static host. Configure the frontend to use the production API base URL.

Docker

- Recommended: add `Dockerfile`s for backend and frontend and a `docker-compose.yml` that includes MongoDB for local orchestration.

## CI / Badges

- Add GitHub Actions (or your CI system) to run linting, tests and frontend build as part of PR checks.
- Recommended pipeline steps: `install`, `lint`, `test`, `build`.

## Contributing

- Fork the repository and create a branch `feature/<name>` or `fix/<issue>`.
- Run linters and tests locally and keep commits small and focused.
- Open a pull request with a clear description and testing steps.

Code style: follow present ESLint and Prettier rules in the project. Run configured `npm run lint` and `npm run format` commands where available.

## Project Structure

- `backend/`
  - `server.js` — server bootstrap
  - `src/app.js` — express app and middleware
  - `src/routes/` — route definitions (`user.route.js`, `auth.route.js`, etc.)
  - `src/controllers/` — request handlers
  - `src/services/` — business logic
  - `src/models/` — Mongoose models
  - `src/middlewares/` — auth, validation, error handling
  - `src/utils/` — helpers (`jwt.js`, `chapa.js`, `email.js`)
  - `upload/`, `uploads/` — file storage

- `frontend/`
  - `src/main.jsx` — frontend bootstrap
  - `src/api/` — API clients
  - `src/components/` — reusable components
  - `src/Pages/` — page-level components

## Troubleshooting

- MongoDB connection errors: confirm `MONGO_URI` and ensure the DB service is running.
- Upload failures: check `UPLOAD_DIR` path and permissions; verify multer config in `backend/src/middlewares/multer.js`.
- CORS issues: ensure backend CORS allows your frontend origin or use a dev proxy.
- Environment mismatch: ensure frontend `VITE_` vars are present during build.

## Security Notes

- Never commit `.env` or secrets into source control.
- Use HTTPS and secure cookies in production.
- Validate and sanitize file uploads and user input.

## Next Steps & Recommendations

- Add `README` badges for build, test and coverage.
- Add `.env.example` files in `backend/` and `frontend/` with placeholders.
- Add `Dockerfile` and `docker-compose.yml` for local stacks including MongoDB.
- Add CI (GitHub Actions) to run tests, lint and build on PRs.

## Acknowledgements

- Built with Express, React, Vite and MongoDB.
- Payment helper references Chapa in `backend/src/utils/chapa.js`.

## License

Add a `LICENSE` file (MIT recommended) at the repository root.

---

If you want, I can now:
- create this `README.md` in the repo root (done),
- add `.env.example` templates for backend and frontend,
- scaffold `Dockerfile` + `docker-compose.yml`, or
- add a GitHub Actions CI workflow template.
