# World Yogasana Championship 2026 — UI/UX Screens (SVG)

This folder contains **step-by-step UI/UX screen designs** for the three modules and the **Super Admin Panel** as per the WYC 2026 Master FRD. All screens use the official colour code: **Light Green**, **Light Blue**, **Light Saffron**, and **White**.

---

## Design tokens

- **Light Green:** `#98D98E` — Primary actions, success, cards  
- **Light Blue:** `#87CEEB` — Secondary, info, headers  
- **Light Saffron:** `#FFB366` — Accents, alerts, highlights  
- **White:** `#FFFFFF` — Backgrounds, content areas  

See [DESIGN-TOKENS.md](DESIGN-TOKENS.md) for full tokens.

---

## Super Admin Panel

| # | File | Description |
|---|------|--------------|
| 1 | [01-super-admin-login.svg](super-admin/01-super-admin-login.svg) | Super Admin login (Email OTP, 2FA recommended) |
| 2 | [02-super-admin-dashboard.svg](super-admin/02-super-admin-dashboard.svg) | Home dashboard: KPIs, alerts, pending queues, sync health |
| 3 | [03-users-and-roles.svg](super-admin/03-users-and-roles.svg) | Users & Roles: RBAC, user lifecycle, MFA policies |
| 4 | [04-registration-config.svg](super-admin/04-registration-config.svg) | Registration config: fees, deadlines, document rules, max events, asana window |
| 5 | [05-delegations-list.svg](super-admin/05-delegations-list.svg) | Delegations: list, drill-down, export |
| 6 | [06-verification-queue.svg](super-admin/06-verification-queue.svg) | Verification queue: assign, review, correction, approve/reject |
| 7 | [07-id-issuance.svg](super-admin/07-id-issuance.svg) | ID Issuance: logs, re-issue, revoke |
| 8 | [08-integrations.svg](super-admin/08-integrations.svg) | Integrations: TMS/Accreditation sync, retries, error logs |
| 9 | [09-reports.svg](super-admin/09-reports.svg) | Reports: standard and custom exports; masking by role |
| 10 | [10-audit-logs.svg](super-admin/10-audit-logs.svg) | Audit logs: immutable view, export with filters |
| 11 | [11-support-desk.svg](super-admin/11-support-desk.svg) | Support desk: resend OTP, unlock accounts, reset MFA; global search |

---

## Module A — Registration & Verification

| # | File | Description |
|---|------|--------------|
| 1 | [01-registration-login.svg](registration/01-registration-login.svg) | Participant login: National (Mobile OTP) / International (Email OTP) |
| 2 | [02-create-delegation.svg](registration/02-create-delegation.svg) | Create delegation: type, country/state, federation, team manager |
| 3 | [03-participant-form-basic-category.svg](registration/03-participant-form-basic-category.svg) | Participant form: role, name, gender, DOB, nationality, photo, govt ID |
| 4 | [04-document-uploads.svg](registration/04-document-uploads.svg) | Document uploads: mandatory checklist, status, reviewer notes |
| 5 | [05-event-entries.svg](registration/05-event-entries.svg) | Event entries: individual/pair/group; eligibility; asana codes |
| 6 | [06-submission-acknowledgement.svg](registration/06-submission-acknowledgement.svg) | Submission acknowledgement (no unique ID exposure) |

---

## Module B — Tournament Management System (TMS)

| # | File | Description |
|---|------|--------------|
| 1 | [01-tournament-setup-edition.svg](tms/01-tournament-setup-edition.svg) | Create tournament edition: dates, timezone, venues, FOP, session template |
| 2 | [02-eligibility-matrix-medal-plan.svg](tms/02-eligibility-matrix-medal-plan.svg) | Eligibility matrix & medal plan: age × event × gender; 116 events, 58 tally lines |
| 3 | [03-participant-directory-schedule.svg](tms/03-participant-directory-schedule.svg) | Participant directory & daily schedule; conflict detection; draw & start lists |
| 4 | [04-scoring-results-approval.svg](tms/04-scoring-results-approval.svg) | Scoring (D/E/A/T, penalties), results approval workflow |
| 5 | [05-medal-tally-reports.svg](tms/05-medal-tally-reports.svg) | Medal tally & rankings; operational reports & results book |

---

## Module C — Accreditation

| # | File | Description |
|---|------|--------------|
| 1 | [01-accreditation-queue.svg](accreditation/01-accreditation-queue.svg) | Accreditation queue: WYC ID keyed; statuses; ready check; correction request |
| 2 | [02-print-issue-reissue.svg](accreditation/02-print-issue-reissue.svg) | Print (single/bulk), issue control, issuance log, reissue, revoke |
| 3 | [03-scan-validation.svg](accreditation/03-scan-validation.svg) | Scan validation console: QR token → Allowed/Denied; scan logging |

---

## Export format

All screens are provided in **SVG** format and can be:

- Opened in browsers or vector tools (Figma, Illustrator, Inkscape)
- Scaled without quality loss
- Exported to PNG/PDF from any SVG-capable app

---

## Reference

- **Document:** World Yogasana Championship 2026 — Master Functional Requirements Document (FRD) Final  
- **Modules:** Registration + Unified Admin, Tournament Management System (TMS), Accreditation  
- **Author (FRD):** Akash Rathore – BA | Date: 16 Feb 2026  
