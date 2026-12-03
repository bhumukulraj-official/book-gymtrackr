# Cost — GymTrackr

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹29,500
- Total in paise for payment APIs: 2950000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,900 | 590000 |
| Implement the approved pilot workflow | ₹16,225 | 1622500 |
| Acceptance tests and defect corrections | ₹4,425 | 442500 |
| Deployment instructions and handover | ₹2,950 | 295000 |
| **Total** | **₹29,500** | **2950000** |

## Payment schedule
- Advance, on accepted quote: ₹14,750 (1475000 paise)
- Final, on the agreed review gate: ₹14,750 (1475000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Biometric hardware, multi-gym tenancy, automated personalized diet advice. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| GT-01 plans/start/expiry/renewal/grace/projection | Client gym owner | Open — blocker | M1; blocks membership/renewal |
| GT-02 QR payload/secret/rotation/revocation/access | Client gym owner + Studio lead | Open — blocker | M1; blocks check-in |
| GT-03 duplicate window/expired scan/void rights | Client gym owner | Open — blocker | M1; blocks check-in |
| GT-04 diet PDF limits/trainer assignment/member access/retention | Client gym owner | Open — blocker | M2; blocks PDFs |
| GT-05 reminder channel/provider/template/consent/schedule/approval | Client gym owner + provider | Open — blocker | M1; blocks reminders |
| GT-06 staff/trainer/member permissions, fixtures and acceptance signatory | Client owner | Open — blocker | M2/M3; blocks acceptance |
| GT-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
