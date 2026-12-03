# Handover — GymTrackr

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹29,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for memberships, QR check-ins, diet PDFs and renewal reminders |
| Live/staging application and worker | Not deployed | HTTPS URL, staff/member access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private diet-PDF storage | Not configured | Access policy, retention and trainer/member-scoped download evidence |
| Reminder provider and credentials | Not configured | Client-owned sender/template, sandbox/live evidence and rotated secrets |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named gym owner signatory and approval date |

## Product-specific artifacts to verify

- Membership plans with start/expiry/renewal/grace and renewed-state projection evidence.
- Signed member QR with rotation/revocation, duplicate check-in window and expired-membership scan behavior.
- Trainer-authored diet PDF upload/assignment with type/size/page limits and private member access.
- Approved renewal queue and provider reminder with consent/opt-out, delivery/failure status and idempotent retry.
- Permission evidence: staff/trainer/member cannot access unauthorized members, PDFs, renewals or configuration.

## Open integration/compliance gates

- GT-01: plans, start/expiry/renewal dates, grace period and renewed-state projection — Client gym owner — **Open — blocker**.
- GT-02: QR payload/secret/format, rotation/revocation and member access — Client gym owner + Studio lead — **Open — blocker**.
- GT-03: duplicate check-in window, expired-membership scan behavior and void rights — Client gym owner — **Open — blocker**.
- GT-04: diet PDF type/size/pages, trainer assignment, member access and retention — Client gym owner — **Open — blocker**.
- GT-05: reminder channel/provider, template, consent/opt-out, schedule and approval — Client gym owner + provider — **Open — blocker**.
- GT-06: staff/trainer/member permissions, representative fixtures and acceptance signatory — Client owner — **Open — blocker**.
- GT-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, plan/QR/reminder rule versions, synthetic fixtures, PDF/reminder samples and known limitations. Invite the client to its own hosting, storage and reminder provider rather than emailing passwords. Rotate temporary provider/QR/session secrets and remove developer access only after the client verifies membership, check-in, PDF access, reminder and restore. Confirm member/check-in/diet/reminder export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider sandbox/live mode, member/check-in/reminder IDs, PDF access evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed GymTrackr pilot for one gym**. Do not call it built, biometric or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed member/health data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm plan/QR/check-in/PDF/reminder rules, roles, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
