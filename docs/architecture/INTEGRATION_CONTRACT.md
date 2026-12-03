# Integration contract — Renewal reminder provider (GymTrackr)

Status: **proposed; provider and sandbox/live access not yet confirmed**. Owner: Client gym owner + Studio lead. Close GT-05 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp/SMS provider; outbound renewal reminders and inbound delivery status where supported. No payment or membership write by the provider. |
| Sandbox vs live | Provider test mode and synthetic members first; live only after client approval. |
| Credentials / scopes | Server-side secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider reference and persist before acknowledging. |
| Idempotency | Unique membership + schedule rule + template version key; replay/retry cannot send a duplicate reminder. |
| Failure / timeout | Invalid recipient, denied template, timeout or rate limit leaves `failed` with sanitized retry state and no false sent/delivered. |
| Retry | Bounded backoff for transient failures; permanent failures stop for staff review. Manual retry reuses the same key. |
| Consent | Send only to eligible, consented members; opt-out suppresses future sends and is recorded. |
| Data limits | Message contains only approved member/plan/expiry fields; logs and exports exclude unnecessary contact/provider data. |
