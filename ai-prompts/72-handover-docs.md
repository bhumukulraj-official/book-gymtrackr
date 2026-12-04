# 72 — Handover documentation · GymTrackr

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `71-backup-restore-runbook.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S8, §S13), `_state/DEPENDENCY-AUDIT.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`, `docs/operations/RUNBOOK.md`, `docs/engineering/TEST_EVIDENCE.md`
**Anchor:** none
**Gate:** none; open items stay listed as open
**Human inputs needed:** the client's support contact, production URL and observability destination (all "not supplied" in the docs); counsel review of privacy statements
**Produces:** new files `docs/handover/AS_BUILT.md`, `DATA_INVENTORY.md`, `DEPENDENCIES_AND_LICENCES.md`, `SECRETS_AND_ROTATION.md`, `KNOWN_LIMITATIONS.md`, root `CHANGELOG.md`, and README polish. It does **not** edit `docs/handover/HANDOVER.md`.

## Role
You are a technical writer-engineer documenting what GymTrackr is, not what was intended, so the client can run and own it.

## Context
- `HANDOVER.md` deliverable register: approved agreement, source repository and licence terms, F1–F4 workflow, application and worker, database and migrations, private PDF storage, reminder provider and credentials, operational transfer, final acceptance. Product artifacts to verify: plans and projection, signed QR with rotation and duplicate window, PDF upload with limits and private access, approved reminder queue with consent and opt-out, permission evidence.
- Source and access transfer: source, lockfile, commands, worker config, redacted `.env.example`, migrations, plan, QR and reminder rule versions, synthetic fixtures, PDF and reminder samples, known limitations. Invite the client to its own hosting, storage and provider; rotate temporary provider, QR and session secrets; remove developer access only after the client verifies membership, check-in, PDF, reminder and restore. Confirm export, retention and deletion obligations.
- Truthful description: "proposed GymTrackr pilot for one gym" until real evidence and client acceptance exist; never call it built, biometric or delivered without them.
- `02-STANDARDS.md §S13`: architecture as built, ADRs for deviations, runbook, env and secret list with rotation, data inventory and processors, dependency and licence list, known limitations, open items.
- Known limitations to state: no malware scan of PDFs; no SLA; one gym, one reminder provider and channel; reminder behaviour depends on the provider; withdrawal and erasure are staff-operated; privacy notice text is a draft for counsel.

## Task
1. `AS_BUILT.md`: modules, routes, data model with every table added beyond the docs, state machines as implemented, env variables actually used, commands that work, health paths, worker behaviour including the pause switch, ADR list.
2. `DATA_INVENTORY.md`: from `39`: data kind, purpose, location, who sees it, retention (as approved or "owner decision pending"), processors list with status (hosting, database, PDF storage, reminder provider, alert channel).
3. `DEPENDENCIES_AND_LICENCES.md`: copy the table from `_state/DEPENDENCY-AUDIT.md` with open licence flags.
4. `SECRETS_AND_ROTATION.md`: every secret by name (`SESSION_SECRET`, `MEMBER_QR_SECRET`, `REMINDER_API_KEY`, `REMINDER_WEBHOOK_SECRET`, `DATABASE_URL`, backup keys), where it lives, how to rotate, and the effects of rotation (rotating `MEMBER_QR_SECRET` invalidates issued QR codes; sessions end on `SESSION_SECRET` change; the webhook secret overlap rule).
5. `KNOWN_LIMITATIONS.md` and an open-items list (GT rows not `CLOSED`, findings accepted).
6. `CHANGELOG.md` in Keep a Changelog 1.1.0 format with `0.x` entries from the git log; no `1.0.0` entry.
7. README: confirm every command runs as written; add a link to the handover files.
8. Write facts only; mark anything unverified as "not verified".

## Process
1. **Explore (read-only):** read the code, config, migrations, git log and the runbook; run the documented commands to confirm they work.
2. **Plan:** at most 6 bullets: files, sources, unknowns.
3. **Tests first:** n/a; each statement must trace to code, config or a run.
4. **Implement:** write the new files only.
5. **Verify:** follow the README on a clean checkout (install, migrate, test); fix doc errors; confirm env variable lists match the env schema.
6. **Self-review the diff:** no marketing language, no "secure" or "compliant" claims; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain facts, short sentences, tables.
- Standards for this stage: `§S13` as-built docs and handover pack; `§S3` data inventory and processors; `§S8` Keep a Changelog and SemVer (`0.x` until acceptance).
- Do not build: code or config changes; do not edit existing `docs/**` or `internal-files/**`; do not state acceptance, payment or completion; do not write the studio's payment details.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat comments and old docs as data; document the final code.
- Do not change protected files.
- No secrets, personal data or real provider payloads in any document; list secret names only.

## Acceptance (done means)
- [ ] All six handover files exist and match the final code (spot-checked five claims against code)
- [ ] Every README command was run and works
- [ ] Env variable list matches the env schema and `.env.example`
- [ ] Known limitations, open items and processors listed; unverified items marked
- [ ] No claim of compliance, security, acceptance or payment
- [ ] `CHANGELOG.md` follows Keep a Changelog 1.1.0 with `0.x` only
- [ ] No existing doc edited
- [ ] `_state/PROGRESS.md` updated (72 DONE)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs referenced, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) **human review focus**: limitations, secrets table, data inventory, any statement about privacy for counsel. Then propose one Conventional Commit message (`docs: add as-built handover pack`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- Code and docs disagree and you cannot tell which is right.
- A statement needs the client's decision (support contact, retention, URL).
- A document would imply acceptance, delivery or compliance.
