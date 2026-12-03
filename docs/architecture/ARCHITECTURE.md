# Architecture — GymTrackr

Status: proposed minimal design for the ₹29,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with private PDF storage and a bounded reminder worker.** Modules: staff/trainer/member identity → membership/plan/expiry → signed member QR/check-in → trainer PDF upload/assignment/private access → renewal eligibility/approval/provider send → audit. Every mutation passes server-side validation and gym/member scope authorization. No biometric, payment collection or automated diet-generation module exists.

Data flow: membership/plan → QR issue/rotation → online scan/validity/duplicate check → check-in. Expiry evaluation → queued renewal → staff approval → provider send/status. PDFs are private and member-scoped. Provider failure leaves retryable state and no false success.

## Conceptual data model and access

- `Member(id,businessId,memberNumber,name,contactRef,status,trainerId)` — Staff read/write; Trainer read assigned; Member read own.
- `Membership(id,memberId,planId,startsAt,expiresAt,status,renewalHistory,version)` — Staff read/write/renew; Trainer read assigned; Member read own; Worker read eligibility.
- `MemberQR(id,memberId,tokenHash,version,status,issuedAt,rotatedAt)` — Staff read/issue/rotate; Member read own; Worker/Entrance validate. Unique active token/version.
- `CheckIn(id,memberId,membershipId,qrVersion,result,reason,scannedBy,scannedAt)` — Staff read/create/void under policy; Trainer read assigned if granted; Member read own.
- `DietDocument(id,memberId,title,version,fileKey,uploadedBy,status)` — Staff/Trainer read/write within assignment; Member read own assigned; private file key.
- `RenewalReminder(id,membershipId,scheduleRule,templateVersion,idempotencyKey,status,providerReference,sanitizedError,approvedBy,nextAttemptAt)` — Staff read/approve/retry; Worker create/update; Member receives own message only.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Staff read; service append. Redact contacts/tokens.

All entities carry stable IDs, business scope and created/updated timestamps. Membership history and QR versions are retained. Unique reminder idempotency key and provider event ID. Exact constraints/retention are implemented after GT-01 to GT-06 close.

## State flow and invariants

`active → expiring → expired → renewed`

- Valid membership starts `active`; the approved expiry window moves `active → expiring`; passing expiry moves `expiring → expired`.
- Approved renewal with new plan/dates: `expiring/expired → renewed`, then the current projection is `active` under GT-01 with history preserved.
- QR issue/rotation/check-in does not change membership state. Check-in records validity at scan time; duplicate scans follow GT-03 and never create duplicate valid check-ins.
- Diet PDF upload/version/assignment is independent of membership state; access follows GT-04 and assignment.
- Renewal eligibility creates a queued reminder; staff approval is required before send. Provider status updates reminder only, not membership. Duplicate schedule/send requests are idempotent.

Reject invalid transitions and stale versions. A failed scan/save/send leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-gym scope. Every member, membership, QR, check-in, PDF and reminder query checks gym/role/member ownership; anonymous access is denied.
- Use one maintained auth mechanism with secure sessions. Staff manage; trainers access assigned members/PDFs; members access own artifacts; worker cannot approve its queue or alter memberships.
- Validate QR signatures/rotation, membership validity, duplicate windows, PDF type/size and reminder consent/template. Parameterize database access.
- Store QR token hashes and PDFs privately; serve authorized downloads. Record audit for membership, QR, check-in, PDF, reminder and denied attempts.
- Use synthetic members/provider test mode until production approval. Agree retention/backup, consent and offboarding before live data.

## Product-specific safety / design decisions

- QR is signed, scoped and rotatable; expired/revoked/copied QR handling follows the approved rule.
- Diet PDFs are trainer-authored; no automated personalized diet advice is generated.
- Renewal reminders require eligibility, consent and staff approval; opt-out is honored and provider failure is visible.
- Membership and reminder states are separate; a provider callback never renews a membership.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
