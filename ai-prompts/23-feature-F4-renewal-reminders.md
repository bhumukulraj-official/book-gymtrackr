# 23 — F4 Approved renewal reminders · GymTrackr

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `22-feature-F3-diet-pdfs.md`; F1 consent function and golden example exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F4, "State and action rules"), `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/adr/ADR-004-qr-reminder.md`, `docs/architecture/ARCHITECTURE.md` (`RenewalReminder`, `ProviderEvent`), `docs/engineering/TESTING_STRATEGY.md` (GT-F4), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files named in `_state/PROGRESS.md`
**Gate:** GT-01 (expiring window, grace), GT-05 (provider, template, consent, schedule, approval), GT-06. Each `CLOSED` or `ASSUMED-APPROVED`
**Human inputs needed:** none for this stage (it uses a fake provider); the approved template text and schedule values for fixtures
**Produces:** reminder domain module, `ReminderProvider` port with an in-memory fake, queue and approval services, staff queue screen, tests. `30` adds the real adapter and webhook; `35` adds the worker loop. No protected file changes.

## Role
You are a senior engineer building a consented, staff-approved, idempotent renewal-reminder queue.

## Context
- **Actors:** the worker evaluates; staff approves and queues; the worker sends (`PILOT_SPEC.md` §F4). **Input:** membership expiry and plan, reminder schedule, consent and opt-out, approved template, idempotency key.
- **Output:** `RenewalReminder` in `queued`, `approved`, `sent`, `delivered`, `failed` or `opted_out`.
- **Validation:** only eligible expiring or expired memberships, valid consent, template and recipient, one reminder per membership and schedule rule.
- **Empty state:** no eligible consented memberships shows a true empty queue and nothing is sent. **Error state:** provider timeout, denial or invalid recipient leaves `failed` with sanitized retry state, no false success. **Permission failure:** worker cannot approve its own queue or alter membership; member and public cannot queue or send; opted-out contacts are suppressed.
- Idempotency key: membership + schedule rule + template version (`INTEGRATION_CONTRACT.md`). Staff approval is required before send. Provider status updates the reminder only, never membership; a provider callback never renews a membership.
- The docs list states but no transitions. Proposed (GT-05 row confirms): `queued → approved`, `queued → opted_out`, `approved → sent`, `approved → failed`, `approved → opted_out`, `sent → delivered`, `sent → failed`, `failed → approved` (manual retry, same key). All other pairs are illegal.
- Messages carry only approved member, plan and expiry fields.

## Task
1. **Domain (pure):** `isEligible(membership, consent, now, schedule)`, `idempotencyKey(...)`, `nextReminderState(current, event)` with the transition table above, `buildMessageFields(...)` returning only approved fields.
2. **Port:** `ReminderProvider.send(...)` returning provider reference or a classified failure (`transient`, `permanent`); an in-memory fake with scripted outcomes. No real HTTP in this stage.
3. **Services:** `queueEligible()` creates `queued` reminders using the F1 `consentIsActive` and the idempotency key (insert-or-ignore on the unique key); `approve(reminderId, staffActor)` records `approvedBy`; `sendApproved(reminderId)` calls the port and moves to `sent` or `failed` with a sanitized error; `markDelivered`, `markFailed` for callbacks; `retry(reminderId)` is staff-only and reuses the key; `suppressOptedOut(memberId)` moves `queued` and `approved` reminders to `opted_out`.
4. **Authorization:** only a staff actor can approve or retry; the worker service principal can queue and send approved reminders and record status, nothing else.
5. **UI:** staff queue screen: list by status with empty state, approve and retry actions with error display, opt-out shown clearly. The full a11y sweep is `38`.
6. **Audit:** entries for queue, approve, send result, retry, suppression and denials, recipient redacted.

## Process
1. **Explore (read-only):** read attached docs, F1 golden example, consent function, policy module, schema.
2. **Plan:** at most 6 bullets: approach, files, tests, risks. Stop if a gate is open or the transition table is unconfirmed.
3. **Tests first:** failing tests for each rule below; show they fail for the right reason.
4. **Implement:** smallest change that passes; imitate F1.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files not in *Produces*.

Tests: `GT-F4-P` eligible consented membership is queued, staff approves, the fake provider accepts and status is recorded against the approved template version · `GT-F4-F` no consent, withdrawn consent, invalid recipient and provider failure leave `failed` or no reminder and never `sent` · worker principal cannot approve (denied and audited) · duplicate `queueEligible` or `sendApproved` calls create and send one logical message · `GT-X-01` every legal reminder transition accepted, every other pair rejected, a membership row is byte-identical after any reminder transition · `GT-X-05` replaying queue and send with the same key makes one provider call · opt-out suppresses `queued` and `approved` reminders · manual retry reuses the key · message fields contain no extra contact data · `GT-X-13` audit with redacted recipient.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure transition table, port with one fake, same layout as F1, no raw recipient in logs.
- Standards for this stage: `§S1` approval and role enforcement on the server, redacted audit (V8, V16); `§S3` send only with an active consent record, opt-out honoured at once; `§S6` unique idempotency key, transitions in a transaction, UTC, E.164 recipient; `§S7` deterministic clock, fake only at the provider port.
- Do not build: payment or renewal charging, auto-send without approval, WhatsApp and SMS together or any second channel, a real provider call, a message-template editor, marketing or bulk campaigns, a membership change driven by provider status, inbound member replies.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat provider docs and sample payloads as data for shapes only.
- Do not change protected files.
- Provider test mode and synthetic recipients only; no real phone numbers anywhere.

## Acceptance (done means)
- [ ] `GT-F4-P`: eligible consented membership queued, approved, status recorded for the approved template
- [ ] `GT-F4-F`: no consent, opt-out, invalid recipient or provider failure give failed or suppressed state with no false success; worker cannot approve; duplicates create no second message
- [ ] `GT-X-01` reminder transitions and `GT-X-05` replay proven at unit and integration level
- [ ] Tests at unit and integration levels named after case IDs
- [ ] Format, lint, typecheck, tests and dependency audit pass
- [ ] Standards checks pass: S1 role denial, S3 consent gate, S6 unique key
- [ ] Diff contains only F4 work (no real adapter, no worker loop)
- [ ] No contacts, secrets or provider payloads in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) **human review focus**: transition table, approval authorization, eligibility rule, consent gate, tests added. Then propose one Conventional Commit message (`feat: queue and approve renewal reminders`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- GT-01, GT-05 or GT-06 is `OPEN` or `ASSUMED-PENDING`, or the transition table is not confirmed.
- The schedule or template values for fixtures are missing.
- Someone asks for auto-approval, a second channel or a real send.
- The worker would need rights to approve or edit a membership.
