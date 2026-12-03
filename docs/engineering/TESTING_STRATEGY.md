# Testing and acceptance — GymTrackr

Status: **cases defined; execution not yet recorded**. Use synthetic members/plans, QR scans, trainer PDFs and reminder provider test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| GT-F1-P / GT-F1-F | Membership list | **Pass:** staff creates a valid member/plan/start/expiry/status and sees the correct active/expiring/expired projection. | **Fail:** invalid dates/plan or duplicate member leaves the list unchanged; trainer/member/anonymous cannot manage or read other members. |
| GT-F2-P / GT-F2-F | QR/check-in | **Pass:** staff issues/rotates a signed QR and a valid scan records one check-in with membership validity and timestamp. | **Fail:** invalid/expired/revoked QR, expired membership or duplicate scan follows GT-03 and creates no extra valid check-in; member cannot scan or use another's QR; cross-gym access is denied. |
| GT-F3-P / GT-F3-F | Diet PDFs | **Pass:** an authorized trainer/staff uploads a valid PDF for an assigned member and that member can read only the assigned document. | **Fail:** invalid/oversize/corrupt PDF leaves prior documents unchanged; member cannot upload or read another's PDF; trainer cannot access unassigned members; anonymous is denied. |
| GT-F4-P / GT-F4-F | Renewal reminders | **Pass:** an eligible consented membership enters the queue, staff approves and the provider status is recorded for the approved template. | **Fail:** no consent/opt-out, invalid recipient or provider failure leaves failed/retryable state and no false success; worker cannot approve its queue; duplicate schedule/send creates no duplicate message. |

## Membership, QR and provider checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including grace/expiry, renewal and reminder independence.
- Test QR tampering, rotation/revocation, copied QR, expired membership and duplicate scan windows.
- Replay reminder schedule/send requests and provider callbacks; confirm one logical message and correct opt-out suppression.
- Verify PDF access after reassignment/expiry under GT-04 and no generated diet advice appears.

## Security and operational checks

- Staff/trainer/member/worker permissions are enforced server-side; member sees only own QR/PDF/status; anonymous is denied.
- PDFs, QR payloads, logs and reminders exclude unnecessary personal/provider data; retention and consent are verified.
- Staging smoke, backup restore and one representative membership/QR/check-in/PDF/reminder verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-member access, attendance-integrity, duplicate-message or data-loss defect is accepted. The gym owner approves F1–F4, plan/QR/PDF/reminder rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Membership/QR evidence | Plan/expiry/renewal, QR version/rotation and check-in result |
| PDF/reminder evidence | Document access/version, consent, approval, idempotency and provider status |
| Handover | Accepted limitations, retention owner and client signatory |
