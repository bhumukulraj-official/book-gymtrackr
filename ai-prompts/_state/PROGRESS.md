# PROGRESS — GymTrackr build ledger

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Cases: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md` (once `55` has created it).

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock.md | Start | NOT STARTED | | |
| 11-plan.md | Start | NOT STARTED | | |
| 12-scaffold.md | Start | NOT STARTED | | |
| 13-ci-guardrails.md | Start | NOT STARTED | | |
| 14-data-model.md | Start | NOT STARTED | | |
| 15-auth-permissions.md | Start | NOT STARTED | | |
| 16-cross-cutting-foundations.md | Start | NOT STARTED | | runs before any 20+ prompt |
| 20-feature-F1-membership-list.md | Build | NOT STARTED | | golden example |
| 21-feature-F2-qr-checkin.md | Build | NOT STARTED | | |
| 22-feature-F3-diet-pdfs.md | Build | NOT STARTED | | |
| 23-feature-F4-renewal-reminders.md | Build | NOT STARTED | | |
| 30-integration-reminder-provider.md | Build | NOT STARTED | | |
| 33-files-and-storage.md | Build | NOT STARTED | | |
| 35-background-work.md | Build | NOT STARTED | | |
| 38-ui-states-and-a11y.md | Build | NOT STARTED | | |
| 39-privacy-consent-retention.md | Build | NOT STARTED | | |
| 50-unit-test-gap-pass.md | Test | NOT STARTED | | |
| 51-integration-tests.md | Test | NOT STARTED | | |
| 52-e2e-acceptance.md | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests.md | Test | NOT STARTED | | fresh chat |
| 54-concurrency-idempotency-resilience.md | Test | NOT STARTED | | |
| 55-test-evidence-register.md | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks.md | Test | NOT STARTED | | |
| 57-performance-smoke.md | Test | NOT STARTED | | |
| 60-self-review-and-human-pass.md | Review | NOT STARTED | | |
| 61-security-review.md | Review | NOT STARTED | | |
| 62-independent-review.md | Review | NOT STARTED | | fresh chat |
| 63-supply-chain-and-license-audit.md | Review | NOT STARTED | | |
| 70-deployment-staging.md | Ship | NOT STARTED | | |
| 71-backup-restore-runbook.md | Ship | NOT STARTED | | |
| 72-handover-docs.md | Ship | NOT STARTED | | |
| 73-release-gate-audit.md | Ship | NOT STARTED | | |
| 90-bugfix.md | Utility | n/a | | on demand |
| 91-change-request.md | Utility | n/a | | on demand |
| 92-resume-context.md | Utility | n/a | | on demand |
| 93-dependency-update.md | Utility | n/a | | on demand |

Skipped by design: 32-payments, 34-llm-features, 36-realtime-or-live-updates (see `00-PLAYBOOK.md`).

## Acceptance cases

`GT-F*` IDs come from `docs/engineering/TESTING_STRATEGY.md`. `GT-X-nn` are labels this suite gives to the unnumbered checks in that file and in `docs/product/PRD.md`, `docs/operations/DEPLOYMENT.md`.

| Case | What it proves | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| GT-F1-P | Valid member/plan/start/expiry/status; correct active/expiring/expired projection | 20 | unit + integration; journey in 52 | NOT RUN |
| GT-F1-F | Invalid dates/plan/duplicate leave list unchanged; trainer/member/anonymous/cross-gym denied | 20, 15 | unit + integration; 53 | NOT RUN |
| GT-F2-P | Signed QR issued/rotated; valid scan records one check-in with validity and timestamp | 21 | integration; journey in 52 | NOT RUN |
| GT-F2-F | Invalid/expired/revoked QR, expired membership, duplicate scan: no extra valid check-in; member cannot scan; cross-gym denied | 21, 54 | unit + integration; 53 | NOT RUN |
| GT-F3-P | Authorized upload of a valid PDF; member reads only own assigned document | 22, 33 | integration; journey in 52 | NOT RUN |
| GT-F3-F | Invalid/oversize/corrupt PDF leaves prior documents unchanged; member/trainer/anonymous denied | 22, 33 | unit + integration; 53 | NOT RUN |
| GT-F4-P | Eligible consented membership queued, approved, provider status recorded for approved template | 23, 30, 35 | integration; journey in 52 | NOT RUN |
| GT-F4-F | No consent/opt-out/invalid recipient/provider failure: failed or suppressed, no false success; worker cannot approve; no duplicate message | 23, 30, 35, 54 | unit + integration | NOT RUN |
| GT-X-01 | Every transition in `PILOT_SPEC.md` "State and action rules" incl. grace, renewal, reminder independence | 20, 23 | unit (property-based if available) | NOT RUN |
| GT-X-02 | QR tampering rejected | 21 | unit + integration | NOT RUN |
| GT-X-03 | QR rotation and revocation | 21 | integration | NOT RUN |
| GT-X-04 | Copied QR, expired membership, duplicate scan windows | 21, 54 | integration | NOT RUN |
| GT-X-05 | Reminder schedule/send replay and provider callback replay: one logical message, opt-out suppression | 23, 30, 35, 54 | integration | NOT RUN |
| GT-X-06 | PDF access after reassignment/expiry under GT-04; no generated diet advice | 22 | integration | NOT RUN |
| GT-X-07 | Staff/trainer/member/worker permissions enforced server-side; member sees only own QR/PDF/status; anonymous denied | 15, 53 | integration | NOT RUN |
| GT-X-08 | PDFs, QR payloads, logs, reminders exclude unnecessary personal/provider data; retention and consent verified | 39, 53 | integration | NOT RUN |
| GT-X-09 | Staging smoke, backup restore and one representative membership/QR/check-in/PDF/reminder verification recorded before M3 | 55, 70, 71 | manual + recorded run | NOT RUN |
| GT-X-10 | Release gate: no unresolved critical/high security, cross-member access, attendance-integrity, duplicate-message or data-loss defect | 73 | audit | NOT RUN |
| GT-X-11 | A provider callback cannot renew or alter a membership | 30 | integration | NOT RUN |
| GT-X-12 | QR payload exposes no contact details | 21 | unit | NOT RUN |
| GT-X-13 | `AuditEntry` written for membership, QR, check-in, PDF, reminder and denied attempts, contacts and tokens redacted | 16, 20, 21, 22, 23, 53 | unit + integration | NOT RUN |

## Standards checks

| Check | Prompt | Status |
|---|---|---|
| S4 axe-core on every key screen, keyboard pass, 320 px/200% zoom | 56 | NOT RUN |
| S12 `EXPLAIN` on hot queries, scan p95, mobile web vitals | 57 | NOT RUN |
| S2 dependency and licence audit | 63 | NOT RUN |
| S5 restore drill | 71 | NOT RUN |

## Decisions and deviations

(empty — add approved ADR references and owner decisions here)
