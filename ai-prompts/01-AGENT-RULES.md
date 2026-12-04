# AGENT RULES — GymTrackr

Save this file into the built app as `AGENTS.md` at the repo root during `12-scaffold.md` (add `.cursor/rules/` only if the team uses Cursor). These rules are always on. Long-form standards: `ai-prompts/02-STANDARDS.md`.

## Product
GymTrackr is a bounded pilot web app for **one independent gym**: F1 membership list, F2 signed member QR and check-ins, F3 trainer-authored diet PDFs (private, member-scoped), F4 staff-approved, consented renewal reminders. Budget ₹29,500, gates M1–M3 (`docs/product/SCOPE.md`). Nothing is built yet; the docs are the spec.

## Stack
Next.js full-stack app with server-side domain modules (ADR-001), PostgreSQL (ADR-002), private PDF storage, a bounded reminder worker run as its own process. Prisma and `npm` commands are *proposed* in `docs/operations/DEPLOYMENT.md`. Language, auth library, hosting, PDF storage backend and reminder provider are confirmed in `ai-prompts/_state/SPEC-LOCK.md`. Never hard-code library versions from memory; look up current stable or LTS at scaffold time and pin.

## Doc map
| Need | Read |
|---|---|
| Features F1–F4, roles, states, open decisions GT-01..GT-07 | `docs/product/PILOT_SPEC.md` |
| Scope fence, exclusions, gates | `docs/product/SCOPE.md`, `docs/product/PRD.md` |
| Modules, data model, invariants, security model | `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*` |
| Reminder provider rules | `docs/architecture/INTEGRATION_CONTRACT.md` |
| Acceptance cases, evidence, release gate | `docs/engineering/TESTING_STRATEGY.md` |
| Env names, deploy order, backups, incidents | `docs/operations/DEPLOYMENT.md` |
| Handover deliverables | `docs/handover/HANDOVER.md` |
| Decisions, plan, progress | `ai-prompts/_state/SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md` |

## Commands
Found in config, never invented. `[FILL AFTER 12-scaffold]`
- Install: `npm ci` (proposed) · Dev: `[FILL]` · Build: `npm run build` (proposed) · Start: `npm run start` (proposed) · Worker: `npm run worker` (proposed)
- Format: `[FILL]` · Lint: `[FILL]` · Typecheck: `[FILL]` · Unit: `[FILL]` · Integration: `[FILL]` · E2E: `[FILL]` · Audit: `[FILL]`
- Migrate: `[FILL]` (proposed `npx prisma migrate deploy` for deploy)

## Style and voice
- Mirror the nearest code: same file, same module, then `ai-prompts/20-feature-F1-membership-list.md`'s result (the golden example), then framework idiom. Local examples beat generic habits.
- Use the gym's vocabulary: `member`, `membership`, `plan`, `renewal`, `qr`, `checkIn`, `scan`, `dietDocument`, `reminder`, `providerEvent`, `auditEntry`. Avoid `data`, `item`, `manager`, `helper`, `utils`, `handleStuff`.
- Small functions, plain functions and plain data. No class hierarchy, factory, builder or DI framework unless the framework forces it. Domain rules (membership projection, scan decision, reminder eligibility, state transitions) are pure functions that take the clock as an argument. Route handlers and pages stay thin.
- No abstraction for a single use. Tolerate small duplication until the third occurrence. The one deliberate seam is the `ReminderProvider` port (real adapter plus a fake) because tests need it.
- Handle errors where something can fail and you can act. No blanket try/catch, no catch-and-ignore. Messages are short and match existing wording.
- Real types for real constraints. No `any`, casts or non-null assertions without a one-line reason.

## Comments
Only the non-obvious why, with the doc reference: `// GT-03: duplicate scan must not create a second valid check-in`. No docstring per function, banners, commented-out code, emojis, "This function…", or TODO without an issue ID or owner. No mention of AI in code or comments. Match neighbouring comment density.

## Change discipline
- Small diffs, one concern per commit, no drive-by refactors or reformatting.
- No new dependency unless `_state/PLAN.md` names it. Verify first (`02-STANDARDS.md §S2`): registry name, age, maintainer, licence, audit. Ask before adding.
- Conventional Commits 1.0.0 (`02-STANDARDS.md §S8`). Imperative subject, body explains why.
- Synthetic members, QR secrets, PDFs and provider payloads only. Never real member data or real provider payloads in code, fixtures or logs.

## Tests
- Names state behaviour and embed the case ID: `GT-F2-F rejects a duplicate scan inside the window without a second valid check-in`.
- Arrange, act, assert; one idea per test; small fixture builders. Real PostgreSQL for integration. Fakes only for the reminder provider HTTP boundary, clock, randomness and IDs.
- Never skip, `only`, `xfail`, delete or loosen a test. If a test looks wrong, stop and explain. No hard-coded expected values lifted from the implementation, no snapshot-everything, no mocking the unit under test, no swallowed exceptions.

## Do not build
Biometric or hardware check-in · multi-gym tenancy UI, switching or admin (single gym; `businessId` scoping stays) · automated or personalised diet advice, nutrition or medical content, any AI model call · payment collection, prices, invoices, checkout · reminder channels other than the single approved provider · native mobile apps · data migration or import tools · 24/7 support tooling or SLAs · custom hardware · public member lookup or any anonymous page beyond sign-in · member editing of membership · QR payloads carrying contact details · reminders without recorded opt-in · provider callbacks that change a `Membership` · scraping, fabricated provider responses, fake paid transactions or undocumented connectors · penetration-test or compliance-certification claims.

## Non-negotiables
- Server checks identity, role, `businessId` and ownership on every request and mutation. UI hiding is not access control.
- QR: signed, unguessable, scoped to gym and member, only the hash stored, rotatable and revocable, no contact data inside. Constant-time comparison.
- Diet PDFs: private, random `fileKey`, streamed after a fresh authorization check, trainer-authored, never generated.
- Reminders: eligible, consented, template-pinned, staff-approved before send, idempotent by membership + schedule rule + template version, no false `sent` or `delivered`. The worker cannot approve its own queue or alter a membership.
- Open decisions GT-01..GT-06 are gates, not blanks. If `_state/SPEC-LOCK.md` has no `CLOSED` or owner-approved assumption for a decision your stage needs, stop and ask.
- Logs and audit never hold contact details, QR payloads, token hashes, secrets, PDF names or provider payloads. Provider test mode and synthetic data until the owner approves production.
- Never claim legal or security compliance in code, docs or PR text.

## Protected files
Edit only when the current prompt's *Produces* line says so: `AGENTS.md`, `.cursor/rules/`, `.cursorignore`, CI workflows and `.github/`, container files, package scripts (`postinstall`, `prepare`, `prebuild`), lockfiles outside an approved dependency change, lint/format/TypeScript config, `.env*` (only `.env.example`), applied migrations, existing tests (add only), `docs/**` and `internal-files/**` (never during build prompts).

## Verification report (end of every stage)
(1) files changed, (2) exact commands run with results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions, (6) open questions, (7) human review focus: security-critical files, tests added or changed, protected files touched. Then one Conventional Commit message and a PR description (summary, case IDs, test plan, security and privacy impact, AI tool and model used).

## Escalate, do not guess
Ambiguity, an unclosed GT decision, a doc contradiction, missing credentials or sandbox, any step needing production, real members, real money or real provider credentials, any move outside scope: stop and ask.
