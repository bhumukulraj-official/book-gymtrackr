# Deployment, integrations and operations — GymTrackr

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, reminder provider, database, PDF storage or production URL exists yet. Runtime: one Next.js full-stack application with private PDF storage, a bounded reminder worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private diet-PDF storage.
- One approved WhatsApp/SMS reminder provider with template/sender and sandbox/live access (GT-05). One staff device/browser for QR check-in.
- Client gym owner supplies plans/start/expiry/renewal/grace rules (GT-01), QR payload/secret/rotation/revocation (GT-02), duplicate check-in/expired scan/void rights (GT-03), diet PDF type/size/pages/trainer assignment/member access/retention (GT-04), reminder channel/template/consent/schedule/approval (GT-05), staff/trainer/member permissions, representative fixtures and acceptance signatory.
- The client pays reminder-provider, hosting, storage and message fees directly. No biometric, payment collection or automated diet-generation account is required.

## Provider-specific readiness

Close GT-01 to GT-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` in sandbox/test mode: approved template/consent, delivery status and failure retry. Test signed QR check-in on the staff device and private diet-PDF access. A provider failure must leave a visible failed reminder, not a false sent/delivered state; an expired membership scan must not create a valid check-in.

## Environment separation

Use separate synthetic development, staging and production gyms, databases, reminder senders and PDF prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `MEMBER_QR_SECRET` — application origin, PostgreSQL, staff/member sessions and signed member QR.
- `PLAN_RULES_JSON`, `EXPIRY_GRACE_DAYS`, `RENEWAL_PROJECTION_RULE` — approved membership/renewal behavior.
- `QR_ROTATION_RULE`, `CHECKIN_DUPLICATE_WINDOW`, `EXPIRED_SCAN_POLICY` — check-in behavior.
- `DIET_PDF_STORAGE_DIR` or `DIET_PDF_BUCKET`, `DIET_PDF_MAX_BYTES`, `DIET_PDF_MAX_PAGES`, `DIET_PDF_ALLOWED_TYPES` — private PDF constraints.
- `REMINDER_PROVIDER`, `REMINDER_API_BASE_URL`, `REMINDER_API_KEY`, `REMINDER_SENDER`, `REMINDER_TEMPLATE_ID`, `REMINDER_WEBHOOK_SECRET`, `REMINDER_SCHEDULE`, `REMINDER_MAX_ATTEMPTS` — approved reminder path.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit member health/diet data, QR secrets, provider keys or session secrets. Use synthetic members until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private PDF storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed reminder worker with `npm run worker`. Configure the reminder sandbox webhook with signature verification where supported. Run F1–F4 smoke and failure cases: expired membership, duplicate check-in, unauthorized PDF, missing consent and failed reminder.
4. Verify plan/expiry/renewal projection, QR rotation/revocation, duplicate/expired scan handling, trainer-authored PDF assignment/private access, approved renewal queue and provider status. Replay reminder jobs and confirm no duplicate message.
5. Deploy production only after client approval. Record version, migration, plan/QR/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client gym owner/technical contact owns database/PDF backups, reminder account recovery and member/health-data retention. Proposed baseline until GT-06 closes: daily encrypted PostgreSQL and private-PDF backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Member/check-in/diet/reminder retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe check-in errors, QR abuse/expired scans, PDF access/storage growth, reminder failures/old jobs, database health and backup age. Alert through one client-approved channel without member health/contact payloads or secrets. Track reminder/hosting/storage usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Reminder provider outage/expired credential:** pause sends, preserve queued reminders, rotate/re-authorize and replay idempotently; verify no duplicate messages.
- **Incorrect membership/check-in:** pause check-in mutations, preserve QR/check-in evidence, correct the plan/rule and reconcile affected members with staff.
- **Member/diet data exposure:** revoke affected sessions/PDF access/QR secrets as appropriate, stop public sharing, preserve sanitized evidence and notify the gym owner.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
