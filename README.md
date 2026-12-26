# Enterprise IAM Labs: Kestrel Logistics Ltd.

Hands-on Identity and Access Management (IAM) labs built in a fictional remote-first EMEA SaaS tenant (**Kestrel Logistics Ltd.**) on Microsoft Entra ID Free.

> **Note:** All employees, offices, and phone numbers in this repo are fictional. Tenant IDs, personal emails, admin object IDs, and password CSV files are left out on purpose.

## Lab Index

| Project | Platform | Status |
| :--- | :--- | :--- |
| [1. Entra ID Directory Foundation](#1-entra-id-directory-foundation) | Microsoft Entra ID Free |
| [2. Manual Joiner-Mover-Leaver (JML) and Audit Logs](#2-manual-joiner-mover-leaver-jml-and-audit-logs) | Microsoft Entra ID Free |
| [3. OIDC Single Sign-On (SSO) App Integration](#3-oidc-single-sign-on-sso-app-integration) | Microsoft Entra ID Free |
| [4. Q4 2026 User Access Review](#4-q4-2026-user-access-review) | Excel / Google Sheets (Simulated) |

---

## 1. Entra ID Directory Foundation

- **Environment:** Microsoft Entra ID Free (38 total accounts: 37 fictional users across Finance [11], HR [11], and IT [15], including 2 active contractors, plus 1 tenant admin).
- **Locations:** Remote-first across Lagos (`NG`), London (`GB`), Dublin (`IE`), Berlin (`DE`), and Amsterdam (`NL`).
- **Goal:** Avoid putting everyone on Global Admin or reusing a single onboarding password. Instead, use unique 14-character initial passwords, separate department and app security groups, scoped built-in admin roles, and Security Defaults on a $0 tier.

### 1. Tenant Overview
Set up the **Kestrel Logistics Ltd.** directory on Microsoft Entra ID Free and recorded the starting baseline before making changes.

- **Verified:** Free license tier, 38 total users, 8 security groups, and 0 connected apps or devices.
- **Why it matters:** Establishes a clean inventory and keeps the tenant admin account separate from regular staff accounts.

![Entra ID Tenant Overview](1.%20Entra%20ID%20Directory%20Foundation/images/01_tenant_overview.jpg)

### 2. Directory Schema and User Attributes
Bulk-imported 37 fictional users using Microsoft's `Account enabled (true/false)` CSV template with `Job title`, `Department`, `Office location`, `City`, `Country/region`, and `Usage location` filled in. Personal mobile phone fields were left blank. Added `Employee ID`, `Employee type`, and `Manager` to department heads and active contractors:

- **Department Heads (Full-Time):** `Amina Yusuf` (`KST-001`, Finance Director), `Ngozi Eze` (`KST-014`, Head of People), `Samuel Ade` (`KST-025`, IT Director)
- **Active Contractors (Contractor):** `Omar Farooq` (`KST-013`, Finance), `Segun Bakare` (`KST-034`, IT)

![All Users Directory](1.%20Entra%20ID%20Directory%20Foundation/images/02_all_users_directory.jpg)

### 3. Security Groups (8 Total)
Created 8 assigned security groups to separate team membership from app access:

- **Department Groups (3):** `SG-Dept-Finance`, `SG-Dept-HR`, `SG-Dept-IT`
- **Application Groups (5):** `SG-App-BambooHR`, `SG-App-GitHub`, `SG-App-NetSuite`, `SG-App-Payroll`, `SG-App-Zendesk`

![Security Groups Overview](1.%20Entra%20ID%20Directory%20Foundation/images/03_security_groups.jpg)

Checked `SG-Dept-Finance` directly to confirm all 11 members belong to Finance (including contractor `Omar Farooq`), with nobody from HR or IT mixed in.

![SG-Dept-Finance Group Members](1.%20Entra%20ID%20Directory%20Foundation/images/04_group_members_proof.jpg)

### 4. Least-Privilege Roles and Security Defaults
Kept the main tenant admin as the only Global Administrator and assigned 3 scoped built-in roles (directory scope) based on actual job duties:

- **Groups Administrator:** `Rachel Kim`
- **User Administrator:** `Aisha Lawal`
- **Helpdesk Administrator:** `Idris Mohammed`

Turned on **Security Defaults** to enforce MFA and block legacy authentication on the Free tier.

![Least-Privilege Role Assignments and Security Defaults](1.%20Entra%20ID%20Directory%20Foundation/images/05_least_privilege_and_mfa.jpg)

---

## 2. Manual Joiner-Mover-Leaver (JML) and Audit Logs

Walked through a full Joiner, Mover, and Leaver cycle inside Microsoft Entra ID Free. Because Dynamic Groups and HRIS automation require paid licenses, every step was done manually and verified through the directory state, a live sign-in test, and the audit logs.

- **Account count:** 38 total accounts (37 fictional users + 1 admin) to 39 total accounts (38 enabled, 1 disabled contractor).
- **`SG-Dept-Finance` count:** 11 members to 10 members (+1 Joiner, -1 Mover, -1 Leaver).

### 1. Joiner: Onboarding With Least Privilege (`KST-041`)
Created a new account for **Sade Ogunyemi** (Billing Specialist, Finance, Full-Time, Manager: `Priya Patel`, Remote - Lagos Hub). Assigned only `SG-Dept-Finance` and `SG-App-NetSuite`. Left `SG-App-Payroll` out on purpose since billing staff do not process payroll.

*(Top: Properties / Job information | Bottom: Assigned Groups)*
![Sade Ogunyemi Joiner Proof](2.%20JML%20Lifecycle%20and%20Audit%20Logs/images/01_joiner_sade_groups.jpg)

### 2. Mover: Finance to HR Transfer
Moved **Chinedu Bello** from Junior Accountant (Finance) to People Operations Specialist (HR, Manager: `Ngozi Eze`). Updated his job title, department, and manager under Properties, removed his Finance access (`SG-Dept-Finance`, and `SG-App-NetSuite` where assigned), and added `SG-Dept-HR` and `SG-App-BambooHR`. This keeps leftover Finance access from carrying over into HR and maintains Segregation of Duties.

*(Top: Updated Properties | Bottom: Updated Groups)*
![Chinedu Bello Mover Proof](2.%20JML%20Lifecycle%20and%20Audit%20Logs/images/02_mover_chinedu_hr.jpg)

### 3. Leaver: Contractor Offboarding (`KST-013`)
Simulated an early contract end for **Omar Farooq** (ERP Implementation Contractor, Finance). Instead of hitting Delete user (which wipes history and can break ownership links), I went through a standard offboarding checklist:

1. Clicked **Revoke sessions** to cut off active browser and app tokens right away.
2. Disabled the account (unchecked **Account enabled** under Properties > Settings) to block logins while keeping the record intact for audits.
3. Removed all group memberships so no leftover access sits on the account.
4. Checked **Assigned roles** to make sure he had no admin roles.
5. Tried signing into his account in an Incognito window to confirm Entra ID actively blocked access.

*(Panels: Disabled Account Settings | Empty Groups Tab | Blocked Sign-In Test)*
![Omar Farooq Leaver and Lockout Proof](2.%20JML%20Lifecycle%20and%20Audit%20Logs/images/03_leaver_omar_disabled.jpg)

### 4. Audit Logs (7-Day Free Retention)
Captured the Entra ID **Audit logs** showing timestamped records for the new user creation, attribute edits, session revocation, account disablement, and group updates. Failed login attempts go to Sign-in logs rather than Audit logs, which is why the blocked login screenshot is included in Section 3 above.

![Entra ID JML Audit Logs](2.%20JML%20Lifecycle%20and%20Audit%20Logs/images/04_jml_audit_logs.jpg)

---

## 3. OIDC Single Sign-On (SSO) App Integration

Connected a custom web application to **Microsoft Entra ID Free** using OpenID Connect (OIDC) to test federated sign-in, strict user assignment, and unauthorized access blocking without relying on paid SaaS SSO plans.

*(Why OIDC instead of SAML: third-party SaaS apps like Slack, Atlassian, and Zoho usually lock SAML SSO behind paid plans or short free trials. Entra ID Free itself supports SSO, so I used OIDC with Microsoft's free `jwt.io` token viewer as the relying party. It's free, does not expire, and shows the decoded ID token claims directly after sign-in.)*

### 1. App Registration and Access Boundary
1. **Registered the app:** Under **Entra ID > App registrations > New registration**, created **`Kestrel-OIDC-SSO-Portal`** as a single-tenant app (`Accounts in this organizational directory only`) so external Microsoft accounts cannot sign in. Set the Web Redirect URI to `https://jwt.io`.
2. **Enabled ID tokens:** Under **Authentication**, checked **ID tokens (used for implicit and hybrid flows)** and saved. Kept the `Application (client) ID` and `Directory (tenant) ID` in a local note for testing and out of this repo.
3. **Declared API permissions and granted admin consent:** Under **API permissions > Add a permission > Microsoft Graph > Delegated permissions**, added **`openid`**, **`profile`**, and **`email`**, then clicked **Grant admin consent for Kestrel Logistics Ltd.** I make a point of doing this properly rather than skipping past it: explicitly listing the scopes keeps documentation clear and enforces least privilege (anyone auditing the app can see the exact data it requests), and granting admin consent removes unexpected consent prompts for assigned users while showing the app was formally approved.
4. **Locked down access on the Enterprise App:** Opened **Entra ID > Enterprise applications > All applications > Kestrel-OIDC-SSO-Portal > Properties** and switched **Assignment required?** to **Yes** so unapproved staff are blocked by default.
5. **Assigned users directly:** Because group-based Enterprise App assignments require Entra ID P1, under **Users and groups > Add user/group** I assigned **Aisha Lawal** (IT) and **Samuel Ade** (IT) individually and left **Sade Ogunyemi** (Finance) unassigned to test least privilege later on.

*(Panels: App Authentication / ID Tokens | API Permissions with Admin Consent | Assignment Required Enabled | Directly Assigned Users)*
![OIDC App Setup and User Assignments](3.%20OIDC%20SSO%20App%20Integration/images/01_sso_app_setup.jpg)

### 2. Live SSO Tests: Allowed vs. Blocked User
Grabbed the **OAuth 2.0 authorization endpoint (v2)** from the app's **Overview > Endpoints** page in Entra ID and followed `jwt.io` test redirect flow using my `client_id` and the `openid profile email` scopes:

- **Allowed user (`Aisha Lawal`):** Authenticated through Entra ID and landed on `jwt.io` with a live decoded ID token containing her user claims (`name`, `preferred_username`, and tenant/token metadata). The raw JWT string and sensitive identifiers are redacted in the screenshot.
- **Unassigned user (`Sade Ogunyemi`):** Entered valid directory credentials, but Entra ID rejected access with **`AADSTS50105`** because she is not assigned to the application.

*(Left: Decoded OIDC Token on jwt.io | Right: AADSTS50105 Blocked Sign-In)*
![OIDC Token and Blocked Access Test](3.%20OIDC%20SSO%20App%20Integration/images/02_sso_token_and_blocked_user.jpg)

### 3. Sign-In Log Verification
Waited a few minutes after running both tests, then opened **Entra ID > Monitoring & health > Sign-in logs** to confirm both outcomes were recorded properly: `Success` for Aisha Lawal and `Failure` (error code `50105`) for Sade Ogunyemi.

![SSO Sign-In Logs](3.%20OIDC%20SSO%20App%20Integration/images/03_sso_signin_logs.jpg)

---

## 4. Q4 2026 User Access Review

Simulated a manual quarterly User Access Review (UAR) covering **40 accounts** across Finance, HR, IT, and Unassigned services. Built in a spreadsheet because automated Access Reviews require paid Entra ID P2 / Identity Governance licenses.

**Workbook:** [Open `4. Q4 2026 User Access Review` folder](4.%20Q4%202026%20User%20Access%20Review/)

### Key Findings Summary
- **Total Accounts Reviewed:** 40 (35 FTE, 4 Contractor, 1 Service/Orphan)
- **Clean (No Issues):** 33 (82.5%)
- **Flagged Accounts:** 7 (17.5%)
- **Findings Breakdown:** 2 Stale Mover Access | 2 Expired Contractor | 1 Excessive Privilege | 1 Missing Justification | 1 Orphaned Account
- **Risk Breakdown:** 3 Critical | 3 High | 1 Medium | 33 Low
- **Required Actions:** 6 Remove | 1 Escalate | 0 Modify

| Department | Total | Clean | Flagged |
| :--- | :---: | :---: | :---: |
| Finance | 12 | 10 | 2 |
| HR | 12 | 9 | 3 |
| IT | 15 | 14 | 1 |
| Unassigned | 1 | 0 | 1 |

### Workbook Tabs
1. **`01_Executive_Summary`** — Dynamic `COUNTIF` / `COUNTIFS` rollups across findings, risk ratings, departments, and account types.
2. **`02_Access_Review_Data`** — Full 40-account review log with dropdown validations, findings, risk ratings, decisions, action owners, and remediation rationales.
3. **`03_Remediation_Tracker`** — Prioritized ticket register (`REM-001` to `REM-007`) mapped to SLAs (24 hours Critical, 48 hours High, 5 business days Medium) and status tracking.

---

## Free-Tier Limits

Everything in this repo is built on Microsoft Entra ID Free ($0). Features that require paid P1 or P2 licenses are not included here, such as dynamic groups, scoped Administrative Units, Conditional Access policies, Self-Service Password Reset (SSPR), group-based Enterprise App assignments, PIM, and automated Access Reviews.
