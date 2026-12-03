# Product requirements — GymTrackr

Status: proposed for client confirmation. Budget envelope: ₹29,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Independent gyms track memberships in registers, check attendance manually and chase renewals in chat. The buyer is one gym owner/manager; the buyer pays the studio **₹29,500** and pays WhatsApp/hosting/message fees directly. Today staff maintain a membership sheet, mark visits manually, share trainer diet PDFs as files and message expiring members individually. The job is to maintain one membership list, generate member QR codes and record check-ins, upload trainer-authored diet PDFs and queue approved renewal reminders. The buyer can show current membership/attendance, controlled member documents and an approved renewal queue.

## Users and intended result

- **Gym staff/admin:** manages members/plans, issues/rotates QR, records/voids check-ins, uploads/assigns PDFs and approves/queues reminders.
- **Trainer:** uploads/authors diet PDFs for assigned members if granted; cannot manage billing/renewals.
- **Member:** accesses only own current QR, assigned diet PDFs and membership/renewal status; cannot scan/check in or edit membership.
- **Worker/service:** evaluates expiry/renewal eligibility and sends approved reminders; cannot approve its own queue or alter membership.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Manage one gym membership list with plans, validity, status and renewal history.
2. **F2:** Generate signed/rotatable member QR codes and record check-ins with membership validity and duplicate rules.
3. **F3:** Upload trainer-authored diet PDFs with private, member-scoped access.
4. **F4:** Queue staff-approved, consented renewal reminders with provider status and idempotent retry.

## Main user journey

Staff creates a membership and issues a member QR. A valid scan records a check-in; expired/duplicate scans follow policy. Trainers upload PDFs for assigned members. The worker identifies expiring memberships, staff approves the reminder and the provider status is recorded. No automated diet advice, biometric check-in or payment collection occurs.

Domain lifecycle proposal: `active → expiring → expired → renewed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove QR tampering/rotation/revocation, expired/duplicate scans, member PDF isolation, consent/opt-out and idempotent reminders before go-live.
- Prove member/trainer/staff/worker permissions and that a provider callback cannot renew a membership.
- No biometric hardware, multi-gym tenancy, automated personalized diet advice or payment collection claim. Agree numeric targets using representative members before acceptance.

## Dependencies and launch constraints

- The client supplies plan/expiry/renewal rules, QR content/rotation, duplicate check-in behavior, PDF access/size, reminder channel/opt-in/schedule and member access (`PILOT_SPEC.md` §3).
- One gym, one staff role set, one membership plan catalog, one QR scheme, one reminder channel/template and one production environment.
- No biometric hardware, multi-gym tenancy, automated personalized diet advice or payment collection.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged staff/trainer/member access, signed QR token hashes, private PDF storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable member/scanner screens. Baseline workload is one gym, not a multi-gym platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. GT-01 through GT-06 are unresolved build/acceptance blockers; GT-07 is a commercial gate.
