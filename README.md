# VSI Super Admin Control Center

The admin console for ValGrow Search Intelligence (VSI). Platform staff use it to manage:
- client accounts and their websites
- staff roles
- which product features (modules) are switched on
- plans and their limits
- platform settings and content defaults
- announcements to clients

It also shows integration status, the audit log and system health.

## How it works

```
Browser ──► Super Admin (this repo, port 3100) ──► VSI /api/admin/* (port 3000) ──► VSI SQLite database
            serves the UI and passes requests on      checks permissions, applies changes,
            (keeps the admin's VSI session)           writes the audit log
```

**VSI owns the data and every rule.** This app never opens VSI's database. Every action is an HTTP call to VSI's admin API, which:
- checks the admin's role and permission on the server
- validates and saves the change
- records it in an append-only audit log

**Changes reach customers on their next request:**
- A module that is turned off disappears from the VSI menu, and VSI refuses its API with `403`.
- A suspended client is signed out everywhere at once and cannot sign in.
- Plan limits are enforced from persistent usage counters.
- Content defaults apply to the next article generated.

**How admins sign in:**
- Admins use their normal VSI account. VSI must accept it as an admin, or sign-in is refused.
- The VSI session is kept on this server. The browser only holds this app's own `HttpOnly; SameSite=Strict` cookie.

**Who is a super admin:** accounts listed in VSI's `ADMIN_EMAILS` are super admins. They can grant the roles `admin`, `support` and `read_only` from **Users & roles**. Nobody can change their own role.

## Requirements

- Node.js 22.13 or newer. There are no npm dependencies.
- A VSI server that includes the admin layer (VSI branch `admin-api`: `server/admin.js`).

## Run locally

1. Start VSI (in the VSI repo):
   ```sh
   # .env must include ADMIN_EMAILS=you@example.com
   npm start                 # http://localhost:3000
   ```
2. Start the Super Admin (in this repo):
   ```sh
   cp .env.example .env      # VSI_URL=http://localhost:3000, PORT=3100
   npm start                 # http://localhost:3100
   ```
3. Sign in with the VSI account whose email is in `ADMIN_EMAILS`.
   - If that account only uses Google sign-in, set a password in VSI first: VSI Settings → Password.

## Tests

```sh
npm test       # end-to-end: this gateway against a real in-memory VSI (no mocked VSI)
npm run check  # syntax check
```

- **Where VSI comes from:** the tests import VSI from `../vsi-valgrow-search`. Set `VSI_REPO_DIR` to use another checkout.
- **What they cover:**
  - sign-in refusal for customers
  - cookie isolation (the VSI session never reaches the browser)
  - CSRF blocking
  - module on/off changing real VSI behaviour
  - suspension
  - audit logging
  - path traversal
  - sign-out
- **VSI's own tests:** `server/test/admin.test.js` in the VSI repo covers server enforcement, permissions and escalation rules.

## Environment variables

| Variable | Where | Purpose |
|---|---|---|
| `VSI_URL` | Super Admin | Base URL of the VSI server. |
| `PORT` | Super Admin | Port to listen on (default `3100`). |
| `ADMIN_EMAILS` | VSI | Comma-separated super admin emails (bootstrap; cannot be removed from the console). |
| `SOURCE_COMMIT` / `GIT_SHA` | VSI (optional) | Shown on System health as the running commit. |

API keys (Google, AI providers, PageSpeed, SerpApi, DataForSEO) stay in VSI's environment:
- The console shows only whether each one is configured. It never shows a value.
- To change a key, change it in the hosting environment and restart VSI.

## Deploy

1. **Deploy VSI with the admin layer first.**
   - On start, VSI runs additive migrations only: new tables, plus new columns on `users` and `sessions`. No data is changed or removed.
   - Back up `data/valgrow.db` before deploying.
2. **Deploy this app as a separate service** (`npm start`) with `VSI_URL` pointing at VSI's internal or public URL.
3. **Put it behind HTTPS.** When the proxy sends `x-forwarded-proto: https`, the session cookie gets `Secure`.
4. **Restrict who can reach it** (VPN, IP allow-list or a separate admin subdomain). It is staff-only.

Notes:
- Admin sessions live in this process's memory. A restart signs admins out; customers are not affected.
- VSI records the gateway's IP in the audit log for admin actions.

## Rollback

- **This app:** stop it. VSI is unaffected.
- **VSI:** redeploy the previous VSI build.
  - The new tables and columns are additive and are ignored by older code, so no down-migration is needed.
  - To return to exactly the earlier database, restore the backup you took before deploying.

## Sections

| Section | What it does | Permission |
|---|---|---|
| Overview | Live totals, requests per day, usage by feature, alerts, newest clients, recent admin activity. Revenue shows "Not enabled" because billing is not built. | `overview.read` |
| Clients | Search, filter and sort accounts. Open one to: change plan, suspend or reactivate, reset access (one-time temporary password), revoke sessions, set per-client feature overrides. Also shows sign-in history, usage and admin history. | `users.*` |
| Websites | All websites with owner, audit health and integrations. Rename, move to another client, delete (typed confirmation and a reason). | `projects.*` |
| Users & roles | Staff list, role changes (super admin only) and the permission matrix. | `users.read`, `roles.grant` |
| Module control | Switch any VSI feature on or off for everyone. Shows readiness (missing server keys), 7-day usage and errors. | `modules.*` |
| Plans & limits | Plans set the features included, a website limit and daily request limits per feature. Also sets the default plan for new accounts. | `plans.*` |
| Content defaults | Tone, length, brand-mention style and objective used when a client leaves those fields empty. | `settings.*` |
| Integrations | Configured or not, connections, 7-day requests, failures and last success for each external service. | `integrations.read` |
| Notifications | Announcements to everyone or one client, with read counts and expiry. | `notifications.*` |
| Platform settings | Maintenance mode (needs a reason), sign-ups open or closed, platform name, support email, time zone. | `settings.*` |
| Audit log | Every admin change and refused attempt: who, what, before and after, reason, IP. Read-only. | `audit.read` |
| System health | VSI server, database ping, uptime, memory, running jobs, today's errors per feature, version. | `health.read` |

## Known limitations

- **No payments:** plans control features and limits only.
- **Limited Google support:**
  - No Google sign-in for the console itself; admins use their VSI email and password.
  - Business Profile data still depends on Google approving API access for the project.
- **Daily-limit counting:** daily limits count write actions per feature per UTC day. Viewing pages is never limited.
- **Usage history:** counting starts when the admin layer is deployed. Earlier activity is not backfilled.
