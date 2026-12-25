# TaskFlow — Smart Task Management System

TaskFlow is a personal productivity workspace for organizing daily tasks, monitoring deadlines, and tracking progress. It includes a responsive React dashboard, a Node.js and Express REST API, MongoDB persistence, and JWT authentication.

## Run locally

### Prerequisites

- Node.js 22.12 or newer and npm.
- A running MongoDB instance. A local MongoDB Community installation or a MongoDB Atlas connection both work.

From the project directory:

```sh
npm ci
cp .env.example .env
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copy the generated value into `JWT_SECRET` in `.env`, then update `MONGODB_URI` if your database is hosted elsewhere.

```sh
npm run dev
```

Visit [localhost:5173](http://localhost:5173). The Vite server proxies API requests to Express on port 3000. Register to create an empty workspace.

For a single-server build:

```sh
npm run build
npm start
```

Visit [localhost:3000](http://localhost:3000). Express serves both the built client and the API.

## Demo data

Set `DEMO_MODE=true` in `.env` and restart the API. A fresh visit to `/` opens an isolated demo workspace populated with 12 sample tasks stored in MongoDB. An unauthenticated visit to `/login` offers a **Try a demo** button. Each demo creates a separate account and task set.

For a repeatable sign-in account, set `DEMO_EMAIL` and `DEMO_PASSWORD` in `.env`, then run:

```sh
npm run seed
```

Sign in using those values. Running the seed again keeps existing tasks for that account. Seed due dates are relative to the time the sample account is created.

## Configuration

| Variable | Default in the example | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Express HTTP port |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017/taskflow` | MongoDB connection string and database |
| `JWT_SECRET` | Replace before starting | Random signing secret of at least 32 characters |
| `SESSION_COOKIE_SECURE` | `false` | Set to `true` when serving over HTTPS |
| `DEMO_MODE` | `false` | Enables isolated browser demo workspaces |
| `TRUST_PROXY_HOPS` | Unset | Set only to the known proxy hop count when behind a trusted reverse proxy |
| `DEMO_EMAIL`, `DEMO_PASSWORD` | Unset | Optional seed account credentials |

For a public deployment, use HTTPS, set `NODE_ENV=production`, enable secure cookies, and keep `DEMO_MODE=false` unless you intend to offer public demos. Keep `.env` private.

## Architecture

```text
client/
  src/                    React pages, task controls, API client, and Tailwind styles
  test/                   Chromium smoke check
  vite.config.js          Vite and the local API proxy
server/
  src/
    config/               Environment and database connection
    controllers/          Authentication and task request handlers
    middleware/           Session, validation, and error handling
    models/               Mongoose User and Task collections
    routes/               Express routing
    services/             Isolated demo data
  test/                   HTTP integration tests against MongoDB
docs/api.md               REST API reference
```

A Task belongs to one User through its indexed `user` reference. Every task query uses the authenticated user ID. Due dates are stored in UTC and shown in the browser’s local time zone. The dashboard flags unfinished tasks overdue once their deadline passes, and shows a due-soon reminder during the preceding 48 hours.

## Testing

Run `npm test` with MongoDB available. The integration suite uses a unique temporary database and removes it on completion. It covers validation, authentication, cross-user isolation, task CRUD, and persistence.

For browser tests, enable demo mode and start the app. Install Chromium for Playwright once with `npx playwright install chromium`, then run `npm run test:browser`. Set `CHROMIUM_PATH` to use an existing Chromium executable or `APP_URL` to check a different origin.

[REST API reference](docs/api.md)
