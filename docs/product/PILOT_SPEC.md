# Pilot specification — GymTrackr

Status: **Proposed for client confirmation**. Price: **₹29,500**. Buyer: independent gym / fitness studio. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Independent gyms track memberships in registers, check attendance manually and chase renewals in chat. The buyer is one gym owner/manager; the buyer pays the studio **₹29,500** and pays WhatsApp/hosting/message fees directly. Today staff maintain a membership sheet, mark visits manually, share trainer diet PDFs as files and message expiring members individually. The job is to maintain one membership list, generate member QR codes and record check-ins, upload trainer-authored diet PDFs and queue approved renewal reminders. The buyer can show current membership/attendance, controlled member documents and an approved renewal queue. Success means F1–F4 pass, expired/duplicate check-ins follow the approved rule, members see only their own artifacts and reminders are consented/idempotent.

Current cost baseline to confirm before M1: active members, front-desk/renewal admin minutes, reminder volume/channel spend and current register/software cost. No numeric retention, attendance or staff-time improvement is claimed.

### Constraints and assumptions

One gym, one staff role set, one membership plan catalog, one QR scheme, one reminder channel/template and one production environment. No biometric hardware, multi-gym tenancy, automated personalized diet advice or payment collection. The client supplies plan/expiry/renewal rules, QR content/rotation, duplicate check-in behavior, PDF access/size, reminder channel/opt-in/schedule and member access.

## 2. FRD-level behavior

### Roles and permissions

- **Gym staff/admin:** manages members/plans, issues/rotates QR, records/voids check-ins under policy, uploads/assigns diet PDFs and approves/queues renewal reminders.
- **Trainer:** uploads/authors diet PDFs for assigned members if granted; cannot manage billing/renewals or other members unless assigned.
- **Member:** accesses only own current QR and assigned diet PDFs and membership/renewal status; cannot scan/check in, edit membership or access others.
- **Worker/service:** evaluates expiry/renewal eligibility and sends approved reminders; cannot approve its own queue, alter membership or generate diet advice.
- **Anonymous/public:** no access to members, QR, check-ins, PDFs or reminders.

### F1 — Manage one gym membership list

- **Actor:** Gym staff/admin.
- **Input:** member name/contact, plan, start/expiry dates, status, consent and optional trainer assignment.
- **Output:** `Membership` in `active`, `expiring`, `expired` or `renewed` with plan/expiry history.
- **Validation:** required fields, valid plan/dates, unique member reference and approved renewal/expiry rule; contact consent is separate for reminders.
- **Empty state:** no members shows an empty list and an add-member action.
- **Error state:** invalid dates/plan or duplicate member leaves the prior list unchanged and shows field errors.
- **Permission failure:** trainer/member/anonymous cannot manage the list or read other members; cross-gym access is denied.

### F2 — Generate member QR and record check-ins

- **Actor:** Staff issues/rotates; staff scanner records; member presents own QR.
- **Input:** member/membership, QR secret/format/rotation and scan timestamp/device/staff.
- **Output:** `MemberQR` and `CheckIn` with member, membership validity, timestamp and result.
- **Validation:** signed/unguessable QR scoped to member/gym, active membership and duplicate window/rotation under GT-02/GT-03; expired QR/membership is rejected or flagged per policy.
- **Empty state:** no QR/check-ins shows the member's issue action or a true empty history.
- **Error state:** invalid/expired/revoked QR or stale membership leaves no valid check-in and shows a clear retry/renewal path.
- **Permission failure:** member cannot scan/check in or use another member's QR; trainer/anonymous cannot access check-ins outside scope.

### F3 — Upload trainer-authored diet PDFs

- **Actor:** Trainer/staff uploads; member reads own assigned PDF.
- **Input:** member assignment, PDF file, title/version and optional note.
- **Output:** private `DietDocument` linked to member with version and access grant.
- **Validation:** PDF type/size/page limits, safe filename, assigned member and author permission; content is trainer-authored, not generated advice.
- **Empty state:** no assigned PDFs shows a true empty member document list.
- **Error state:** invalid/oversize/corrupt PDF leaves the prior documents unchanged and shows a retryable error.
- **Permission failure:** member cannot upload or read another member's PDF; trainer cannot access unassigned members; anonymous access is denied.

### F4 — Queue approved renewal reminders

- **Actor:** Worker evaluates; staff approves/queues; worker sends.
- **Input:** membership expiry/plan, reminder schedule, consent/opt-out, approved WhatsApp template and idempotency key.
- **Output:** `RenewalReminder` in `queued`, `approved`, `sent`, `delivered`, `failed` or `opted_out`.
- **Validation:** only eligible expiring/expired memberships, valid consent/template/recipient and one reminder per membership/schedule rule.
- **Empty state:** no eligible/consented memberships shows a true empty queue and no send.
- **Error state:** provider timeout/denial/invalid recipient leaves `failed` with sanitized retry state and no false success.
- **Permission failure:** worker cannot approve its own queue or alter membership; member/public cannot queue/send; opted-out contacts are suppressed.

### State and action rules

`active → expiring → expired → renewed`

- Membership creation with valid dates starts `active`; the approved expiry window moves `active → expiring`; passing expiry moves `expiring → expired`.
- Staff records an approved renewal with new plan/dates: `expiring/expired → renewed`, then the current membership projection is `active` under GT-01 with history preserved.
- QR issue/rotation and check-in do not change membership state; check-in records validity at scan time. Duplicate scans follow GT-03 and never create duplicate valid check-ins.
- Diet PDF upload/version/assignment is independent of membership state; access follows GT-04 and member assignment.
- Renewal eligibility creates a queued reminder; staff approval is required before send. Provider status updates reminder only, not membership. Duplicate schedule/send requests are idempotent.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| GT-01 | Plans, start/expiry/renewal dates, grace period and renewed-state projection | Client gym owner | **Open — blocker** | M1; blocks F1/F4 |
| GT-02 | QR payload/secret/format, rotation/revocation and member access | Client gym owner + Studio lead | **Open — blocker** | M1; blocks F2 |
| GT-03 | Duplicate check-in window, expired-membership scan behavior and void rights | Client gym owner | **Open — blocker** | M1; blocks F2 |
| GT-04 | Diet PDF type/size/pages, trainer assignment, member access and retention | Client gym owner | **Open — blocker** | M2; blocks F3 |
| GT-05 | Reminder channel/provider, template, consent/opt-out, schedule and approval | Client gym owner + provider | **Open — blocker** | M1; blocks F4 |
| GT-06 | Staff/trainer/member permissions, representative fixtures, acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| GT-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved plan, QR, check-in, PDF, reminder and acceptance-owner items must be closed before a development prompt is treated as build-ready.
