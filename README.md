# ServiceNow & ITSM: Automated Employee Onboarding & IT Asset Request Portal

> **Case Study & Workflow Architecture** — Designed by **Sundram Singh Chandel**  
> Built to bridge **ServiceNow CSA platform fundamentals** (Service Catalog, UI Policies, Flow Designer, ACLs, Reporting) with **real-world enterprise IT Support & Admin workflows** (Windows, Active Directory, M365, Intune, and SLA management).

---

## 1. Business Problem & Context
In many organizations, new-hire onboarding requests arrive through scattered emails, chats, or generic tickets. This leads to:
- **Delayed Day-1 readiness** (missing laptops, email, or Active Directory access).
- **Poor visibility** for HR and managers into whether IT or Asset teams are still working on a request.
- **Security & compliance gaps** when unauthorized staff view sensitive HR/asset notes or grant access without formal approval.

**Goal:** Design a single, self-service **Employee Onboarding & IT Asset Request** portal in ServiceNow that automates approvals, routes parallel fulfillment tasks to the right teams, enforces role-based access, and tracks SLA compliance.

---

## 2. End-to-End Workflow Architecture

[HR / Hiring Manager]
  └── [Service Catalog Request: "New Hire IT Onboarding"] (Dynamic fields via UI Policies)
        └── [Automated Approval — Hiring Manager]
              ├── Rejected → Close Request & Notify Requester
              └── Approved → [Flow Designer Triggers Parallel Fulfillment Tasks]
                    ├── Task 1 (IT Asset Team): Laptop Provisioning & Intune Enrollment
                    ├── Task 2 (IAM / Service Desk): Active Directory, M365 & Role Access
                    └── Task 3 (IT Security / Admin): VPN / MFA Setup (if Remote/Hybrid)
                          └── [Wait for All Tasks to Close]
                                └── [Auto-Close Request (RITM/REQ) + Welcome Summary Email]

---

## 3. Service Catalog Item Design (`sc_cat_item`)

### Key Form Variables
| Variable Name | Field Type | Purpose |
| :--- | :--- | :--- |
| `new_hire_name` | Single Line Text | Full legal name of the employee |
| `department` | Select Box | IT, Finance, Operations, Sales, HR |
| `work_mode` | Select Box | On-site, Hybrid, Remote |
| `start_date` | Date | Target Day-1 readiness date |
| `hiring_manager` | Reference (`sys_user`) | Auto-routes approval to the right manager |
| `laptop_type` | Select Box | Standard Windows Laptop, High-Performance Workstation, MacBook |
| `access_bundle` | List Collector | M365, Active Directory, Teams, VPN, Internal ERP |
| `hr_notes` | Multi-Line Text | Sensitive onboarding context (restricted via ACL) |

### Dynamic Form Logic (UI Policies & Client Scripts)
- **Remote / Hybrid Rule:** If `work_mode` is *Remote* or *Hybrid*, automatically make **`vpn_mfa_required`** visible and mandatory.
- **Workstation Approval Rule:** If `laptop_type` is *High-Performance Workstation*, display a justification field for cost-center approval.
- **Date Validation:** Prevent submitting a `start_date` in the past.

---

## 4. Flow Designer Automation Logic (No-Code)
- **Trigger:** Service Catalog (`New Hire IT Onboarding` submitted).
- **Step 1 – Approval:** Ask for Approval from `hiring_manager` variable.
- **Step 2 – Conditional Branch:**
  - If **Rejected**: Update RITM state to *Closed Incomplete* and send email notification to requester.
  - If **Approved**: Create **parallel Catalog Tasks (`sc_task`)**:
    1. **IT Asset Team:** Image device, enroll in Microsoft Intune, assign asset tag, prepare shipping/handover.
    2. **IAM / Service Desk:** Create Active Directory account, assign M365 license, add department security groups.
    3. **Security / Admin (conditional):** Provision VPN profile and enforce MFA policy.
- **Step 3 – Completion:** Once all `sc_task` records are closed complete, automatically close the parent Request Item (`RITM`) and send a confirmation email with Day-1 instructions.

---

## 5. Role-Based Access Control (ACL) & Security
To protect sensitive employee and asset information:
- **`hr_notes` field (Read/Write ACL):** Restricted strictly to `hr_fulfiller` and `it_admin` roles; hidden from general requesters and standard fulfillers.
- **Asset Serial Number & Cost Center fields:** Read-only for standard `itil` users; editable only by `asset_manager` / `it_admin`.
- **Approval Records:** Locked so only the assigned approver or an admin delegate can approve/reject.

---

## 6. Reporting & SLA Dashboard Metrics
Built to give IT leadership instant visibility into onboarding performance:
- **Open Onboarding Requests by Department** (Bar Chart)
- **Average Fulfillment Time vs. Target SLA** (3 business days prior to `start_date`)
- **Pending Approvals Aging > 24 Hours** (Single Score / Action List)
- **Completed Onboardings This Month** (Trend Report)

---

## 7. Skills Demonstrated
- **ServiceNow / ITSM:** Service Catalog, UI Policies, Flow Designer, Catalog Tasks (`sc_task`), RBAC/ACLs, Reporting & SLAs
- **IT Support & Admin:** Active Directory, Microsoft 365, Windows & Endpoint Provisioning (Intune), MFA/VPN Onboarding
- **Documentation & Design:** Translating real-world enterprise Service Desk operations into clean, repeatable, auditable workflows

---

## About the Author
**Sundram Singh Chandel** — IT Support & ServiceNow/ITSM professional with 1+ year of enterprise experience at HCLTech (supporting Stanley Black & Decker) across ServiceNow, Windows, Active Directory, M365, and endpoint support.  
[LinkedIn](https://www.linkedin.com/in/sundram-singh-1270892a5/)
