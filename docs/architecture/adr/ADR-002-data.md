# ADR-002 — PostgreSQL for memberships, QR, check-ins and reminders

- **Status:** Accepted
- **Context:** Membership validity, QR rotation, duplicate check-ins and renewal reminders must be consistent and auditable. PDFs must be private and member-scoped.
- **Decision:** Use PostgreSQL for `Member`, `Membership`, `MemberQR`, `CheckIn`, `DietDocument`, `RenewalReminder`, `ProviderEvent` and `AuditEntry`. Store QR token hashes, membership validity history, unique reminder idempotency keys and unique provider event IDs. Enforce gym/member scope and the approved duplicate check-in rule with a transaction/unique constraint where appropriate.
- **Consequences:** Attendance and renewal evidence is reproducible and member documents are private. The client must approve retention and duplicate rules. Exact constraints/indexes are set after GT-01 to GT-05 close.
