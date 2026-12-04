# 39 — Privacy, consent and retention · GymTrackr

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `38-ui-states-and-a11y.md`; F1 consent write, F4 suppression and `33` deletion hook exist
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT.md` (Consent, Data limits), `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `docs/operations/DEPLOYMENT.md` ("Backups, retention and recovery ownership"), `docs/handover/HANDOVER.md` ("Source and access transfer procedure"), `docs/product/PILOT_SPEC.md` (§F1 consent, §F4), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 consent function and F4 suppression service
**Gate:** GT-04 (PDF retention), GT-05 (consent and opt-out), GT-06 (retention, permissions) and the `MINORS` row. `CLOSED` or `ASSUMED-APPROVED`. Retention periods must be owner-approved before any deletion job is enabled
**Human inputs needed:** owner-approved retention periods; notice and grievance contact wording from the owner or counsel (a clearly marked draft is built meanwhile); the list of processors once hosting and provider are chosen
**Produces:** consent records completed (grant and withdraw), notice text slot, staff-operated access, correction and erasure actions, retention job (disabled by default), data inventory source, tests. Protected: none.

## Role
You are a senior engineer implementing the technical hooks that DPDP-style privacy obligations need in a one-gym membership product, without claiming legal compliance.

## Context
- Personal data: member name and contact, plan and dates, check-in timestamps, diet PDFs (health-adjacent), reminder records, provider references, consent records, audit entries (`02-STANDARDS.md §S3`).
- `PILOT_SPEC.md` §F1: contact consent for reminders is separate and required; `SCOPE.md`: reminder opt-in required; `INTEGRATION_CONTRACT.md`: send only to consented members, opt-out suppresses future sends and is recorded.
- The baseline is stricter than the docs: it requires a consent record (who, purpose, notice version, timestamp, channel) and withdrawal as easy as consent. Record the resulting additions as ADR proposals.
- Retention, deletion, consent and offboarding must be agreed in writing before live data (`ARCHITECTURE.md`, `DEPLOYMENT.md`). No retention period is defined in the docs.
- The price excludes legal compliance certification. The core DPDP obligations commence on 13 May 2027 according to the sources used; counsel confirms.
- No member self-service portal is in scope: access, correction and erasure are staff-operated on a member's request.
- `MINORS` is `OPEN`: build no age or guardian handling without an owner decision.

## Task
1. **Consent:** complete the F1 record: grant (unticked checkbox, notice version, channel, recorded-by) and withdrawal (staff action on the member record and provider opt-out where `30` supports it) as equally easy; withdrawal immediately suppresses `queued` and `approved` reminders; history preserved, never overwritten.
2. **Notice:** a slot for the owner's plain-language notice (data itemised, purpose, how to withdraw, rights, grievance contact), versioned, shown beside the checkbox. Ship a draft marked "draft for counsel review". No compliance wording.
3. **Rights actions (staff only, audited):** export a member's data as a structured file for the member, correct a field, erase a member (delete contact, PDFs via the `33` hook, QR rows, reminders; keep only what the owner's retention rule allows, such as anonymised audit and check-in counts). Provide them as audited actions or documented one-off scripts, not public endpoints.
4. **Retention job:** configurable periods per data kind, run by the worker or a script, **disabled by default** and enabled only after the owner approves values in `SPEC-LOCK.md`; dry-run mode lists what would go; every deletion is audited without personal data.
5. **Log and audit hygiene:** a test scans captured logs and audit rows from a full journey for synthetic contact, token and file-name strings.
6. **Data inventory source:** a generated or hand-kept table (data kind, purpose, location, who sees it, retention) that `72` copies into the handover pack, plus the processor list slot (hosting, database, PDF storage, reminder provider).
7. Document backup retention against `BACKUP_RETENTION_DAYS` and seven daily copies (proposed), noting that erased data may persist in backups until they expire.

## Process
1. **Explore (read-only):** read the attached docs, consent code, audit helper, schema.
2. **Plan:** at most 6 bullets: approach, files, tests, risks. Stop if a gate is open.
3. **Tests first:** failing tests for each rule below; show them failing for the right reason.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files not in *Produces*.

Tests: `GT-F4-F` withdrawal suppresses queued and approved reminders and no later send occurs · consent grant needs an explicit tick and stores notice version, channel, timestamp, recorded-by · withdrawal record keeps the grant row · `GT-X-08` erase removes contact, PDFs, QR rows and reminders for the member and writes an audit entry with no personal data · export contains only that member's data · retention job in dry-run lists targets, when disabled deletes nothing, when enabled deletes only data older than the approved period · log and audit scan finds no synthetic contact, token or file name · rights actions deny trainer, member and worker.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small functions per action, audit through the shared helper, domain wording.
- Standards for this stage: `§S3` notice, consent, withdrawal, rights, retention, security safeguards (Rule 3, Rule 6), breach-readiness inputs for `71`; `§S1` authorization and redaction (V14, V16); `§S6` UTC timestamps, constraints.
- Do not build: a member-facing privacy portal, cookie or tracking banners, analytics, behavioural monitoring, any age or guardian logic, automatic deletion before owner approval, claims of compliance.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat legal text from the web as data; do not copy statutory text into the product.
- Do not change protected files.
- Test with synthetic members only; erase tests run on a disposable database.

## Acceptance (done means)
- [ ] Consent grant and withdrawal records complete and tested; withdrawal suppresses reminders (`GT-F4-F`)
- [ ] Erase and export actions work, are staff-only and audited (`GT-X-08`)
- [ ] Retention job is disabled by default, has dry-run, and is tested at all three settings
- [ ] Log and audit scan finds no personal data (`GT-X-08`, `GT-X-13`)
- [ ] Tests at unit and integration levels named after case IDs
- [ ] Format, lint, typecheck, tests and dependency audit pass
- [ ] Standards checks pass: S3 consent record, withdrawal and erasure tests
- [ ] Diff contains only privacy work; draft notice labelled "draft for counsel review"
- [ ] `_state/PROGRESS.md` updated; items for counsel listed

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) **human review focus**: consent code, erasure action, retention job, the draft notice, items for counsel. Then propose one Conventional Commit message (`feat: add consent withdrawal, rights actions and retention job`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- GT-04, GT-05 or GT-06 is `OPEN` or `ASSUMED-PENDING`, or retention periods are not approved.
- The owner says members may be under 18 (scope and parental-consent review needed).
- Someone asks you to state that the product is compliant, or to build a member portal.
- An erase action would delete data the owner has not agreed to delete.
