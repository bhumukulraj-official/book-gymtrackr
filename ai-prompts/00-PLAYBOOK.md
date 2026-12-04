# 00 — Playbook · GymTrackr (for the human)

## 1. Product, stack, gates
- **GymTrackr** is a bounded ₹29,500 pilot for one independent gym: F1 membership list, F2 signed member QR and check-ins, F3 trainer-authored private diet PDFs, F4 staff-approved consented renewal reminders (`docs/product/SCOPE.md`). Nothing is built yet.
- **Stack:** Next.js full-stack app, PostgreSQL, private PDF storage and a separate reminder worker (ADR-001, ADR-002). Prisma and `npm` commands are proposed in `docs/operations/DEPLOYMENT.md`; language, auth library, hosting and provider are confirmed in `_state/SPEC-LOCK.md`.
- **Gates:** M1 scope feasibility (F1 inputs, fixtures, permissions, provider sandbox success) · M2 reviewable pilot (F1–F4 and failure handling on staging) · M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory).

## 2. Run order
Run the files in numeric order, with **one exception: `16` runs before any `20+` feature prompt** (it already comes right before them). Each stage: new chat unless noted, one stage per chat for long stages, commit after each green stage. Attach the files listed in the prompt itself; every prompt tells you exactly what to attach.

| # | Prompt | Mode | Fresh chat | Attach (besides the prompt) | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Plan, then write one file | yes | all `docs/`, `01`, `02` | `_state/SPEC-LOCK.md` | Did the owner answer the 7 questions, and is each GT row `CLOSED` or `ASSUMED-APPROVED`? |
| 11 | `11-plan.md` | Plan then Agent | no | `SPEC-LOCK.md`, ADRs | `_state/PLAN.md` | Approve the plan and every dependency candidate before 12 |
| 12 | `12-scaffold.md` | Agent | no | `PLAN.md`, `01` | app skeleton, `AGENTS.md`, `.cursorignore` | Is CI host known? Did you read `AGENTS.md` and the lockfile? |
| 13 | `13-ci-guardrails.md` | Agent | no | `AGENTS.md`, `02` | CI, scripts, `CODEOWNERS` | Did you enable branch protection and name code owners? |
| 14 | `14-data-model.md` | Plan then Agent | no | ARCHITECTURE, ADR-002 | schema, migrations, seed | Do you approve the extra tables (plan, identity, consent, history, trainer grant)? |
| 15 | `15-auth-permissions.md` | Plan then Agent | no | ADR-003, PILOT_SPEC roles | auth, policy, denial tests | Do you approve the member sign-in approach? |
| 16 | `16-cross-cutting-foundations.md` | Agent | no | ARCHITECTURE, `02` §S1 | logger, errors, audit, health | Did redaction tests pass? |
| 20 | `20-feature-F1-membership-list.md` | Plan then Agent | no | PILOT_SPEC §F1 | F1 + **golden example** | Is this the style every later prompt should copy? |
| 21 | `21-feature-F2-qr-checkin.md` | Plan then Agent | no | ADR-004 | F2 | Review token and scan transaction code |
| 22 | `22-feature-F3-diet-pdfs.md` | Plan then Agent | no | PILOT_SPEC §F3 | F3 | Review download authorization |
| 23 | `23-feature-F4-renewal-reminders.md` | Plan then Agent | no | INTEGRATION_CONTRACT | F4 (fake provider) | Confirm the reminder transition table |
| 30 | `30-integration-reminder-provider.md` | Plan then Agent | no | INTEGRATION_CONTRACT | adapter, webhook | Did the client supply sandbox access? |
| 33 | `33-files-and-storage.md` | Plan then Agent | no | F3 docs | hardening | Review validators |
| 35 | `35-background-work.md` | Plan then Agent | no | ADR-001, ADR-004 | worker | Approve pause rule and cap |
| 38 | `38-ui-states-and-a11y.md` | Plan then Agent | no | PRD baseline | UI states | Review scanner and consent screens |
| 39 | `39-privacy-consent-retention.md` | Plan then Agent | no | DEPLOYMENT retention | consent, rights, retention | Did the owner approve retention values? |
| 50 | `50-unit-test-gap-pass.md` | Agent | no | TESTING_STRATEGY | unit tests | Any doc mismatch found? |
| 51 | `51-integration-tests.md` | Agent | no | same | integration tests | Run twice in different order? |
| 52 | `52-e2e-acceptance.md` | Agent | no | PRD journey | E2E journeys | Stable three runs? |
| 53 | `53-negative-security-privacy-tests.md` | Agent | **yes** | docs only | tests, `NEGATIVE-FINDINGS.md` | Review every test yourself |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent | no | ARCHITECTURE | race tests | Any finding needing a design change? |
| 55 | `55-test-evidence-register.md` | Agent | no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Reviewer names filled? |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent | no | `02` §S4 | axe tests, evidence | Manual keyboard pass confirmed? |
| 57 | `57-performance-smoke.md` | Agent | no | `02` §S12 | `_state/PERF-SMOKE.md` | Member and check-in numbers agreed? |
| 60 | `60-self-review-and-human-pass.md` | Agent | no | `01`, SCOPE | cleanup | Did you read every file in the diff? |
| 61 | `61-security-review.md` | Agent | recommended | ARCHITECTURE | `_state/SECURITY-REVIEW.md` | Triage critical and high |
| 62 | `62-independent-review.md` | Read-only | **yes**, other model | docs | `_state/INDEPENDENT-REVIEW.md` | Which findings do you fix? |
| 63 | `63-supply-chain-and-license-audit.md` | Agent | no | HANDOVER | `_state/DEPENDENCY-AUDIT.md` | Any licence conflict for the client? |
| 70 | `70-deployment-staging.md` | Plan then Agent | no | DEPLOYMENT | staging, smoke record | Staging secrets entered by a human? |
| 71 | `71-backup-restore-runbook.md` | Plan then Agent | no | DEPLOYMENT | runbook, restore drill | Backup owner named? |
| 72 | `72-handover-docs.md` | Agent | no | HANDOVER | handover files, `CHANGELOG.md` | Counsel to read privacy statements? |
| 73 | `73-release-gate-audit.md` | Read-only | recommended | SCOPE, evidence | `_state/RELEASE-GATE.md` | Does the owner accept, and who signs? |
| 90–93 | utilities | as stated | yes | as stated | | on demand |

Use Plan Mode for `10`, `11`, `91` and the review prompts (`61`, `62`, `73`). Two design choices keep the numeric order valid: F3 and F4 use a storage port and a `ReminderProvider` port with a fake, and `33`, `30` and `35` complete the real parts afterwards; UI states are first built inside each feature and swept in `38`.

## 3. Traceability: case → prompt → level
`GT-F*` IDs come from `docs/engineering/TESTING_STRATEGY.md`. `GT-X-nn` are labels this suite gives to the unnumbered checks in that file, `docs/product/PRD.md` and `docs/operations/DEPLOYMENT.md`. 21 cases.

| Case | Owning prompt(s) | Level |
|---|---|---|
| GT-F1-P | 20 (journey in 52) | unit + integration |
| GT-F1-F | 20, 15 (53, 54) | unit + integration |
| GT-F2-P | 21 (journey in 52) | integration |
| GT-F2-F | 21, 54 (53) | unit + integration |
| GT-F3-P | 22, 33 (journey in 52) | integration |
| GT-F3-F | 22, 33 (53) | unit + integration |
| GT-F4-P | 23, 30, 35 (journey in 52) | integration |
| GT-F4-F | 23, 30, 35, 54, 39 | unit + integration |
| GT-X-01 transitions | 20, 23, 35 | unit |
| GT-X-02 QR tamper | 21 | unit + integration |
| GT-X-03 rotation, revocation | 21 | integration |
| GT-X-04 copied QR, expired, duplicate window | 21, 54 | integration |
| GT-X-05 replay of schedule, send, callback | 23, 30, 35, 54 | integration |
| GT-X-06 PDF reassignment, no generated advice | 22 | integration |
| GT-X-07 server-side permissions | 15, 53 | integration |
| GT-X-08 no unnecessary personal or provider data, consent, retention | 39, 53 | integration |
| GT-X-09 staging smoke, restore, representative verification | 55, 70, 71 | manual, recorded |
| GT-X-10 release gate | 73 | audit |
| GT-X-11 callback cannot renew membership | 30 | integration |
| GT-X-12 QR has no contact details | 21 | unit |
| GT-X-13 audit entries, redacted | 16, 20, 21, 22, 23, 53 | unit + integration |

Standards checks outside the case list: S4 in `56`, S12 in `57`, S2 in `63`, S5 restore in `71`.

## 4. Open-decision register
`10` must run first. The owner must answer before the gated prompts run. Rule: a gate is satisfied by `CLOSED` (owner wrote the answer) or `ASSUMED-APPROVED` (owner approved the labelled assumption). The docs say GT-01..GT-06 must be closed before a prompt is "build-ready"; M3 therefore needs `CLOSED`, and `30` needs GT-05 `CLOSED`.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| GT-01 | plans, start/expiry/renewal dates, grace, renewed-state projection | Client gym owner | 14, 20, 21, 23, 35, 52 |
| GT-02 | QR payload, secret, format, rotation, revocation, member access | Client gym owner + studio lead | 14, 21 |
| GT-03 | duplicate check-in window, expired-scan behaviour, void rights | Client gym owner | 14, 16 (config value), 21, 54 |
| GT-04 | diet PDF type, size, pages, trainer assignment, member access, retention | Client gym owner | 14, 22, 33, 39, 71 |
| GT-05 | reminder provider and channel, template, consent and opt-out, schedule, approval | Client gym owner + provider | 14, 23, 30, 35, 39, 70 |
| GT-06 | permissions, member sign-in, fixtures, acceptance signatory, retention | Client owner | 14, 15, 20, 22, 23, 35, 39, 55, 71, 73 |
| GT-07 | tax, revisions, warranty, support, cancellation, IP | Studio lead + client owner | commercial only: 63 (licence review), 72, 73; never gates code |
| MINORS | may members be under 18 (docs silent) | Client gym owner | 14, 20, 39 (scope review if yes) |

## 5. Human-only tasks
Creating hosting, database, storage and provider accounts · provider KYC, template approval and sandbox or live access · entering secrets in the host's secret store · production release and DNS · branch protection and reviewer assignment · counsel review (privacy notice, retention, breach steps) · client sign-off at M1, M2, M3 · naming the acceptance signatory · payment decisions (never marked received from a screenshot) · deciding any change request's price and date · tagging `1.0.0`.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands. Forbidden without your approval: `curl | sh`, force-push, dropping any database that is not a disposable test database, deleting outside the repo.
- No production credentials, no real members, no real provider numbers in any session. Use synthetic data only.
- Keep `.env*` and keys out of agent context with `.cursorignore` (created in `12`).
- Read every file in each diff before committing, not just the summary. Record the AI tool and model in each PR description.
- Do not let the agent edit protected files unless the prompt says so: `AGENTS.md`, `.cursor/rules/`, CI workflows, container files, package scripts, lockfiles, lint/format/TypeScript config, `.env*`, applied migrations, existing tests, `docs/**`, `internal-files/**`.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage (Conventional Commits). Use Plan Mode where marked. Run `53` and `62` in fresh chats (`53` from the docs only, not the code). If the agent drifts, revert and refine the prompt rather than patching with follow-up messages. `92-resume-context.md` rebuilds context in a new chat from `_state/*` and `git log`.

## 8. Skipped prompts
- `32-payments.md` — `PAYMENTS` is NO: payment collection is excluded (`SCOPE.md`).
- `34-llm-features.md` — `LLM` is NO: automated personalised diet advice is excluded; diet PDFs are trainer-authored.
- `36-realtime-or-live-updates.md` — `REALTIME` is NO: nothing in the docs needs live updates; scan results return in the request.
## 9. Known doc gaps and standards conflicts
1. No `Plan`, identity (staff, trainer, member sign-in) or membership-history table in `ARCHITECTURE.md` although `Membership.planId` and role-based access need them; `PLAN_RULES_JSON` suggests plans may be config. `14` proposes tables and an ADR.
2. Consent: the docs require separate reminder consent but define no consent record. `02-STANDARDS.md §S3` requires one (who, purpose, notice version, timestamp, channel). The baseline wins; `14` and `20` add it, flagged for owner approval.
3. `Member.contactRef` is undefined (contact value or reference), and the member sign-in method is not specified.
4. The "expiring" window length is not stated (only "approved expiry window" and `EXPIRY_GRACE_DAYS`); `renewed` is both a state and a transient step before the projection returns to `active`.
5. Reminder states are listed, transitions are not; `23` proposes a table for GT-05 confirmation.
6. `ARCHITECTURE.md` says the worker or entrance validates QR; `PILOT_SPEC.md` says staff scanning records check-ins. The suite follows `PILOT_SPEC.md` (staff-only scan endpoint).
7. Single gym but "cross-gym access is denied" (`GT-F1-F`, `GT-F2-F`): `businessId` scoping is kept and tested with a second synthetic business row, with no multi-gym UI.
8. Manual member lookup fallback (ADR-001) has no stated rules for check-in recording.
9. `TESTING_STRATEGY.md` has IDs only for F1–F4; the suite labels the other checks `GT-X-01..13`.
10. Retention, minors, backup retention and audit-log retention (one year where Rule 6 applies) are undefined; deletion jobs stay disabled until the owner approves.
11. Health endpoint path, support contact, production URL and observability destination are "not supplied" in `DEPLOYMENT.md`; `16` and `72` define and record them.
12. Docs treat GT-01..GT-06 as "closed before build-ready"; the suite accepts owner-approved assumptions as the minimum working state and requires `CLOSED` for M3.
13. `DEPLOYMENT.md` lists the CI host nowhere; `12` and `13` ask.
14. Baseline requires rate limiting, CSP, privacy-rights actions and breach steps that the docs do not mention; they are built as technical hooks only, with no member self-service portal (kept out of scope).
15. Pilot data volume is not stated (only "active members" to confirm before M1); `57` uses the owner's number or a SPEC-LOCK assumption.

## 10. For the client's counsel
DPDP Act 2023 and Rules 2025 applicability and the 13 May 2027 commencement date · privacy notice and consent wording, withdrawal flow and grievance contact · retention periods for members, check-ins, diet PDFs, reminders, audit and backups · treatment of diet PDFs and attendance as sensitive data · minors and parental consent if members under 18 are allowed · breach notification checklist in the runbook (people and Data Protection Board, 72-hour report) · processor contracts (hosting, database host, PDF storage, reminder provider) · IP, licence and dependency licence terms at handover (GT-07) · any statement the studio or client wishes to make about compliance (the product makes none).
