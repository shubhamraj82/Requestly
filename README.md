# Requestly

Requestly is a collaborative API client for REST and WebSocket endpoints. Save requests and connections in a workspace, run them again after a backend change, and inspect exactly what came back. A teammate can open the same collection and reproduce the request without rebuilding its headers, parameters, and body from scratch.

[![Requestly REST tester showing a successful HTTP response with a changed field type. Select to open the demo video.](docs/demo/response-comparison.gif)](docs/demo/response-comparison.mp4)

**[Watch the 12-second Stageshow demo](docs/demo/response-comparison.mp4)** · A developer pins a known-good response and sends the request again. The sample API still returns `200 OK`, but its `total` field has changed from a number to a string. The animation uses illustrative responses.

[Features](#what-you-can-do) · [Installation](#local-installation) · [First request](#try-it) · [Architecture](#architecture) · [Project layout](#project-layout) · [Tests](#development-checks) · [Deployment](#deployment)

## What you can do

| Workflow | How it helps |
| --- | --- |
| Build and replay REST requests | Work in tabs, set the method and URL, edit parameters, headers, and JSON bodies, then inspect status, timing, size, headers, and raw or formatted output. Saved requests retain their runs. |
| Catch response regressions | Pin a response in **What changed?** to see added, removed, changed, or retyped fields on the next run. WebSocket comparisons also support received messages within a run. |
| Diagnose a WebSocket session | Connect with headers, parameters, and subprotocols. Send text, JSON, or binary payloads, ping the server, and inspect individual events. Session explanations link observations back to the events that support them. |
| Share reproducible setups | Group REST requests and socket definitions in collections. Invite teammates with scoped access and review membership changes and activity. |
| Get optional AI assistance | Generate JSON request bodies, get request-name suggestions, or ask for the potential client impact of a response diff. Basic comparison and event-based session explanations work without a model key. |

## Local installation

Use Node.js 22.13 or newer, npm, Git, and Docker with the Compose plugin. The supplied Compose service runs PostgreSQL on port 5432. Have a GitHub OAuth app available for sign-in.

### 1. Clone and install

```bash
git clone https://github.com/shubhamraj82/Requestly.git
cd Requestly
npm ci
```

### 2. Configure sign-in and the database

In your GitHub OAuth app settings, use `http://localhost:3000` for the homepage and `http://localhost:3000/api/auth/callback/github` for the authorization callback. Create a file named `.env` in the repository root so both Next.js and the Prisma CLI can load it. Replace the three placeholder values below. Generate a signing secret with `openssl rand -base64 32`.

```dotenv
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/postgres"
BETTER_AUTH_URL="http://localhost:3000"
BETTER_AUTH_SECRET="replace-with-generated-secret"
GITHUB_CLIENT_ID="replace-with-github-client-id"
GITHUB_CLIENT_SECRET="replace-with-github-client-secret"
```

| Optional variable | When to set it |
| --- | --- |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Set both to enable Google sign-in. Register `http://localhost:3000/api/auth/callback/google` as an authorized redirect URI. |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Set a Gemini API key to enable the AI features. |

### 3. Start PostgreSQL and the app

```bash
docker compose up -d
docker compose exec db pg_isready -U postgres
npx prisma migrate deploy
npx prisma generate
npm run dev
```

Wait until `pg_isready` reports “accepting connections” before running the migrations. The dev script also starts the Compose service, so subsequent sessions only need `npm run dev`. Open [Requestly on localhost](http://localhost:3000).

## Try it

1. Sign in with GitHub. Select or create a workspace and create a collection for the API you want to test.
2. Enter an endpoint you control in **Request URL** and choose **New request**. Set the method, add any required parameters or headers, then select **Send**.
3. Save the request to the collection and run the saved request. Open **What changed?** in the response and choose **Pin as baseline**. After changing the endpoint’s response, send it again to inspect the field paths and types that changed.
4. To try the realtime workflow, open **WebSocket** and follow the [local echo fixture walkthrough](#test-the-websocket-editor-by-hand). It includes a working endpoint for testing messages, disconnections, and retries.

## Architecture

```mermaid
flowchart LR
    UI["Browser · React workspace"] -->|Server actions| REST["REST requests and collections"]
    UI -->|HTTP commands| RT["Realtime route and socket manager"]
    UI -->|Sign-in and invitations| Access["Auth and workspace access"]
    REST -->|Axios| HTTP["Target HTTP API"]
    RT <-->|WebSocket| WS["Target WebSocket server"]
    RT -->|Server-sent events| UI
    REST --> DB[("PostgreSQL via Prisma")]
    RT --> DB
    Access --> DB
```

**Request execution.** The browser manages tabs and drafts. A Next.js server action checks the user’s workspace permissions and sends the HTTP request using Axios. For a saved request, it records the result as a `RequestRun`. An unsaved request returns its result directly. The response viewer compares the result with the baseline selected for that request.

**Realtime execution.** The browser sends connect, send, and disconnect commands to `/api/realtime`. A long-lived Node.js process owns each upstream socket, writes ordered events to PostgreSQL, and streams committed events to the browser. Reopening a run reads its stored history. This design determines the [deployment requirements](#runtime).

**Access and data ownership.** Better Auth establishes the session. Server-side permission checks govern operations on the selected workspace. A workspace owns collections, a collection groups REST requests and socket definitions, and socket runs have ordered events. Workspace memberships, invitations, and activity are separate records. See the [Prisma schema](prisma/schema.prisma).

## Technology and engineering skills

| Area | Technologies | Where to see the technique |
| --- | --- | --- |
| Application and UI | Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, Lucide | Server-rendered workspace routes with interactive request editors and reusable controls |
| Client state | Zustand, TanStack Query | Request tabs and drafts, server-backed collections, and mutations |
| Networking | Axios, Node.js, `ws`, server-sent events | HTTP execution, socket lifecycle management, reconnects, and incremental timeline delivery |
| Persistence | PostgreSQL, Prisma ORM 6, Docker Compose | Relational modeling, migrations, transactions, and persistent run history |
| Identity and access | Better Auth, GitHub and optional Google OAuth | Session handling, role-based permissions, scoped invitations, and audit records |
| AI and validation | Vercel AI SDK, Google Gemini, Zod | Structured generation for request bodies and explanations of response changes |
| Verification | Node.js test runner, integration scripts, Playwright Core | Event interpretation, workspace isolation, and browser checks for the realtime tester |

## Project layout

```text
src/
├── app/                  Next.js pages, layouts, and route handlers
│   ├── (auth)/           Sign-in flow
│   ├── (workspace)/      REST workspace and realtime tester
│   ├── api/              Auth, AI, invitations, realtime, and access endpoints
│   ├── invite/[token]/   Invitation entry point
│   └── join/             Invitation review and acceptance
├── modules/
│   ├── request/          REST editor, draft store, execution, and response viewer
│   ├── collections/      Collection folders, saved requests, and mutations
│   ├── realtime/         Socket transport, timeline, and session explanations
│   ├── comparison/       Baseline controls and structural response diff
│   ├── workspace/        Membership, permissions, invitations, and activity
│   ├── authentication/   User actions and account controls
│   ├── layout/           Workspace header, picker, and navigation state
│   └── ai/               AI feature hooks and service calls
├── components/           Shared UI and app providers
├── hooks/                Shared React hooks
└── lib/                  Database, auth, environment, and model configuration
prisma/                   Database schema and versioned SQL migrations
tests/                    Unit, integration, browser, and fixture scripts
docs/demo/                Walkthrough video and preview
docker-compose.yml        Local PostgreSQL service
```

## Development checks

| Command | What it exercises |
| --- | --- |
| `npm run lint` | ESLint checks |
| `npm run test:session` | Session explanation logic against recorded event shapes |
| `node tests/workspace-access.mjs` | Workspace access and invitation integration tests against the local app and database |
| `node tests/realtime.mjs` | Socket lifecycle, history, and access checks against the fixture-enabled app |
| `npm run test:realtime:browser` | Realtime integration suite with Chrome checks for the session explanation UI |
| `npm run build` | Prisma Client generation and production Next.js build |
| `npm start` | Serve the production build |

For integration checks, use a local development database with migrations applied. The app and test processes need the same database URL and signing secret. The browser suite uses Chrome and accepts `CHROME_PATH` for a custom executable. See the fixture and access instructions below for server flags and ports.

## WebSocket testing

Run `docker compose up -d`, `npx prisma migrate deploy`, `npx prisma generate`, then `npm run dev`. Sign in, select a workspace and open **WebSocket** at `/realtime`. Enter a WebSocket URL and connect. Send text, JSON or a base64-encoded binary message. Expand timeline entries to inspect their original payloads. Use **Run history** to reopen previous attempts and **Older events** to read beyond the live window.

Choose a collection, enter a connection name and select **Save to collection** to reuse the settings. Use `{{secret}}` in a header or parameter value to supply a credential for that connection. Runtime credentials stay in memory. Message payloads are stored as entered.

### Runtime

Deploy a single long-lived Node.js instance with PostgreSQL. The Node process owns upstream WebSocket connections and pushes committed events to the browser using server-sent events. Configure any reverse proxy to stream `/api/realtime` responses without buffering. Running multiple app processes against the same database requires a shared connection manager first. On the first authorized request after a process restart, unfinished runs are marked interrupted.

Messages are limited to 64 KiB, handshakes to 10 seconds and connections to 30 minutes. The live window displays up to 100 events. History pages contain 50 entries. The server accepts public destinations by default. Auto-reconnect runs while the tester is open and allows three retries after the initial attempt.

### Local integration test

Start the local dev server with `WS_LOCAL_FIXTURE=1 npm run dev`, then run `node tests/realtime.mjs` in another terminal. The test uses temporary users, a collection and a loopback echo server. Set `WS_TEST_BASE` if the app is listening on a different port. The fixture flag allows loopback only in development.

### Test the WebSocket editor by hand

1. Start PostgreSQL with `docker compose up -d`. Run `npx prisma migrate deploy` and `npx prisma generate`. Restart the app with `WS_LOCAL_FIXTURE=1 npm run dev` so the dev server can connect to the loopback fixture.
2. In another terminal run `node tests/websocket-fixture.mjs`. Open `/realtime`, select a workspace and enter `ws://127.0.0.1:8787`. Use the paths below on that same endpoint.
3. Open an event to inspect its payload. Open **Connection details** to inspect the stored run.

| Check | Action and expected result |
| --- | --- |
| Live connection | Click Connect. The status becomes connected and the timeline shows the handshake. Disconnect ends the run with close code 1000. |
| Message formats | Send text `hello`, JSON `{"hello":1}`, and binary `AP8=` in their respective formats. Each send produces a sent event and a matching received event. The binary event contains two bytes. Malformed JSON produces an error and no received event. |
| Ping | Click Ping. Look for **ping sent** and **pong received**. |
| Handshake settings | Before connecting to `/inspect`, add parameter `sample=one`, header `X-Test: two`, and subprotocol `chat`. The first received message reports all three. Disable a row and reconnect to see it omitted or null. |
| Runtime credentials | Add header `Authorization` with value `{{secret}}` and enter a dummy runtime value. Connect to `/inspect`. The fixture reports `hasAuthorization: true`. Inspect the run snapshot and reopen the saved configuration to verify the runtime value was excluded. |
| Collection lifecycle | Create a collection in the workspace if needed. Enter a connection name, choose the collection and save. Reopen it from the collection folder, rename it and save again. Deleting the definition removes it from the picker. Earlier runs remain in History. |
| Persistence and pagination | Connect to `/burst`. Refresh the page. Use Older events to find payload `0` and Return to live to find `119`. Review the run again after disconnecting. |
| Failures and retries | Connect to `/reject` for handshake status 401, then `/close` for close code 1001. Enable retry and connect to `/close` again. History shows up to four attempts. Repeat and click Disconnect during backoff to cancel the remaining retries. |
| Workspace isolation | Switch to a second workspace and check its collection and history pickers. Run `node tests/realtime.mjs` to verify that another user receives HTTP 403 when reading or controlling the first user's run. |

## Workspace access and invitations

Open **Invite** in the workspace header. **Invite Members** configures the role, permissions, expiration, and usage limit of a shareable link. **Manage Members** lists people, their status and join date, member actions, workspace settings, and recent activity. The workspace creator always retains administrative access.

| Role | Default access |
| --- | --- |
| Admin | Manage workspace content, members, invitations, settings, and activity. Only admins can delete content. |
| Editor | View content, edit collections, create and edit requests, and post updates. An admin can explicitly allow an editor to share existing view-only invitation links. |
| Member | View the workspace and its saved content. Creating requests, editing, commenting, and inviting are disabled by default. |

Each invitation grants its configured permissions when accepted. Regenerating a link revokes the previous link in the same transaction. Revoking a link affects future joins. Use **Suspend access** or **Remove member** for someone who has already joined. A suspended member requires admin restoration. A removed member needs an invitation issued after removal to rejoin.

### Deployment

1. Set the application's PostgreSQL connection, OAuth configuration, public Better Auth URL, and a stable, high-entropy server-side `BETTER_AUTH_SECRET` in each deployment environment.
2. Run `npx prisma migrate deploy` against that environment, then `npm run build`. The migrations backfill owner memberships and attribute older requests and WebSocket definitions to the workspace creator.
3. Serve the application over HTTPS. Exclude `/invite/*` paths from hosting, reverse-proxy, and analytics access logs or redact the token segment. The application suppresses those incoming request paths in Next.js development logs.
4. Invitation records store a token hash. Recovering a shareable URL for an authorized user uses the signing secret. After rotating that secret, regenerate existing links to distribute them again.

### Routes

| Route | Purpose |
| --- | --- |
| `GET /invite/[token]` | Validate a link, set a short-lived HTTP-only continuation cookie, and redirect to sign-in or the join page. |
| `/join` | Show the workspace and granted permissions. The Join Workspace action accepts the invitation and opens that workspace. |
| `POST /api/invitations/accept` | Authenticated JSON acceptance with a token. Returns the joined workspace ID. |
| `GET /api/workspaces/[workspace]/access` | Return current access, members, permitted invitations, and recent activity. Add `?activity=1&before=<event-id>` to page through older activity. |
| `POST /api/workspaces/[workspace]/access` | Generate, share, replace, and revoke links, update roles and restrictions, post updates, rename, or delete a workspace. |

Generate and accept operations are rate-limited per authenticated user in PostgreSQL. Redemption and membership changes lock the workspace row. Content mutations check permissions on the server, including the existing collection and request server actions and the WebSocket API.

### Verify locally

Start the app with the local PostgreSQL migrations applied. Run `node tests/workspace-access.mjs` to exercise invitation limits, authenticated joins, cross-workspace isolation, editing grants, admin-only deletion, suspensions, and audit retention. The test creates and cleans up temporary accounts and workspaces. Set `WS_TEST_BASE=http://127.0.0.1:PORT` if the app uses another port. The WebSocket regression suite above additionally requires `WS_LOCAL_FIXTURE=1` on the development server.

Invitation links use the address where you open the app, including the port on localhost. To invite someone to the deployed workspace, generate the link from that deployment.
