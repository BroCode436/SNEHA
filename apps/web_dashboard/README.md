# SNEHA caregiver and clinician dashboard

React 19 + TypeScript 6 + Vite 8 single-page app. Caregivers manage patients, memories,
observations, reports and consents; clinicians see only what a patient has granted them.
Synthetic data only. The dashboard talks only to the SNEHA API; it holds no secrets.

Versions below are the locked ones in `package-lock.json`.

| Piece | Version / tool |
|---|---|
| React / React DOM | 19.3 |
| React Router | 7.18 (`react-router-dom`) |
| TypeScript | 6.0 |
| Vite / `@vitejs/plugin-react` | 8.3 / 6 |
| Vitest + Testing Library + jsdom | 5.0 / 16 / 30 |
| Lint | oxlint (`.oxlintrc.json`) |
| API types | `openapi-typescript` 7.13, generated from `packages/api_contracts/openapi.json` |

## Setup

```bash
cd apps/web_dashboard
cp .env.example .env.local      # VITE_API_BASE_URL=http://localhost:8000
npm ci
npm run dev                     # http://localhost:5173
```

Requires Node.js 20.19 or newer (`engines` in `package.json`).

## Configuration

| Variable | Default | Notes |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` | Absolute `http(s)` URL, no trailing slash needed. Checked at start-up by `src/config/env.ts`; a bad value throws a `ConfigError`. |

Only `VITE_`-prefixed variables reach the browser bundle, so never put secrets in them.
The API must list the dashboard origin in `SNEHA_CORS_ALLOWED_ORIGINS` (local default:
`http://localhost:5173`).

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Vite dev server |
| `npm run build` | `tsc -b` then `vite build` into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | `vitest run` (all suites once) |
| `npm run test:watch` | Vitest in watch mode |
| `npm run typecheck` | `tsc -b` only |
| `npm run lint` | `oxlint` |
| `npm run gen:api` | Regenerate `src/api/schema.d.ts` from the committed OpenAPI contract |
| `npm run check:api` | Fail if `schema.d.ts` differs from a fresh generation (see *Known issues*) |

## Routes

Defined in `src/routes.tsx`.

| Path | Who | Page |
|---|---|---|
| `/login`, `/register` | anyone | Sign in / create a caregiver or clinician account |
| `/verify-email`, `/forgot-password`, `/reset-password` | anyone | Account email flows |
| `/app/dashboard` | caregiver | Caregiver home |
| `/app/patients` | caregiver | Patient list and creation |
| `/app/clinician` | clinician | Clinician view (confirmed review items only) |
| `/app/settings` | any signed-in user | Settings |
| `/app/patients/:patientId/...` | depends on section | Memories (caregiver), observations, history, analytics, progress, preferences, reports and report viewer, people (caregiver), consent |

Role guards live in `src/components/layout/Guards.tsx`. The home path for each signed-in user
is chosen in `src/state/auth.ts`; a role the dashboard does not support goes to
`/app/unsupported`.

## Source layout

```
src/
  api/          typed API client per resource (patients, memories, reports, ...), auth, client.ts
  components/   shared UI (ui/), layout/ (AppShell, guards), analytics widgets, PDF/report buttons
  config/       env.ts: build-time configuration and its test
  hooks/        useAsync, useBackendStatus, useReviewItems, useDocumentTitle
  i18n/         strings.ts: UI strings. English is complete; Hindi is a draft with a partial table.
  lib/          pure helpers: analytics, dates, labels, personalization, reports
  pages/        route components; patient/ holds the per-patient sections
  state/        auth and patient/settings providers
  styles/       tokens.css, global.css, refresh.css
  test/         shared harness, setup, and flow tests (test/flows/*.test.tsx)
tests/          unit tests for the generated types and report reason labels
```

## Tests

`npm test` runs 86 tests in 16 files (last run on 2026-11-29: 83 passed, 2 skipped, 1 failed;
see *Known issues*). The flow tests under `src/test/flows/` (11 files) exercise whole screens
with a fake API harness (`src/test/harness.tsx`). `src/test/live-api.test.ts` runs only when
`VITE_LIVE_API_URL` is set; otherwise it is skipped.

`src/test/banned-words.ts` holds terms that must not appear in patient-facing copy; tests
check for them.

## Known issues (verified on Windows, 2026-11-29)

- **`npm run check:api` fails on a Windows checkout** even though the content matches. The
  committed `schema.d.ts` uses LF; with `core.autocrlf=true` the working copy has CRLF, and
  the generator writes LF, so the byte-for-byte comparison fails. The file contents are
  identical when line endings are ignored. Workaround: check out with LF
  (`git config core.autocrlf input`), or run the check on Linux or macOS. The repository has no
  CI workflow that runs it (see the root README).
- **The contract test in `tests/apiTypes.test.ts` fails on Windows** with `spawnSync ... node_modules\.bin\openapi-typescript ENOENT`. npm creates a `.cmd` shim on Windows, which the test does not use.
- **One lint warning:** `src/pages/patient/MemoriesSection.tsx:336` calls `setState` synchronously inside an effect (`react(set-state-in-effect)`). Not an error; the build passes.
- Vitest reports that jsdom is recreated 16 times per run (about 78 s of environment setup). Slow, not failing.

## Build for production

```bash
npm run build        # output in dist/
```

`render.yaml` deploys this as a static site with `VITE_API_BASE_URL=https://sneha-api.onrender.com`
and a rewrite of all paths to `index.html`.
