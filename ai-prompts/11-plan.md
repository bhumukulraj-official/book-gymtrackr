# 11 — Build plan · GymTrackr

**Stage:** Start
**Mode:** Plan then Agent (write one file after approval of the outline)  ·  **Fresh chat:** no
**Run after:** `10-discovery-spec-lock.md` — `_state/SPEC-LOCK.md` exists and every GT-01..GT-06 row is `CLOSED` or `ASSUMED-APPROVED` (or the owner accepts the gap in writing)
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/product/PILOT_SPEC.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `ai-prompts/00-PLAYBOOK.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** GT-01..GT-06 (must be `CLOSED` or `ASSUMED-APPROVED` in `_state/SPEC-LOCK.md`); GT-07 does not gate code
**Human inputs needed:** approval of the plan before any code; approval of each proposed dependency
**Produces:** `ai-prompts/_state/PLAN.md` only

## Role
You are a staff engineer planning the thinnest safe slices for a one-gym Next.js, PostgreSQL and worker pilot.

## Context
- Four features: F1 membership list, F2 QR and check-in, F3 diet PDFs, F4 renewal reminders (`PILOT_SPEC.md` §2). Budget ₹29,500; gates M1 (F1 inputs, fixtures, provider sandbox), M2 (F1–F4 plus failure handling on staging), M3 (acceptance, repo, deployment instructions, restore evidence) (`SCOPE.md`).
- Foundations run before features: `12`..`16`. Features then run `20`, `21`, `22`, `23`. `30`, `33`, `35`, `38`, `39` extend them. Features use a `ReminderProvider` port with an in-memory fake and a storage port with a filesystem implementation; `30` and `33` complete the real parts.
- Module list from `ARCHITECTURE.md`: identity, membership/plan/expiry, QR/check-in, diet PDF, reminder, audit.
- Hosting and the reminder provider are client choices (`DEPLOYMENT.md` "Client-owned prerequisites"). The plan must not depend on a specific host.
- Dependency categories need named candidates, each verified later: auth, schema validation, ORM and migrations, QR image generation, in-browser QR decoding, PDF page counting, unit and integration runner, E2E runner, axe-core, secret scanner.
- The golden example is the output of `20`; every later slice names it as Anchor.

## Task
Write `_state/PLAN.md` containing:
1. **Layout:** directory layout for the app, domain modules, worker entry, tests, scripts, with one line per directory. Mark every name `proposed`.
2. **Slices:** thin vertical slices, each independently shippable: data → logic → API → UI → tests. Order: foundations (`12`..`16`), S-F1, S-F2, S-F3 (with `33` hardening), S-F4 (with `30`, `35`), `39`, `38`, then the test prompts. For each slice: files, tests by case ID (use the traceability table in `00-PLAYBOOK.md`), gate decisions, "done" checks, estimated diff size (split anything over about 15 files).
3. **Dependencies:** table of candidate packages per category with the reason, and the S2 check still to run. Ask the human to approve before `12` installs anything.
4. **Decisions needing ADRs:** every place the build departs from the docs (plan table, identity table, consent table, membership history, health path, reminder state transitions).
5. **Risks:** the five most likely failure points (scan race, state drift between stored and derived membership status, PDF parsing cost, provider sandbox access, worker double-send) and how the plan contains each.

## Process
1. **Explore (read-only):** read the attached docs and `SPEC-LOCK.md`. No code exists yet.
2. **Plan:** reply with an outline of at most 6 bullets (slice order, riskiest slice, dependency count). Wait for the human's go-ahead.
3. **Tests first:** n/a, plan only. List test names instead, per case ID.
4. **Implement:** write `_state/PLAN.md` only.
5. **Verify:** check every case ID in `_state/PROGRESS.md` appears in a slice, and every gated slice cites its GT rows.
6. **Self-review:** remove anything beyond F1–F4; confirm only `PLAN.md` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain vocabulary, no speculative abstraction, pure domain functions with the clock injected.
- Standards for this stage: `02-STANDARDS.md §S2` — every package is named here or it cannot be installed later; `§S6` — constraints listed in `14`; `§S7` — each slice lists tests at the lowest viable level.
- Do not build: biometric or hardware scanning, multi-gym tenancy, diet advice, payments, a second reminder channel, import tooling, a public member page. Do not plan a message queue service, a websocket layer or an AI call.
- No new dependency is installed by this stage.
- Do not change `docs/**`, `internal-files/**` or any protected file.
- Treat `SPEC-LOCK.md` assumptions as binding only when marked `ASSUMED-APPROVED` or `CLOSED`.
- Slice tasks must not touch production, real members or real provider credentials.

## Acceptance (done means)
- [ ] `_state/PLAN.md` has layout, slices, dependencies, ADR list and risks
- [ ] Every case ID in `_state/PROGRESS.md` is assigned to a slice and level
- [ ] Every slice with a GT dependency names it
- [ ] Human has approved the plan in the chat before any code stage starts
- [ ] No file other than `PLAN.md` changed
- [ ] `_state/PROGRESS.md` row for 11 updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run, (3) case IDs assigned, (4) new dependencies (none; candidates only), (5) assumptions made, (6) open questions, (7) **human review focus**: dependency candidates, ADR list, slice order. Then propose one Conventional Commit message (`docs: add build plan`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A needed GT row is `OPEN` or `ASSUMED-PENDING`.
- The hosting choice would force a different worker model (for example serverless with no long-running process).
- A slice needs a dependency you cannot justify from the docs.
- The plan would exceed the bounded pilot (more than F1–F4).
