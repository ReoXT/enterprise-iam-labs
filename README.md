# Enterprise IAM Labs: Kestrel Logistics Ltd.

Hands-on Identity and Access Management (IAM) labs built in a fictional remote-first EMEA SaaS tenant (**Kestrel Logistics Ltd.**) on Microsoft Entra ID Free.

> **Note:** All employees, offices, and phone numbers in this repo are fictional. Tenant IDs, personal emails, admin object IDs, and password CSV files are left out on purpose.

## Lab Index

| Project | Platform | Status |
| :--- | :--- | :--- |
| [01. Entra ID Directory Foundation](#01-entra-id-directory-foundation) | Microsoft Entra ID Free | Complete |
| [02. Manual Joiner-Mover-Leaver (JML) and Audit Logs](#02-manual-joiner-mover-leaver-jml-and-audit-logs) | Microsoft Entra ID Free | Complete |
| 03. SAML/OIDC SSO App Integration | Microsoft Entra ID Free | Planned |

---

## 01. Entra ID Directory Foundation

- **Environment:** Microsoft Entra ID Free (38 total accounts: 37 fictional users across Finance [11], HR [11], and IT [15], including 2 active contractors, plus 1 tenant admin).
- **Locations:** Remote-first across Lagos (`NG`), London (`GB`), Dublin (`IE`), Berlin (`DE`), and Amsterdam (`NL`).
- **Goal:** Avoid putting everyone on Global Admin or reusing a single onboarding password. Instead, use unique 14-character initial passwords, separate department and app security groups, scoped built-in admin roles, and Security Defaults on a $0 tier.

### 1. Tenant Overview
Set up the **Kestrel Logistics Ltd.** directory on Microsoft Entra ID Free and recorded the starting baseline before making changes.

- **Verified:** Free license tier, 38 total users, 8 security groups, and 0 connected apps or devices.
- **Why it matters:** Establishes a clean inventory and keeps the tenant admin account separate from regular staff accounts.

![Entra ID Tenant Overview](01-entra-directory-foundation/images/01_tenant_overview.jpg)

### 2. Directory Schema and User Attributes
Bulk-imported 37 fictional users using Microsoft's `Account enabled (true/false)` CSV template with `Job title`, `Department`, `Office location`, `City`, `Country/region`, and `Usage location` filled in. Personal mobile phone fields were left blank. Added `Employee ID`, `Employee type`, and `Manager` to department heads and active contractors:

- **Department Heads (Full-Time):** `Amina Yusuf` (`KST-001`, Finance Director), `Ngozi Eze` (`KST-014`, Head of People), `Samuel Ade` (`KST-025`, IT Director)
- **Active Contractors (Contractor):** `Omar Farooq` (`KST-013`, Finance), `Segun Bakare` (`KST-034`, IT)

![All Users Directory](01-entra-directory-foundation/images/02_all_users_directory.jpg)

### 3. Security Groups (8 Total)
Created 8 assigned security groups to separate team membership from app access:

- **Department Groups (3):** `SG-Dept-Finance`, `SG-Dept-HR`, `SG-Dept-IT`
- **Application Groups (5):** `SG-App-BambooHR`, `SG-App-GitHub`, `SG-App-NetSuite`, `SG-App-Payroll`, `SG-App-Zendesk`

![Security Groups Overview](01-entra-directory-foundation/images/03_security_groups.jpg)

Checked `SG-Dept-Finance` directly to confirm all 11 members belong to Finance (including contractor `Omar Farooq`), with nobody from HR or IT mixed in.

![SG-Dept-Finance Group Members](01-entra-directory-foundation/images/04_group_members_proof.jpg)

### 4. Least-Privilege Roles and Security Defaults
Kept the main tenant admin as the only Global Administrator and assigned 3 scoped built-in roles (directory scope) based on actual job duties:

- **Groups Administrator:** `Rachel Kim`
- **User Administrator:** `Aisha Lawal`
- **Helpdesk Administrator:** `Idris Mohammed`

Turned on **Security Defaults** to enforce MFA and block legacy authentication on the Free tier.

![Least-Privilege Role Assignments and Security Defaults](01-entra-directory-foundation/images/05_least_privilege_and_mfa.jpg)

---

## 02. Manual Joiner-Mover-Leaver (JML) and Audit Logs

Walked through a full Joiner, Mover, and Leaver cycle inside Microsoft Entra ID Free. Because Dynamic Groups and HRIS automation require paid licenses, every step was done manually and verified through the directory state, a live sign-in test, and the audit logs.

- **Account count:** 38 total accounts (37 fictional users + 1 admin) to 39 total accounts (38 enabled, 1 disabled contractor).
- **`SG-Dept-Finance` count:** 11 members to 10 members (+1 Joiner, -1 Mover, -1 Leaver).

### 1. Joiner: Onboarding With Least Privilege (`KST-041`)
Created a new account for **Sade Ogunyemi** (Billing Specialist, Finance, Full-Time, Manager: `Priya Patel`, Remote - Lagos Hub). Assigned only `SG-Dept-Finance` and `SG-App-NetSuite`. Left `SG-App-Payroll` out on purpose since billing staff do not process payroll.

*(Left: Properties / Job information | Right: Assigned Groups)*
![Sade Ogunyemi Joiner Proof](02-entra-jml-lifecycle/images/01_joiner_sade_groups.jpg)

### 2. Mover: Finance to HR Transfer
Moved **Chinedu Bello** from Junior Accountant (Finance) to People Operations Specialist (HR, Manager: `Ngozi Eze`). Updated his job title, department, and manager under Properties, removed his Finance access (`SG-Dept-Finance`, and `SG-App-NetSuite` where assigned), and added `SG-Dept-HR` and `SG-App-BambooHR`. This keeps leftover Finance access from carrying over into HR and maintains Segregation of Duties.

*(Left: Updated Properties | Right: Updated Groups)*
![Chinedu Bello Mover Proof](02-entra-jml-lifecycle/images/02_mover_chinedu_hr.jpg)

### 3. Leaver: Contractor Offboarding (`KST-013`)
Simulated an early contract end for **Omar Farooq** (ERP Implementation Contractor, Finance). Instead of hitting Delete user (which wipes history and can break ownership links), I went through a standard offboarding checklist:

1. Clicked **Revoke sessions** to cut off active browser and app tokens right away.
2. Disabled the account (unchecked **Account enabled** under Properties > Settings) to block logins while keeping the record intact for audits.
3. Removed all group memberships so no leftover access sits on the account.
4. Checked **Assigned roles** to make sure he had no admin roles.
5. Tried signing into his account in an Incognito window to confirm Entra ID actively blocked access.

*(Panels: Disabled Account Settings | Empty Groups Tab | Blocked Sign-In Test)*
![Omar Farooq Leaver and Lockout Proof](02-entra-jml-lifecycle/images/03_leaver_omar_disabled.jpg)

### 4. Audit Logs (7-Day Free Retention)
Captured the Entra ID **Audit logs** showing timestamped records for the new user creation, attribute edits, session revocation, account disablement, and group updates. Failed login attempts go to Sign-in logs rather than Audit logs, which is why the blocked login screenshot is included in Section 3 above.

![Entra ID JML Audit Logs](02-entra-jml-lifecycle/images/04_jml_audit_logs.jpg)

---

## Free-Tier Limits

Everything in this repo is built on Microsoft Entra ID Free ($0). Features that require paid P1 or P2 licenses are not included here, such as dynamic groups, scoped Administrative Units, Conditional Access policies, Self-Service Password Reset (SSPR), group-based Enterprise App assignments, PIM, and automated Access Reviews.
