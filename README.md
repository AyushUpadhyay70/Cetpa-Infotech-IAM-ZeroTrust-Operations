
# Cetpa Infotech – Enterprise IAM & Zero-Trust Operations

## Project Overview
This project simulates hands-on **Identity and Access Management (IAM)** operations performed during an internship for **Cetpa Infotech** (an IT training and development center). It demonstrates end-to-end identity lifecycle management (Joiner-Mover-Leaver), least-privilege Azure RBAC, Microsoft 365 user administration, Zero-Trust security controls, Microsoft Graph API querying, KQL audit monitoring, and ITSM ticket handling—all executed on a **₹0 cost Azure Pay-As-You-Go / Microsoft Entra ID Free** environment.

---

## Architecture Diagram
![Cetpa Infotech IAM Architecture](01-Architecture/cetpa-iam-architecture.png)

*(Editable Draw.io source file available in `01-Architecture/cetpa-iam-architecture.drawio`)*

---

## Tools & Technologies Used
* **Identity & Access:** Microsoft Entra Admin Center (Entra ID), Microsoft 365 Admin Center, Azure Portal (RBAC)
* **Security & Governance:** Security Defaults (MFA & Legacy Auth Block), Conditional Access (Policy-as-Code JSON)
* **Automation & Querying:** Microsoft Graph Explorer (REST API / JSON), Kusto Query Language (KQL)
* **Monitoring & Operations:** Azure Log Analytics Workspace, Entra Audit & Sign-In Logs, ServiceNow-style ITSM Tracker (Excel/Calc)
* **Documentation & Design:** Draw.io, Git, GitHub (Ubuntu Linux)

---

## Repository Structure & Evidence

| Folder | Description | Key Artifacts |
|---|---|---|
| `01-Architecture/` | High-level IAM & Zero-Trust architecture for Cetpa Infotech | `cetpa-iam-architecture.png`, `.drawio` |
| `02-Identity-Lifecycle-JML/` | Bulk onboarding via CSV, Security Groups, Azure RBAC (`Reader`), M365 view | `cetpa-bulk-users.csv` (redacted), 4 portal screenshots |
| `03-ZeroTrust-and-Governance/` | Security Defaults enforcement + Production-ready Conditional Access JSON template | `CA01-Require-MFA-Interns-Template.json`, screenshot |
| `04-Automation-and-KQL/` | Microsoft Graph API outputs, KQL security queries, exported Audit & Sign-in CSVs | `graph-api-outputs.md`, `kql-security-queries.kql`, CSV exports, screenshots |
| `05-ITSM-Ticket-Operations/` | Realistic ServiceNow-style JML, MFA reset, and access request ticket log | `cetpa-iam-tickets.xlsx` |

---

## Implementation
* **Implement Identities in Microsoft Entra ID:** Bulk user provisioning (CSV), Security Groups (`GRP-Cetpa-Trainers`, `GRP-Cetpa-IT-Support`), and Break-Glass emergency account setup.
* **Implement Authentication & Access Management:** Security Defaults (enforcing MFA and blocking legacy authentication), Azure RBAC least-privilege assignment (`Reader` on `RG-Cetpa-IAM-Lab`), and Conditional Access Policy-as-Code design (`CA01-Require-MFA-Interns-Template.json`) prepared for Entra ID P1/P2 rollout.
* **Plan & Implement Workload/API & Monitoring:** Microsoft Graph API (`GET /users`, `/groups`, `/directoryRoles`) for identity reporting, plus KQL queries and CSV log exports (`AuditLogs`, `SigninLogs`, `AzureActivity`) for failed login and change tracking.
* **IAM Operations & Governance:** End-to-end JML (Joiner-Mover-Leaver) ticket tracking aligned with ITSM workflows.

---

## Implementation Note (Zero-Cost Lab Transparency)
To keep lab execution at ₹0 cost on a standard Azure Pay-As-You-Go subscription (Entra ID Free tier), live MFA enforcement was configured via **Security Defaults**, while enterprise P1/P2 controls (Conditional Access) are documented as **Policy-as-Code JSON** ready for deployment. All lab resources were cleaned up post-documentation, with full configurations, logs, and screenshots preserved in this repository.

