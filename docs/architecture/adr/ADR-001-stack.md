# ADR-001 — Next.js full-stack application with reminder worker

- **Status:** Accepted
- **Context:** GymTrackr needs staff membership/check-in/PDF workflows, a restricted member artifact view and scheduled renewal reminders for one gym.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules, private PDF storage and a bounded worker for expiry evaluation/reminders. Use browser-based QR scanning with manual member lookup fallback; no biometric hardware or multi-gym service.
- **Consequences:** One deployment fits ₹29,500. The client must approve hosting, devices and reminder provider. Biometric hardware, multi-gym tenancy or automated diet generation requires a new ADR and scope/price review.
