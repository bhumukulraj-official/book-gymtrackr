# ADR-003 — Staff, trainer and member authorization

- **Status:** Accepted
- **Context:** Staff manage the gym, trainers may author assigned diet PDFs, and members may only access their own QR/documents/status.
- **Decision:** Use one maintained authentication mechanism with secure sessions and gym-scoped authorization. Staff manage members/check-ins/renewals; trainers access only assigned members and PDF authoring; members access only own QR, assigned PDFs and membership/renewal status. Worker may evaluate/send approved reminders but cannot approve its own queue or alter memberships. Anonymous access is denied.
- **Consequences:** No public member lookup or cross-member access is built. The client must own provisioning/offboarding. Multi-gym or public member features need a new ADR and price.
