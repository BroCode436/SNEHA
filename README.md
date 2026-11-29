# SNEHA

> **📱 Patient app (Android):** [Download sneha-patient.apk](https://github.com/Sreshthovod/SNEHA/releases/latest/download/sneha-patient.apk)
>
> **🖥️ Caregiver login (web dashboard):** https://sneha-dashboard.onrender.com
>
> Demo server, synthetic data only. Setup steps: [Try it](#try-it-no-laptop-needed).

An assistive cognitive-activity and memory-support platform for older adults experiencing
dementia-related difficulties, designed for India's North Eastern Region. **SNEHA is not a
diagnostic system.** It does not detect, score or diagnose dementia; it runs activities,
records how they go, and gives caregivers and clinicians the record, with every automated
prompt reviewed by a person before it is reported as a concern.

**Status (last updated 2026-11-29):** Stages 0–8 and an alignment pass against the original
problem are documented in [docs/implementation-progress.md](docs/implementation-progress.md).
**Not production-ready**, not validated with patients or clinicians, and the phone app has not
been tested on a device in this repository's CI (there is no CI; see [Testing](#testing)).

---

## Contents

- [Components](#components)
- [Repository layout](#repository-layout)
- [What works](#what-works)
- [How it fits together](#how-it-fits-together)
- [Try it (no laptop needed)](#try-it-no-laptop-needed)
- [Local development](#local-development)
- [Configuration reference](#configuration-reference)
- [Scripts](#scripts)
- [Testing](#testing)
- [Deploying](#deploying)
- [Known gaps and open issues](#known-gaps-and-open-issues)
- [Contributing](#contributing)
- [Licence](#licence)

---

## Components

| Part | Path | Stack (locked versions where a lock file exists) |
|---|---|---|
| Patient app (Android-first) | [`apps/patient_app`](apps/patient_app/README.md) | Flutter (`stable` channel; Dart SDK `^3.11.0` in `pubspec.yaml`), sqflite, http, flutter_secure_storage, flutter_tts, record |
| Caregiver and clinician dashboard | [`apps/web_dashboard`](apps/web_dashboard/README.md) | React 19.3, React Router 7.18, TypeScript 6.0, Vite 8.3, Vitest 5.0, oxlint |
| Backend API | [`services/api`](services/api/README.md) | Python 3.12 (`>=3.12,<3.14`), FastAPI 0.143.1, Pydantic 2.14.1, SQLAlchemy 2.1.4, Alembic 1.20.0, argon2-cffi 25.1, psycopg 3.3.6, pandas 3.0.6, NumPy 2.5.4, ReportLab 5.0.1, google-genai 2.31.0, faster-whisper 1.2.1 |
| API contract | [`packages/api_contracts/openapi.json`](packages/api_contracts/README.md) | Generated from the FastAPI app; the dashboard's TypeScript types are generated from it |
| Shared docs | [`packages/shared_docs`](packages/shared_docs/README.md) | Glossary and personalization rules |
| Operations tools | [`tools/ui-qa`](tools/ui-qa/README.md) | Synthetic-data seeding and headless screenshot checks |

Versions were read from `services/api/uv.lock` and `apps/web_dashboard/package-lock.json`. The
Flutter version is the one the team declares; it could not be checked from this repository.

## Repository layout

```
SNEHA/
├── apps/
│   ├── patient_app/          Flutter app for the person with dementia (Android-first)
│   └── web_dashboard/        React dashboard for caregivers and clinicians
├── services/
│   └── api/                  FastAPI backend, Alembic migrations, scripts, tests
├── packages/
│   ├── api_contracts/        openapi.json (the API contract) and its README
│   └── shared_docs/          glossary and personalization rules
├── docs/                     architecture, safety/privacy, AI models, deployment, testing, progress
├── scripts/                  dev_api.sh, test_all.sh, demo_alignment.sh, export_openapi.sh
├── tools/ui-qa/              seed_synthetic.py and screenshots.mjs
├── .github/workflows/        keep-warm.yml (the only workflow; see Testing)
└── render.yaml               Render Blueprint: API, PostgreSQL, dashboard
```

Documentation map: [architecture](docs/architecture.md) ·
[API contracts](docs/api-contracts.md) · [AI and ML methods](docs/ai-and-ml-methods.md) ·
[AI models](docs/ai-models.md) · [safety and privacy](docs/safety-and-privacy.md) ·
[privacy and safety plan](docs/privacy-and-safety.md) · [offline strategy](docs/offline-strategy.md) ·
[testing and validation](docs/testing-and-validation.md) · [deployment](docs/deployment.md) ·
[feature matrix](docs/feature-matrix.md) · [stage 8 validation report](docs/stage8-validation-report.md)

## What works

| Requirement | What SNEHA does | Offline on the phone |
|---|---|---|
| Caregiver-approved Memory Bank | Caregivers add memories (text, people, places, photos). Only **approved** memories reach the phone, activities or AI. Relevance is scored from stored tags, kind and relationships (no invented or inferred memories); the best matches are used first. | ✅ (approved cache) |
| Engagement-driven adaptation | Between activities, a rules engine picks the activity, level, hints and rest, and states the reason. Inside an activity a comfort policy can add hints, shorten, or offer a rest, again with reason codes. | ✅ |
| Fatigue | The person can say they are tired, and a caregiver can record "a little tired" or "very tired". Either changes the running activity at once and the next suggestions. Dashboard tiredness notes reach the phone at the next sync. | ✅ |
| Safety | Stop always wins, including over an AI model. The app never lengthens an activity. The activity screens have no countdowns. | ✅ |
| Session record | Every answer (with its response time), hint, pause, tiredness report and app decision is stored and shown as "What happened" on the dashboard. | ✅ (queued for sync) |
| Longitudinal view | Descriptive trends against the person's own baseline. Missing days are shown as missing. | dashboard (online) |
| Human review | Automated prompts become review items. A managing caregiver confirms or dismisses each one with a reason. Clinicians see **confirmed** items only. | dashboard (online) |
| 8–9 day PDF | Three parts: recorded data; automated prompts with their review status; caregiver-confirmed concerns. Tiredness is broken down by source. Generated without an LLM. | dashboard (online) |
| Voice | Read-aloud through the phone's own text-to-speech. Optional server speech recognition (faster-whisper). Touch input always works. | read-aloud only if the phone has a voice |
| Memory relationships | Person memories can carry a relationship (for example a family member), stored by the API and used by retrieval. | ✅ |
| Cloud AI and voice consent | Conversation text is sent to an online AI provider only when the patient has granted `cloud_ai` consent (enforced in `conversation/service.py`). Speech processing has its own `voice_processing` consent. | n/a |

**Supported languages.**
- *Patient app UI:* English is complete. Hindi, Assamese and Bengali are drafts that cover core navigation only and need native-speaker review; missing strings fall back to English. Bodo, Garo, Khasi, Manipuri, Mizo, Nagamese and Nepali show English, and the language screen says so.
- *Dashboard UI:* English is complete; Hindi is a draft with a partial table.
- *Speech recognition (server):* faster-whisper covers Assamese, Bengali, English, Hindi and Nepali. The other SNEHA languages are not in Whisper and are rejected. Only English has been tested, on one synthetic clip (`services/api/tests/fixtures/synthetic_speech_en.wav`). Details: [docs/ai-and-ml-methods.md](docs/ai-and-ml-methods.md).

**Offline limits.** Without a connection the phone cannot pair with a person, use voice input, receive new approved memories or dashboard notes, or upload results (they wait in the outbox). Cloud AI and speech recognition never run offline.

## How it fits together

```
 Patient app (Flutter, sqflite)                 Dashboard (React)
  ├─ activity runner + on-device rules             │ HTTPS, bearer session token
  ├─ local database + outbox                       │
  └─ sync service ──── /api/v1/sync/push|pull ─────┤
                                                    ▼
                         FastAPI  /api/v1  (services/api)
                          ├─ auth: sessions, device pairing, email verification
                          ├─ access: caregiver / clinician grants, consents
                          ├─ activities, sessions, personalization engine
                          ├─ memories, review items, observations, routines
                          ├─ conversation: deterministic | gemini | local model
                          ├─ speech: faster-whisper (ASR), Indic Parler-TTS (optional)
                          ├─ analytics + ReportLab PDF reports
                          └─ files (photos) on local disk
                                                    │
                                    PostgreSQL (production) / SQLite (development)
```

Key design points, from the code:
- **Pairing.** A caregiver creates a short-lived code for a person; the phone exchanges it for a device session (`POST /api/v1/auth/device/pair`). The code is stored hashed.
- **Sessions.** Opaque bearer tokens, stored hashed; lockout after repeated failed logins.
- **Conversation providers.** `deterministic` (default, always works, never leaves the server), `gemini` (optional, consent-gated, falls back to deterministic), `local` (an OpenAI-compatible model server on the operator's own hardware).
- **Models are never downloaded at start-up.** Speech weights are fetched explicitly with `scripts/download_models.py`.
- **Email.** `log` (development only: it prints the links), `smtp`, `brevo_api` (for hosts that block SMTP), or `disabled`.

## Try it (no laptop needed)

A demo copy runs online. **Use synthetic data only**: it is a test server, not for real
patient information.

| What | Where |
|---|---|
| Patient app for Android | **[Download sneha-patient.apk](https://github.com/Sreshthovod/SNEHA/releases/latest/download/sneha-patient.apk)** ([release notes](https://github.com/Sreshthovod/SNEHA/releases/latest)) |
| Caregiver and clinician dashboard | https://sneha-dashboard.onrender.com |
| API health check | https://sneha-api.onrender.com/api/v1/health |

The APK download link and the dashboard both responded when checked on 2026-11-29. The API
health URL did not respond within the check's 80-second window, which is expected on a free
host that sleeps.

### Install the app on an Android phone

1. Open the download link above on the phone and download the APK.
2. Open the file. If Android asks, allow **"Install unknown apps"** for your browser or files app.
   Play Protect may warn that the app is from an unknown developer (it is a test build that
   is not on the Play Store); choose **Install anyway**.
3. Open **SNEHA**, choose a language and continue.

### Connect the phone to a person (needs internet once)

1. Open the [dashboard](https://sneha-dashboard.onrender.com) and **register** a caregiver
   account. On the demo server you must confirm the email address before signing in (see
   [Deploying](#deploying)).
2. Add the person (synthetic details), then create a **pairing code** for the phone on their page.
3. In the app, enter the code when asked (or choose "For caregivers" → add a profile).

After pairing, activities, approved memories and suggestions work **offline**; the phone
shares its records whenever it is online.

### Things to know about the demo server

- It runs on Render's free plan, which sleeps after about 15 minutes without requests. A
  scheduled GitHub Action ([keep-warm.yml](.github/workflows/keep-warm.yml)) calls the health
  endpoint every 10 minutes. The dashboard's sign-in page starts waking the server as soon as
  it opens, waits up to 90 seconds, and says so if it is still waking. A rare cold start can
  still make the first sign-in take about a minute.
- The workflow is not a guarantee: GitHub schedules are best-effort, and it has no effect once
  the blueprint is moved to a paid instance (the workflow's own comment says to remove it then).
- The free database is subject to Render's free-plan limits (the team's notes say it expires
  after about 30 days). The blueprint has no persistent disk, so **uploaded photos are lost when
  the server restarts**; photos already on the phone stay there.
- The APK is signed with a development key. It is for testing, not for distribution.

## Local development

### Prerequisites

| Tool | Version used | Install |
|---|---|---|
| uv | 0.11+ (0.13 was used for the checks in [Testing](#testing)) | `brew install uv` or the [uv installer](https://docs.astral.sh/uv/); fetches Python 3.12 automatically |
| Node.js | 20.19+ (`engines` in the dashboard's `package.json`) | `brew install node`, or nvm-windows / the official installer |
| Flutter | stable channel, version declared by the team as 3.41 | <https://docs.flutter.dev/get-started/install> |
| Android SDK | only for device and APK builds | Android Studio, then `flutter doctor --android-licenses` |
| PostgreSQL | 16+, optional locally | `brew install postgresql@16`, or Docker `postgres:16` |

On Windows, the shell scripts in `scripts/` and `tools/` need Git Bash (or WSL). The commands
below work in PowerShell or Git Bash.

### Backend API

```bash
cd services/api
uv sync                                  # creates .venv from uv.lock
cp .env.example .env                     # local config; defaults to SQLite ./sneha_dev.db
uv run alembic upgrade head              # create the schema and seed the activity catalogue
uv run uvicorn app.main:app --reload     # http://localhost:8000/docs
```

Or run `./scripts/dev_api.sh`, which does all of the above (it creates `.env` if missing and
listens on `HOST`/`PORT`, defaulting to 127.0.0.1:8000).

Check it: `curl localhost:8000/api/v1/health` (liveness) and `curl localhost:8000/api/v1/health/ready` (readiness, which checks database connectivity and the migration revision).

Interactive API documentation is served by FastAPI at `/docs`. The committed contract is
[`packages/api_contracts/openapi.json`](packages/api_contracts/openapi.json).

### Web dashboard

```bash
cd apps/web_dashboard
cp .env.example .env.local               # VITE_API_BASE_URL=http://localhost:8000
npm ci
npm run dev                              # http://localhost:5173
```

Details: [apps/web_dashboard/README.md](apps/web_dashboard/README.md).

### Patient app

```bash
cd apps/patient_app
flutter pub get
flutter run --dart-define=SNEHA_API_BASE_URL=http://10.0.2.2:8000   # Android emulator → host API
```

On a physical phone, use your computer's LAN address (for example `http://192.168.1.20:8000`) and
start the API with `--host 0.0.0.0`. Or, over USB, run `adb reverse tcp:8000 tcp:8000` and use
`http://127.0.0.1:8000`. To use the phone without a computer, install the release APK built against
the online API (see [Try it](#try-it-no-laptop-needed)).

## Configuration reference

### API (`services/api`, environment variables with the `SNEHA_` prefix)

Read by `app/core/config.py`. A local `.env` file is loaded automatically. Values in the table are
the defaults in code; `.env.example` sets `SNEHA_ENVIRONMENT=development`.

| Variable | Default | Purpose |
|---|---|---|
| `SNEHA_ENVIRONMENT` | `development` | `development`, `test`, `staging` or `production`. Staging and production enforce the rules below and refuse to start otherwise. |
| `SNEHA_DATABASE_URL` | `sqlite:///./sneha_dev.db` | SQLite for development; `postgresql://…` (normalised to psycopg) for anything deployed. |
| `SNEHA_SECRET_KEY` | unset | Required (≥ 32 characters) outside development and test. Used to HMAC pairing codes. |
| `SNEHA_CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Comma-separated. Deployed environments must use `https://` origins and no `*`. |
| `SNEHA_DEBUG`, `SNEHA_DATABASE_ECHO` | `false` | Must be `false` when deployed. Echoing SQL would log patient data. |
| `SNEHA_EMAIL_BACKEND` | `log` | `log` (development only), `smtp`, `brevo_api`, or `disabled`. Deployed environments must not use `log`. |
| `SNEHA_EMAIL_FROM` | `SNEHA <no-reply@localhost>` | Sender address. |
| `SNEHA_SMTP_HOST`, `_PORT`, `_SECURITY`, `_USERNAME`, `_PASSWORD` | unset; port 587; `starttls` | For `smtp`. `_SECURITY` is `starttls`, `ssl` or `none` (`none` is refused when deployed). |
| `SNEHA_BREVO_API_KEY` | unset | For `brevo_api`. Required when that backend is selected. |
| `SNEHA_DASHBOARD_URL` | `http://localhost:5173` | Base for links in emails. Must be `https://` when deployed. |
| `SNEHA_REQUIRE_EMAIL_VERIFICATION` | `false` | When `true`, caregivers and clinicians must confirm their email before signing in. Needs an email backend other than `disabled`. |
| `SNEHA_CONVERSATION_PROVIDER` | `deterministic` | `deterministic`, `gemini` or `local`. |
| `SNEHA_GEMINI_API_KEY`, `SNEHA_GEMINI_MODEL` | unset; `gemini-3.6-flash` | Used only with the patient's `cloud_ai` consent. Check the model ID before deploying; model IDs are retired over time. |
| `SNEHA_LOCAL_LLM_BASE_URL`, `SNEHA_LOCAL_LLM_MODEL` | unset; `llama3.2:3b-instruct` | OpenAI-compatible local server (Ollama, llama.cpp, vLLM). Used only with `SNEHA_CONVERSATION_PROVIDER=local`. |
| `SNEHA_ASR_MODEL_PATH` | unset | Directory of explicitly downloaded faster-whisper weights. Without it, speech recognition reports unavailable. |
| `SNEHA_TTS_MODEL_PATH` | unset | Directory of Indic Parler-TTS weights, for the optional server-side `POST /api/v1/speech/synthesize` route. |
| `SNEHA_REPORT_FONT_PATH` | unset | Unicode TTF so PDFs can print Indic scripts; without it, characters outside Latin-1 are replaced. |
| `SNEHA_MEDIA_ROOT` | `./var/media` | Where uploaded photos are stored (outside any web root). |
| `SNEHA_MAX_UPLOAD_BYTES` | 5 MiB | Upload size limit. |
| `SNEHA_SESSION_TTL_HOURS`, `SNEHA_DEVICE_SESSION_TTL_DAYS` | 12; 90 | Session lifetimes. |
| `SNEHA_MAX_FAILED_LOGINS`, `SNEHA_LOCKOUT_MINUTES` | 5; 15 | Account lockout after repeated failures. |

Other settings (token lifetimes, speech length limits, consent policy version) are in the same
file. The full list is the `Settings` class.

### Patient app (build-time `--dart-define`, never secrets)

| Define | Default | Purpose |
|---|---|---|
| `SNEHA_API_BASE_URL` | `http://10.0.2.2:8000` | Backend base URL. Must be `https://` when `SNEHA_ENV=production`. |
| `SNEHA_ENV` | `development` | `development`, `staging` or `production`. Any other value is rejected. |

### Web dashboard (build-time `VITE_` variables, never secrets)

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` | Backend base URL. Must be an absolute `http(s)` URL. |
| `VITE_LIVE_API_URL` | unset | Enables the optional live-API smoke test. |

## Scripts

| Script | What it does |
|---|---|
| `scripts/dev_api.sh` | Creates `.env` if missing, syncs dependencies, applies migrations, and starts the API with reload. |
| `scripts/test_all.sh` | Runs every check: API ruff + ruff format + pytest + OpenAPI contract check; dashboard API types, Vitest, typecheck, lint, build; patient app `flutter analyze` and `flutter test`. Stops at the first failure. Needs Flutter. |
| `scripts/demo_alignment.sh` | Runs the API demonstration (`services/api/scripts/demo_alignment.py`) and the patient app's adaptation and offline tests. Needs Flutter. |
| `scripts/export_openapi.sh` | Regenerates `packages/api_contracts/openapi.json` from the API. |

Scripts in `services/api/scripts/`:

| Command | Purpose |
|---|---|
| `uv run python scripts/manage.py verify-clinician <email>` | Marks a clinician account as verified. |
| `uv run python scripts/manage.py deactivate-user <email>` | Deactivates an account. |
| `uv run python scripts/manage.py create-admin <email> <full name>` | Creates an administrator account; prompts for a password of at least 12 characters. |
| `uv run python scripts/generate_due_reports.py [--days 8\|9] [--dry-run]` | Generates the 8–9 day report for each patient who is due. Idempotent; exits 1 on any failure. **Nothing in this repository schedules it** (see [Deploying](#deploying)). |
| `uv run python scripts/export_openapi.py [--check]` | Writes the contract; `--check` fails if the committed file is stale. |
| `uv run python scripts/download_models.py asr [--size small] [--revision SHA]` | Downloads speech weights. Explicit only; nothing downloads at start-up. |
| `uv run python scripts/demo_alignment.py` | Runs the acceptance demonstration on a throwaway database. |

`tools/ui-qa/seed_synthetic.py` seeds a **development** API with one fictional family (never point it at a real deployment).

## Testing

### What was run for this README (2026-11-29, Windows 11, this checkout)

| Check | Command | Result |
|---|---|---|
| API lint | `uv run ruff check .` | Passed |
| API formatting | `uv run ruff format --check .` | Passed (147 files) |
| API tests | `uv run pytest` | **386 passed, 1 failed, 4 skipped, 6 errors** in 10 min 20 s (run on 2026-11-29). The failure and the errors are Windows-specific; see [Known gaps](#known-gaps-and-open-issues). |
| Dashboard unit and flow tests | `npm test` | 83 passed, 2 skipped, **1 failed** of 86 (the failure is the Windows issue in [Known gaps](#known-gaps-and-open-issues)) |
| Dashboard lint | `npm run lint` | 0 errors, 1 warning (`MemoriesSection.tsx:336`) |
| Dashboard production build | `npm run build` | Passed |
| Dashboard API types | `npm run check:api` | **Failed** on this Windows checkout (line endings; content identical) |
| Patient app | `flutter analyze`, `flutter test` | **Not run**: Flutter is not installed on the machine used for these checks |

### Test suites in the repository

- **API** (`services/api/tests`, 32 modules): unit and integration tests for auth, authorization,
  access lifecycle, activities, the adaptive engine, personalization, memories, review items,
  observations, sync, files, speech, conversation, reports and analytics, plus end-to-end
  workflows and a contract test that fails if `openapi.json` is stale. PostgreSQL-only tests skip
  unless `SNEHA_TEST_POSTGRES_URL` is set. On PostgreSQL the schema of that database is
  **dropped and recreated for every test**: never point it at data you need.
- **Dashboard** (`apps/web_dashboard/src`, `tests`): 16 test files, including 11 screen-flow suites
  that run against a fake API.
- **Patient app** (`apps/patient_app/test`): 33 Dart test files covering the runner,
  adaptation, offline behaviour, sync, local database, read-aloud safety, speech input, l10n and
  widget flows, plus a UI screenshot test. Not run for this README.

### CI

The repository has **one** GitHub Actions workflow, `keep-warm.yml`, which only pings the demo
API. Nothing runs the test suites or the contract check automatically. `scripts/test_all.sh` is
the intended full check and must be run by hand.

## Deploying

[`render.yaml`](render.yaml) is a Render Blueprint with three resources:

| Resource | What it is | Notes |
|---|---|---|
| `sneha-db` | PostgreSQL (free plan) | Connection string injected into the API as `SNEHA_DATABASE_URL`. |
| `sneha-api` | Docker web service built from [`services/api/Dockerfile`](services/api/Dockerfile) | Health check `/api/v1/health`. Runs `alembic upgrade head` on start. Generates `SNEHA_SECRET_KEY`. Sets `SNEHA_ENVIRONMENT=production`, `SNEHA_CONVERSATION_PROVIDER=deterministic`, `SNEHA_EMAIL_BACKEND=brevo_api` and `SNEHA_REQUIRE_EMAIL_VERIFICATION=true`. |
| `sneha-dashboard` | Static site from `apps/web_dashboard` | `npm ci && npm run build`, publishes `dist/`, rewrites all paths to `index.html`. |

**Steps:** in Render choose **New → Blueprint**, select this repository and branch, and apply.
Then, in the `sneha-api` service, enter `SNEHA_BREVO_API_KEY` and `SNEHA_EMAIL_FROM` (both are
`sync: false`, so the Blueprint does not store them). Without them, the API refuses to start in
production (`brevo_api` requires the key), and sign-in cannot succeed because email confirmation
is required.

If your service names differ, update `SNEHA_CORS_ALLOWED_ORIGINS`, `SNEHA_DASHBOARD_URL` and
`VITE_API_BASE_URL`. Build the app against your API:

```bash
cd apps/patient_app
flutter build apk --release \
  --dart-define=SNEHA_API_BASE_URL=https://<your-api>.onrender.com \
  --dart-define=SNEHA_ENV=production
```

**Production checks the API enforces at start-up** (`app/core/config.py`): PostgreSQL, a secret of
at least 32 characters, debug and SQL echo off, HTTPS-only CORS origins without `*`, an email
backend other than `log`, a valid email configuration, and an `https://` dashboard URL.

**Scheduled work.** The 8–9 day reports are not generated automatically by anything in this
repository. [docs/deployment.md](docs/deployment.md) suggests running
`scripts/generate_due_reports.py` daily (for example at 02:00 Asia/Kolkata) with a scheduler. The
Render Blueprint does not create that job.

**Storage.** The blueprint has no persistent disk. Uploaded photos live in `SNEHA_MEDIA_ROOT`
(`./var/media` in the image) and disappear when the container is replaced.

## Known gaps and open issues

**Product and clinical gaps**
- No AI opt-out per memory yet (cloud AI is controlled by the patient's consent, not per item).
- New strings in the patient app are English-only, apart from the partial drafts above.
- The new activity runner, caregiver screen and sync have not been tried on a real phone (the team's note in the progress documents).
- No study with older users or clinicians has been done.

**Security findings.** The open findings O1–O5 are listed with their status in
[docs/stage8-validation-report.md](docs/stage8-validation-report.md):
- **O1** (medium if an owner role is wanted): any managing caregiver can remove other managers, including the creator, and erase the patient.
- **O2** (low): login reveals whether an account exists after five failed attempts, and anyone can lock an account for 15 minutes. Inviting a caregiver or clinician also reveals whether an email is registered.
- **O3** (low): rate limits are per process and per IP; pairing codes have about 40 bits of entropy. A shared limiter is needed at deployment.
- **O4** (low): no storage quotas, no report deletion, and uploaded photos that are never attached to a memory are not cleaned up.
- **O5** (low): deploying without `SNEHA_ENVIRONMENT=production` silently uses development rules (development pairing secret, SQLite, HTTP CORS allowed).

**Repository issues found while preparing this README**
- **API tests on Windows (2026-11-29):** `test_rate_limiter_forgets_idle_clients` fails. All ten
  timestamps were identical, so the zero-second idle window never expired. The likely cause is
  clock resolution on this machine, not the limiter; this has not been confirmed on Linux. Six
  errors come from `test_invalid_audio_is_rejected` in `tests/test_speech.py`, whose parametrized
  IDs contain raw WAV bytes. The error text is "the environment variable is longer than 32767
  characters", which suggests pytest's current-test variable is too long for Windows. Likely, not
  confirmed. Not run on Linux or macOS.
- **No CI** runs the tests, the contract check or the linters (see [Testing](#testing)).
- **The dashboard's API-type check fails on Windows** with `core.autocrlf=true`, and one contract test there fails because it calls an npm shim that does not exist on Windows. Details in [apps/web_dashboard/README.md](apps/web_dashboard/README.md#known-issues-verified-on-windows-2026-11-29).
- **No licence file.** The repository does not say under what terms the code may be used.
- **No `SECURITY.md`**, so there is no published way to report a vulnerability.
- **`scripts/*.sh` require Bash**, so on Windows they need Git Bash or WSL.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. The short version:

- Secrets only in environment variables or git-ignored `.env` files. Never in code.
- Synthetic data only: no real patient information anywhere in the repository.
- Timezone-aware timestamps only; UUID record IDs.
- An API change requires regenerating `packages/api_contracts/openapi.json` (`uv run python scripts/export_openapi.py`) and committing it. The API's contract test enforces it.
- Model weights are never committed or downloaded at start-up.

## Licence

No licence file is present in the repository. Until one is added, all rights are reserved by the
authors and no permission to use, copy or distribute the code is granted.
