# DevsBucket

A file drive built for developers. Upload, organise and share files like you would in Google Drive, then open any code or config file and edit it right in the browser, live with other people, with full version history.

https://github.com/user-attachments/assets/ab6252eb-a540-46d4-8b49-32fc37f57936

## Why

Google Drive works well for documents, but for code it gets in the way: to change one line in a `.env` or a config file you download it, edit it, upload it again and hope nobody changed it in the meantime. DevsBucket keeps the familiar drive (folders, sharing, trash) and adds what developers need: a real code editor, live collaboration, versions and diffs.

## Features

### Files and folders

- Drag-and-drop uploads, straight from the browser to object storage. Files over 50 MB upload in parts.
- Folders, rename, move and make a copy.
- Multi-select like Google Drive (click, Shift/Cmd-click, or drag a box) to move, share, download or trash many items at once.
- Download a folder or a selection as a ZIP, streamed from storage.
- Trash with restore, emptied automatically after 30 days.
- Instant previews for images, video, audio, PDFs and code.
- Recent files and a storage meter.

### Live editing

- Every text file opens in the Monaco editor (the editor behind VS Code), with syntax highlighting for common languages and config files.
- Several people can edit the same file at once and see each other's cursors with their names.
- Viewers watch changes live, read-only.
- Create new text files in any folder.
- Markdown files get a live preview: editor, split or preview.

### Version history

- A version is saved when the last person leaves a file (if the text changed), and you can save named versions with a message.
- Compare any two versions side by side in a diff view.
- Restore an old version in one click; the restore becomes a new version.

### Sharing

- Owner, Editor and Viewer roles. A role on a folder covers everything inside it, and the highest role wins.
- Share by email or `@username`, or with a link (for signed-in users, with an optional expiry).
- People without access can request it; owners approve or deny from the share dialog.
- Transfer ownership of a folder tree to someone else.
- A Shared with me page for everything others have shared with you.
- Owners can stop Editors from sharing.

### Real-time and notifications

- Folders update live when anyone adds, moves, renames or deletes something.
- In-app notifications arrive instantly: shares, access requests, ownership transfers, files added to your folders, storage warnings and more.
- Turn each kind of notification on or off, and mute any folder.
- Every file and folder keeps its own activity log.

### Search

- Cmd+K (Ctrl+K) searches the names of everything you can open, and tolerates typos.

### Accounts and admin

- Invite-only sign-up, with email and password or GitHub.
- Storage quota per user (1 GB by default), with warnings at 80% and 95% and a hard stop when full.
- Admin dashboard: create and revoke invites, manage users and quotas, reset passwords, sign users out everywhere, and see app-wide usage.
- An admin command line for the same tasks.

### Look and feel

- 14 themes, each adjustable: accent colour, greys, fonts, text size, corners, density and more.
- Light and dark mode.
- Responsive, with touch support (tap to open, long press to select).

## How it works

DevsBucket is a TypeScript monorepo with three apps that share one PostgreSQL database:

- **Web** (Next.js): the pages and server actions. Every action checks the user's role before doing anything.
- **Realtime** (Node.js, WebSockets): tells open pages when something changed, and runs live editing with Yjs and Hocuspocus.
- **Worker** (pg-boss): background jobs such as turning activity into notifications, emptying old trash, cleaning up unfinished uploads and storage alerts.

Files live in S3-compatible object storage (Garage locally). The browser uploads and downloads them directly with presigned URLs, so file data never passes through the app servers. Each change writes an activity row and a Postgres `NOTIFY` in the same transaction; the realtime server listens and tells the right browsers to refresh.

## Diagrams

### Tech stack

<img alt="Tech stack" src="https://github.com/user-attachments/assets/5b65273b-77ce-4996-93e1-c2398f78ca7c" />

### Roles

<img alt="Roles: Owner, Editor and Viewer" src="https://github.com/user-attachments/assets/0e43c35f-4292-4e09-9a08-625345805ca9" />

### Repository structure

<img alt="Repository structure" src="https://github.com/user-attachments/assets/3f038e91-970c-4e43-8814-5ac14f52cc11" />

### Local development environment

<img alt="Local development environment" src="https://github.com/user-attachments/assets/f63bab54-18e8-4f84-b690-1c8931a448a2" />

### Production system (planned)

<img alt="Production system" src="https://github.com/user-attachments/assets/7f8fd9a7-2bb2-4fc6-9b15-db23d2c924ba" />

### Data model

<img alt="Data model" src="https://github.com/user-attachments/assets/221b4811-a241-48db-8018-3ddd00f6601c" />

### Upload flow

<img alt="Upload flow" src="https://github.com/user-attachments/assets/34f36554-ec78-48b2-acce-2364ce4a454a" />

### Sharing and notifications

<img alt="Sharing and notifications" src="https://github.com/user-attachments/assets/c5d77bf3-321b-40c6-92ce-02f17e3e4503" />

### Live editing

<img alt="Live editing" src="https://github.com/user-attachments/assets/51eee056-a6f3-4148-a813-b77122283c07" />

### Permission check

<img alt="Permission check" src="https://github.com/user-attachments/assets/e17efc3c-7cd3-44ff-ab46-ed1965c53036" />

### Deploy pipeline (planned)

<img alt="Deploy pipeline" src="https://github.com/user-attachments/assets/293fd25c-097d-4fe4-982a-e7945f9e8858" />

More detail, as Mermaid diagrams GitHub renders: [docs/diagrams.md](docs/diagrams.md).

## Tech stack

| Area           | Tools                                                                             |
| -------------- | --------------------------------------------------------------------------------- |
| Web            | Next.js 16, React 19, TypeScript, Tailwind CSS v4, shadcn/ui, TanStack Query, Zod |
| Auth           | Better Auth (email and password, GitHub)                                          |
| Database       | PostgreSQL 18, Drizzle ORM                                                        |
| Live editing   | Monaco, Yjs, Hocuspocus                                                           |
| Real-time      | WebSockets, Postgres `LISTEN/NOTIFY`                                              |
| Jobs           | pg-boss                                                                           |
| Storage        | S3-compatible (Garage locally), presigned URLs                                    |
| Tooling        | pnpm workspaces, Turborepo, Biome                                                 |
| Tests          | Vitest, Playwright                                                                |
| Infrastructure | Docker Compose, Caddy, GitHub Actions                                             |

## Project structure

```
apps/
  web/        Next.js app
  realtime/   WebSocket server: live events and live editing
  worker/     Background jobs and the admin command line
packages/
  db/         Drizzle schema, migrations and queries
  authz/      Permission checks
  shared/     Zod schemas, types and shared logic
  storage/    S3 client, presigned URLs, usage counters
docker/       Compose files, Dockerfiles, Caddyfile
docs/         Design decisions, plans and diagrams
```

## Getting started

### Prerequisites

- Node.js 24 or newer
- pnpm (through Corepack, which ships with Node)
- Docker Desktop, running
- `openssl`, to generate secrets

### 1. Install

```bash
git clone <your-fork-or-this-repo-url> devsbucket
cd devsbucket
corepack enable
pnpm install
```

### 2. Start Postgres and storage

Create `docker/.env` from the example:

```bash
cp docker/.env.example docker/.env
```

Fill in its values. Choose a database password, and generate the storage secrets:

```bash
openssl rand -hex 32                  # GARAGE_RPC_SECRET
echo "GK$(openssl rand -hex 12)"      # S3_ACCESS_KEY_ID
openssl rand -hex 32                  # S3_SECRET_ACCESS_KEY
```

Then start both services and wait until they're healthy:

```bash
pnpm docker:up
```

Postgres listens on `127.0.0.1:5432` and the storage (Garage) on `127.0.0.1:3900`. Garage creates the bucket and access key from `docker/.env` on its own.

### 3. Configure the apps

Each part has its own example file. Copy them:

```bash
cp packages/db/.env.example packages/db/.env
cp packages/storage/.env.example packages/storage/.env
cp apps/web/.env.example apps/web/.env.local
cp apps/realtime/.env.example apps/realtime/.env
cp apps/worker/.env.example apps/worker/.env
```

In each one, replace the placeholders with your values from `docker/.env`:

- `DATABASE_URL`: use your `POSTGRES_PASSWORD` in `postgres://devsbucket:<password>@localhost:5432/devsbucket`.
- `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET`: the same values as in `docker/.env`.

In `apps/web/.env.local`, also set:

- `BETTER_AUTH_SECRET`: generate one with `openssl rand -base64 32`.
- `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` (optional): create an OAuth app on GitHub (Settings → Developer settings → OAuth Apps) with the callback URL `http://localhost:3000/api/auth/callback/github`. Without it, email and password sign-in still works.

### 4. Set up the database and storage

```bash
pnpm db:migrate
pnpm storage:setup
```

`db:migrate` creates the tables. `storage:setup` lets the browser upload straight to the bucket.

### 5. Run it

```bash
pnpm dev
```

This starts the web app on http://localhost:3000, the realtime server on `ws://localhost:3001` and the worker.

### 6. Create your account

Sign-up needs an invite. Print one with:

```bash
pnpm db:seed
```

Open http://localhost:3000/sign-up and use the code. To make yourself an admin, which unlocks the Admin page in the account menu:

```bash
pnpm admin set-admin you@example.com
```

## Commands

Run from the repository root.

| Command                          | What it does                                      |
| -------------------------------- | ------------------------------------------------- |
| `pnpm dev`                       | Web, realtime and worker in development mode      |
| `pnpm build`                     | Production build of every package                 |
| `pnpm lint`                      | Lint, formatting and import order (Biome)         |
| `pnpm lint:fix`                  | The same, applying safe fixes                     |
| `pnpm typecheck`                 | TypeScript checks in every package                |
| `pnpm test`                      | Unit tests                                        |
| `pnpm test:db`                   | Database tests (needs Docker running)             |
| `pnpm test:e2e`                  | End-to-end tests in a browser (see below)         |
| `pnpm docker:up` / `docker:down` | Start or stop Postgres and storage                |
| `pnpm db:migrate`                | Apply database migrations                         |
| `pnpm db:seed`                   | Print an open invite code, creating one if needed |
| `pnpm db:studio`                 | Browse the database in the browser                |
| `pnpm storage:setup`             | Allow browser uploads to the bucket               |
| `pnpm storage:check`             | Upload, check and delete a test object            |

### Admin command line

```bash
pnpm admin create-invite [--email <email>]
pnpm admin set-admin <email> [--off]
pnpm admin set-quota <email> <size>       # for example 5GB or 500MB
pnpm admin reset-password <email>
pnpm admin remove-user <email>
```

## Tests

- **Unit tests** (Vitest) sit next to the code and need nothing running: `pnpm test`.
- **Database tests** run against a separate `devsbucket_test` database: `pnpm test:db`.
- **End-to-end tests** (Playwright) start their own web, realtime and worker servers on a separate test database and bucket, so they never touch your data. Before the first run:

  ```bash
  pnpm --filter web exec playwright install chromium
  pnpm storage:setup-test
  ```

  Then run `pnpm test:e2e`.

GitHub Actions runs lint, typecheck, unit, database and end-to-end tests on every pull request, then builds Docker images for all three apps.

## Production-style stack

The repository includes production Dockerfiles for each app and a Compose setup with Caddy in front (HTTPS, with `/realtime` routed to the realtime server). You can run the whole stack locally, on `https://localhost`, with `pnpm prodlike`. See `docker/compose.prod.yml`, `docker/.env.prodlike.example` and `docs/plans/phase-6.md` for details.
