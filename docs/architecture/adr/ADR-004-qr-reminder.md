# ADR-004 — Signed QR check-in and approved idempotent reminders

- **Status:** Accepted
- **Context:** QR codes can be copied or rotated, scans can repeat, and renewal messages require consent and provider delivery evidence.
- **Decision:** Use signed, unguessable QR payloads scoped to gym/member with stored token hashes and rotation/revocation. Validate membership and the approved duplicate window transactionally at scan time. For renewals, persist eligibility and an idempotency key, require staff approval, then send through the approved provider/template. Verify delivery callbacks where available and honor opt-out. Provider status never changes membership state.
- **Consequences:** Duplicate/expired scans and messages are controlled and provider failures remain visible. The client must close QR/duplicate/reminder policy. Rotating QR, biometric devices or automated renewal charging needs new scope and review.
