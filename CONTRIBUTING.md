# Contributing to SNEHA

Thank you for helping. SNEHA supports older adults with dementia-related difficulties and
their caregivers, so a few rules matter more here than in most projects. Please read the
rules below before opening a pull request.

## Rules that are not negotiable

1. **Synthetic data only.** No real patient, caregiver, clinician or family information goes
   anywhere in the repository: not in code, tests, fixtures, screenshots, logs or docs. Use
   fictional names and invented details.
2. **No secrets in the repository.** Keys, tokens and passwords come from environment
   variables or git-ignored `.env` / `.env.local` files. The dashboard and the patient app
   ship every build-time value to the user, so they must never receive a secret.
3. **Timezone-aware timestamps.** Use the helpers in `services/api/app/core/time.py`; never
   store naive datetimes.
4. **UUID record IDs.** Create them with `app/core/ids.py`.
5. **Model weights are never committed, and never downloaded at start-up.** Speech weights
   are fetched explicitly with `scripts/download_models.py`.
6. **Do not weaken the safety rules.** Stop must always win, the app must never lengthen an
   activity, and automated prompts must go through human review before anyone sees them as a
   concern. Changes to the adaptation engine, the fatigue handling or the review flow need a
   note in the pull request explaining the safety effect.

## Setting up

See the [Local development](README.md#local-development) section of the root README. In short:

```bash
cd services/api && uv sync && uv run alembic upgrade head
cd apps/web_dashboard && npm ci
cd apps/patient_app && flutter pub get
```

## Before you open a pull request

Run the checks that match what you changed. The full set is `./scripts/test_all.sh` (it needs
Flutter and Git Bash or WSL on Windows).

| You changed | Run |
|---|---|
| `services/api` | `uv run ruff check . && uv run ruff format --check . && uv run pytest` |
| An API route or schema | `uv run python scripts/export_openapi.py`, then commit `packages/api_contracts/openapi.json` |
| `apps/web_dashboard` | `npm run check:api && npm test && npm run lint && npm run build` |
| `apps/patient_app` | `flutter analyze && flutter test` |

`pytest` skips PostgreSQL-only tests unless `SNEHA_TEST_POSTGRES_URL` is set. Those tests drop
and recreate the `public` schema of the database they point at, so only use a throwaway
database.

## Changing the API

- The contract is `packages/api_contracts/openapi.json`. The API's contract test fails if it is
  stale, so regenerate and commit it with the change.
- The dashboard's TypeScript types are generated from that contract (`npm run gen:api`). On
  Windows, `npm run check:api` can fail because of line endings; see
  [apps/web_dashboard/README.md](apps/web_dashboard/README.md#known-issues-verified-on-windows-2026-11-29).
- Database changes need an Alembic revision in `services/api/migrations/versions/`. Name it the
  way the existing files are named (timestamp, then a sequence number). Ruff does not lint those
  files, so review them by hand.
- Configuration changes need an entry in `services/api/.env.example` and in the README's
  configuration reference.

## Changing the patient app

- Every user-visible string goes through `lib/l10n/strings.dart`. English is the source of
  truth. A new language table is a **draft** until a native speaker has reviewed it, and the
  language screen must say so.
- Do not add countdowns or timed pressure to activities.
- New on-device logic needs a test in `apps/patient_app/test`. Logic that decides what the
  person sees next (adaptation, comfort policy, fatigue) also needs a case in the parity tests if
  the server has an equivalent.

## Changing the dashboard

- Patient-facing copy must avoid the words listed in `src/test/banned-words.ts`; the flow tests
  check for them.
- Clinicians must only ever see confirmed review items. Do not widen that without a
  documented decision.

## Documentation

- Keep the root README accurate: when you change a setting, a script, a route or a test count,
  update the matching section in the same pull request.
- Documents in `docs/` describe decisions and validation results. Add a dated entry rather than
  rewriting history when a result changes.

## Reporting a security problem

There is no `SECURITY.md` yet. Do not open a public issue for a vulnerability that involves
patient data or account access; contact the repository owner privately first.

## Licence

The repository has no licence file yet. Contributions are accepted on the understanding that
they will be covered by whichever licence the owner adopts.
