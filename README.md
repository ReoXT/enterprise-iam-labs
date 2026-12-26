# Enterprise IAM Labs — Kestrel Logistics Ltd.

Hands-on Identity & Access Management (IAM) portfolio built in a fictional remote-first EMEA SaaS tenant (**Kestrel Logistics Ltd.**, Microsoft Entra ID Free).

> **Privacy & Lab Scope:** All employee identities, hub locations, and phone numbers are fictional. Tenant IDs, personal email addresses, admin object IDs, and initial password CSV files are intentionally excluded from this repository.

## Lab Index

| Project | Platform | Status |
| :--- | :--- | :--- |
| [01 — Entra ID Directory Foundation](#01--entra-id-directory-foundation) | Microsoft Entra ID Free | Complete |
| 02 — Manual Joiner-Mover-Leaver (JML) & Audit Logs | Microsoft Entra ID Free | Planned |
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

### Free-Tier Boundaries & Next Improvements
* **Features intentionally deferred (require P1/P2):** Dynamic groups, dynamic/scoped Administrative Units, Conditional Access policies, Self-Service Password Reset (SSPR), group-based Enterprise App assignments, PIM, and automated Access Reviews.
* **Next production upgrades:** Replace initial password handoffs with time-limited **Temporary Access Passes (TAP)**, scope helpdesk/user admin rights inside **Administrative Units** once P1 licensing is available, and implement **Just-in-Time (JIT)** elevation via **PIM**.
