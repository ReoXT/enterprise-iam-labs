# Enterprise IAM Labs — Kestrel Logistics Ltd.

Hands-on Identity & Access Management (IAM) portfolio built in a fictional remote-first EMEA SaaS tenant (**Kestrel Logistics Ltd.**, Microsoft Entra ID Free).

> **Privacy & Lab Scope:** All employee identities, hub locations, and phone numbers are fictional. Tenant IDs, personal email addresses, admin object IDs, and initial password CSV files are intentionally excluded from this repository.

## Lab Index

| Project | Platform | Status |
| :--- | :--- | :--- |
| [01 — Entra ID Directory Foundation](#01--entra-id-directory-foundation) | Microsoft Entra ID Free | Complete |
| 02 — Manual Joiner-Mover-Leaver (JML) & Audit Logs | Microsoft Entra ID Free | Complete |
| 03 — SAML/OIDC SSO App Integration | Microsoft Entra ID Free | Planned |

---

## 01 — Entra ID Directory Foundation

* **Environment:** Microsoft Entra ID Free (`38` total directory accounts: `37` fictional users across Finance [11], HR [11], and IT [15] including `2` active contractors, plus `1` tenant admin).
* **Regional Hubs:** Remote-first EMEA footprint across Lagos (`NG`), London (`GB`), Dublin (`IE`), Berlin (`DE`), and Amsterdam (`NL`).
* **Security Problem Solved:** Replaces flat Global Admin permissions and shared onboarding passwords with unique 14-character initial passwords, structured department/app security groups, least-privilege built-in RBAC, and tenant-wide baseline MFA on a $0 tier.

### 1. Tenant Overview
Configured the directory identity for **Kestrel Logistics Ltd.** on **Microsoft Entra ID Free**, intentionally documenting free-tier boundaries rather than relying on paid P1/P2 trials.

* **What I verified:** Tenant license tier (`Entra ID Free`), `38` total users, `8` security groups, `0` connected apps/devices at baseline.
* **Risk reduced:** Clear inventory baseline and documented separation between tenant admin and standard employee identities.

![Entra ID Tenant Overview](01-entra-directory-foundation/images/01_tenant_overview.jpg)

### 2. Directory Schema & Governance Attributes
Bulk-imported 37 fictional users aligned to Microsoft's `Account enabled (true/false)` schema with corporate hub metadata (`Job title`, `Department`, `Office location`, `City`, `Country/region`, and `Usage location`), leaving personal mobile fields blank for data minimization. Enriched department heads and active contractors with `Employee ID`, `Employee type`, and `Manager` attributes:

* **Department Heads (`Full-Time`):** `Amina Yusuf` (`KST-001`, Finance Director), `Ngozi Eze` (`KST-014`, Head of People), `Samuel Ade` (`KST-025`, IT Director)
* **Active Contractors (`Contractor`):** `Omar Farooq` (`KST-013`, Finance), `Segun Bakare` (`KST-034`, IT)

![All Users Directory](01-entra-directory-foundation/images/02_all_users_directory.jpg)

### 3. Security Groups — Department & Application Structure (`8` Total)
Created **8 assigned Security Groups** to model RBAC access boundaries separating organizational membership from SaaS app entitlements:

* **Department Groups (3):** `SG-Dept-Finance`, `SG-Dept-HR`, `SG-Dept-IT`
* **Application Groups (5):** `SG-App-BambooHR`, `SG-App-GitHub`, `SG-App-NetSuite`, `SG-App-Payroll`, `SG-App-Zendesk`

![Security Groups Overview](01-entra-directory-foundation/images/03_security_groups.jpg)

Verified group membership accuracy inside **`SG-Dept-Finance`** (`11 group members found`), confirming every Finance full-time employee and Finance contractor (`Omar Farooq`) is assigned with zero cross-department bleed-in.

![SG-Dept-Finance Group Members](01-entra-directory-foundation/images/04_group_members_proof.jpg)

### 4. Least-Privilege RBAC & Security Defaults
Instead of assigning Global Administrator across IT staff, delegated **3 scoped built-in Entra ID roles** (directory scope) aligned to job duties, while keeping the tenant admin account as the sole Global Administrator:

* **Groups Administrator** → `Rachel Kim`
* **User Administrator** → `Aisha Lawal`
* **Helpdesk Administrator** → `Idris Mohammed`

Enabled **Security Defaults** for tenant-wide MFA enforcement and blocking legacy basic authentication protocols on the Free tier.

![Least-Privilege Role Assignments and Security Defaults](01-entra-directory-foundation/images/05_least_privilege_and_mfa.jpg)

---

## 02 — Manual Joiner-Mover-Leaver (JML) & Audit Logs

Simulated the full employee identity lifecycle inside **Microsoft Entra ID Free** without paid Dynamic Groups or HRIS-driven provisioning—proving manual ticket-based governance, least-privilege transitions, live lockout testing, and verifiable audit evidence.

* **Before → After Directory State:** `38` total accounts (`37` fictional users + `1` admin) → `39` total accounts (`38` enabled, `1` disabled contractor).
* **`SG-Dept-Finance` Count Change:** `11` members → `10` members (`+1` Joiner, `-1` Mover, `-1` Leaver).

### 1. Joiner — Onboarding With Least Privilege (`KST-041`)
Created new hire **`Sade Ogunyemi`** (`Billing Specialist`, Finance, `Full-Time`, Manager: `Priya Patel`, `Remote - Lagos Hub`). Assigned only **`SG-Dept-Finance`** and **`SG-App-NetSuite`**, intentionally excluding **`SG-App-Payroll`** since billing staff do not process payroll.

*(Left: Properties / Job information | Right: Assigned Groups)*
![Sade Ogunyemi Joiner Proof](02-entra-jml-lifecycle/images/01_joiner_sade_groups.jpg)

### 2. Mover — Finance → HR Transfer (Zero Privilege Creep)
Transferred **`Chinedu Bello`** from `Junior Accountant` (`Finance`) to `People Operations Specialist` (`HR`, Manager: `Ngozi Eze`). Updated his **Properties**, removed Finance access (**`SG-Dept-Finance`** and **`SG-App-NetSuite`**, where assigned), and added HR access (**`SG-Dept-HR`** and **`SG-App-BambooHR`**) to prevent stale mover access and Segregation of Duties conflicts.

*(Left: Updated Properties | Right: Updated Groups)*
![Chinedu Bello Mover Proof](02-entra-jml-lifecycle/images/02_mover_chinedu_hr.jpg)

### 3. Leaver — Safe Contractor Offboarding & Access Verification (`KST-013`)
Simulated early contract completion for **`Omar Farooq`** (`ERP Implementation (Contractor)`, Finance). **Rather than immediately pressing *Delete user***—which breaks ownership links and complicates investigations—I followed a controlled offboarding sequence:

1. **Revoked active sessions** (*Revoke sessions*) to invalidate existing browser and app refresh tokens immediately.
2. **Disabled the account** (unchecked *Account enabled* under **Properties → Settings**) to block future logins while preserving the user record and historical audit trail.
3. **Removed all group memberships** so zero residual access entitlements remain.
4. **Confirmed zero admin roles** remained assigned under **Assigned roles**.
5. **Tested sign-in lockout** in a private/Incognito browser session to confirm Entra ID actively blocks Omar's login end-to-end instead of relying on manual configuration alone.

*(Panels: Disabled Account Settings | Empty Groups Tab | Live Blocked Sign-In Verification)*
![Omar Farooq Leaver and Lockout Proof](02-entra-jml-lifecycle/images/03_leaver_omar_disabled.jpg)

### 4. Audit Log Evidence (7-Day Free-Tier Retention)
Captured Entra ID **Audit logs** providing independent, timestamped proof of every directory change performed above—account creation, profile updates, session revocation, account disablement, and group add/remove events. *(Live sign-in rejections are logged separately under Sign-in logs, so the blocked login test is included directly in Section 3.)*

![Entra ID JML Audit Logs](02-entra-jml-lifecycle/images/04_jml_audit_logs.jpg)

* **Production Upgrade Note:** On Entra ID P1/P2, replace manual group swaps with **Dynamic Groups** driven by HRIS attributes (`user.department`, `user.employeeType`), use **Lifecycle Workflows** for automated contractor expiration, and forward Audit logs to a SIEM / Log Analytics workspace beyond the 7-day free-tier retention window.
  
### Free-Tier Boundaries & Next Improvements
* **Features intentionally deferred (require P1/P2):** Dynamic groups, dynamic/scoped Administrative Units, Conditional Access policies, Self-Service Password Reset (SSPR), group-based Enterprise App assignments, PIM, and automated Access Reviews.
* **Next production upgrades:** Replace initial password handoffs with time-limited **Temporary Access Passes (TAP)**, scope helpdesk/user admin rights inside **Administrative Units** once P1 licensing is available, and implement **Just-in-Time (JIT)** elevation via **PIM**.
