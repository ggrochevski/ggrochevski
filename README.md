# Hi, I'm Guilherme 

**IAM & Identity Security | B.S. Information Technology, Cybersecurity **

I build and document hands-on identity and security labs that simulate real enterprise environments — from on-prem Active Directory to hybrid Microsoft Entra ID deployments. I'm pursuing IAM Analyst and IT roles where I can help organizations design, manage, and secure identity infrastructure.

📍 Boston, MA &nbsp;|&nbsp; 🔗 [LinkedIn](https://www.linkedin.com/in/guilherme-siqueira-3ab822ba/) &nbsp;|&nbsp; 

---

## 🔐 Focus Areas

- Identity & Access Management (IAM) — Active Directory, Microsoft Entra ID, AGDLP, RBAC
- Hybrid Identity — Entra Connect Sync, Conditional Access, Zero Trust
- Endpoint Security & SIEM — Wazuh, Windows Security Event Logs, MITRE ATT&CK
- IT Support & Administration — ServiceNow, Endpoint Central, JAMF, Duo MFA, PowerShell

---

## 🛠️ Tech Stack

**Identity & Directory**

![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat&logo=microsoft&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Azure AD](https://img.shields.io/badge/Azure%20AD-0089D6?style=flat&logo=microsoftazure&logoColor=white)
![Kerberos](https://img.shields.io/badge/Kerberos-003366?style=flat&logoColor=white)
![Duo MFA](https://img.shields.io/badge/Duo%20MFA-6DB33F?style=flat&logoColor=white)

**SIEM & Security**

![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat&logo=elasticsearch&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat&logo=opensearch&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-CC0000?style=flat&logoColor=white)
![BloodHound](https://img.shields.io/badge/BloodHound-CC0000?style=flat&logoColor=white)
![CrackMapExec](https://img.shields.io/badge/CrackMapExec-333333?style=flat&logoColor=white)
![Impacket](https://img.shields.io/badge/Impacket-4B0082?style=flat&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat&logo=kalilinux&logoColor=white)

**Scripting & Administration**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Windows Server](https://img.shields.io/badge/Windows%20Server%202019-0078D6?style=flat&logo=windows&logoColor=white)

**ITSM & Endpoint Management**

![ServiceNow](https://img.shields.io/badge/ServiceNow-62D84E?style=flat&logo=servicenow&logoColor=black)
![JAMF](https://img.shields.io/badge/JAMF-FC4C02?style=flat&logo=jamf&logoColor=white)
![ManageEngine](https://img.shields.io/badge/ManageEngine-E8252A?style=flat&logoColor=white)

---

## 📁 Featured Projects

### 🔷 [Hybrid IAM Lab — Active Directory + Microsoft Entra ID](https://github.com/ggrochevski/IAM-Hybrid-Identity-Lab)

Enterprise-style hybrid identity environment built from scratch — then analyzed for identity-based security risks using BloodHound and validated end-to-end.

- On-prem AD DS with custom OU structure, AGDLP authorization model, and Kerberos authentication
- Hybrid identity sync via **Entra Connect Sync** — AD as source of truth
- **Conditional Access** policies enforcing MFA, device trust, and risk-based controls
- **BloodHound** identified a privilege escalation path from standard user → Domain Admin via misconfigured delegated permissions (`GenericWrite` / `ForceChangePassword`)
- Attack path validated with **CrackMapExec** (auth) and **Impacket secretsdump** (credential access)

`Active Directory` `Microsoft Entra ID` `Entra Connect` `Conditional Access` `BloodHound` `CrackMapExec` `Impacket` `PowerShell` `RBAC` `Zero Trust`

---

### 🔶 [SIEM Detection Lab — Wazuh](https://github.com/ggrochevski/Siem-Detection-Lab-Wazuh)

Functional SOC detection lab monitoring a Windows 11 endpoint with Wazuh SIEM.

- Collected and correlated Windows Security Event IDs: **4624, 4625, 4688**
- Detected brute-force authentication pattern followed by PowerShell execution
- Mapped findings to **MITRE ATT&CK**: T1110 (Brute Force), T1059.001 (PowerShell)
- Investigated using OpenSearch Dashboards with parent-child process analysis

`Wazuh` `OpenSearch` `Windows Event Logs` `MITRE ATT&CK` `PowerShell` `SIEM`

---

## 🎓 Certifications

| Cert | Status |
|---|---|
| Microsoft SC-900 (Security Fundamentals) | 🔄 In Progress |
| Microsoft SC-300 (Identity Administrator) | 🔄 In Progress |

---

## 💼 Experience Highlights

- **IT Intern — Massachusetts State Treasurer's Office** · ServiceNow/ManageEngine ticketing (~200 tickets/month), OneDrive migration for 110+ staff, Duo MFA administration for 900+ campus users, VPN upgrades
- **IT Helpdesk — Hastings College** · 80+ endpoint deployments, hardware/software support, documentation

---

