<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=rect&height=6&color=0:0D1117,50:0078D4,100:0D1117">
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=rect&height=6&color=0:FFFFFF,50:0078D4,100:FFFFFF">
  <img alt="" width="100%" src="https://capsule-render.vercel.app/api?type=rect&height=6&color=0:FFFFFF,50:0078D4,100:FFFFFF">
</picture>

<h1 align="center">Guilherme Siqueira</h1>

<p align="center"><b>IAM &amp; Identity Security | Microsoft Entra ID | Zero Trust</b></p>

<p align="center">
  <a href="https://www.linkedin.com/in/guilherme-siqueira7/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0078D4?style=flat-square"></a>
  <a href="mailto:guilhermesiqueira2@icloud.com"><img alt="Email" src="https://img.shields.io/badge/Email-0078D4?style=flat-square"></a>
  <img alt="Cambridge, MA" src="https://img.shields.io/badge/Cambridge%2C%20MA-30363D?style=flat-square">
</p>

<p align="center">
  IT Service Desk professional moving into Identity and Access Management.<br>
  B.S. IT, Cybersecurity (Fisher College, 2026) · SC-900 · Bilingual Portuguese / English · building toward IAM Engineering and Cloud Security.
</p>

<br>

## Current focus

- **JML automation in Entra ID:** joiner, mover and leaver processing with PowerShell and Microsoft Graph
- **SC-300 preparation:** Identity and Access Administrator, exam target January 2027
- **Zero Trust access:** Conditional Access policies and Privileged Identity Management (PIM)

<br>

## Featured project

### [entra-jml-automation](https://github.com/ggrochevski/entra-jml-automation) &nbsp; ![In Progress](https://img.shields.io/badge/In%20Progress-0078D4?style=flat-square)

PowerShell + Microsoft Graph tool for joiner, mover and leaver (JML) processing in Microsoft Entra ID from an HR CSV feed. Lab tenant only.

- **Designed to work from desired state:** each HR row plus a department access map defines what a user should have; the tool compares that with Entra and changes only what differs
- **Designed for group-based access and licensing:** department, app and license groups assigned from a single access map
- **Designed with a safe leaver flow:** disable the account, revoke sessions, remove access groups, keep the user object for audit
- **Designed with guardrails:** app-only certificate auth, input validation, a protected-account skip list, and a JSON run log with no passwords as audit evidence

[Progress and build notes in the repo →](https://github.com/ggrochevski/entra-jml-automation)

<br>

## Roadmap

| Project | What it shows | Status |
|---|---|---|
| Zero Trust Baseline | Conditional Access policy baseline and just-in-time admin roles with PIM | Soon |
| Okta ↔ Entra + SCIM | Federation between identity providers and automated SCIM provisioning | Soon |
| Non-Human Identity Governance | Ownership, permissions and credential hygiene for service principals and app registrations | Soon |
| Access-Review Copilot | AI agent that helps reviewers spot stale or excessive access | Soon |
| Secure MCP Gateway | Governing AI agent access to apps with Okta Cross App Access | Soon |

<br>

## Tech stack

| | |
|---|---|
| **Identity** | ![Entra ID](https://img.shields.io/badge/Entra%20ID-30363D?style=flat-square) ![Active Directory](https://img.shields.io/badge/Active%20Directory-30363D?style=flat-square) |
| **Automation** | ![PowerShell](https://img.shields.io/badge/PowerShell-30363D?style=flat-square) ![Microsoft Graph](https://img.shields.io/badge/Microsoft%20Graph-30363D?style=flat-square) |
| **Platform** | ![Azure](https://img.shields.io/badge/Azure-30363D?style=flat-square) ![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-30363D?style=flat-square) ![Windows Server](https://img.shields.io/badge/Windows%20Server-30363D?style=flat-square) |
| **ITSM** | ![ServiceNow](https://img.shields.io/badge/ServiceNow-30363D?style=flat-square) |

<br>

## Certifications

| Certification | Status |
|---|---|
| SC-900 · Microsoft Security, Compliance, and Identity Fundamentals | ✅ Certified |
| SC-300 · Microsoft Identity and Access Administrator | 🔄 In preparation (exam target Jan 2027) |
| AZ-104 · Microsoft Azure Administrator | 📅 Planned |

<br>

<p align="center">
  <a href="https://www.linkedin.com/in/guilherme-siqueira7/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0078D4?style=flat-square"></a>
  <a href="mailto:guilhermesiqueira2@icloud.com"><img alt="Email" src="https://img.shields.io/badge/Email-0078D4?style=flat-square"></a>
  <br>
  <sub>All projects are lab environments built for learning and demonstration.</sub>
</p>
