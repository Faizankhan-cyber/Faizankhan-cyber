<div align="center">

<img src="./assets/faizan-animated-banner.svg" width="100%" alt="Faizan Khan — Cloud Infrastructure & Security Builder | Azure · Entra ID · Zero Trust" />

<br/><br/>

<a href="https://faizankhank.vercel.app"><img src="https://img.shields.io/badge/EXPLORE_PORTFOLIO-0878C9?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/faizan-khan-khaleel"><img src="https://img.shields.io/badge/CONNECT_ON_LINKEDIN-155E91?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:faizankhanex@gmail.com"><img src="https://img.shields.io/badge/EMAIL_ME-167C80?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br/><br/>

<a href="https://learn.microsoft.com/api/credentials/share/en-us/FaizanKhanKhaleel-1618/40E9FFCA8136FE18?sharingId=8E452CCC72BB601C"><img src="https://img.shields.io/badge/MICROSOFT_CERTIFIED-AZ--900-10B981?style=flat-square&logo=microsoft&logoColor=white" alt="AZ-900 Certified" /></a>
<a href="https://learn.microsoft.com/en-us/users/faizankhankhaleel-1618/credentials/69f9fef53535b00b"><img src="https://img.shields.io/badge/MICROSOFT_CERTIFIED-SC--900-10B981?style=flat-square&logo=microsoft&logoColor=white" alt="SC-900 Certified" /></a>
<img src="https://img.shields.io/badge/FOCUS-AZURE_CLOUD_SECURITY-0878C9?style=flat-square" alt="Focus: Azure Cloud Security" />
<img src="https://img.shields.io/badge/CORE-IDENTITY_%26_GOVERNANCE-168C83?style=flat-square" alt="Core: Identity and Governance" />
<img src="https://img.shields.io/badge/LOCATION-BENGALURU,_INDIA-455A70?style=flat-square" alt="Based in Bengaluru, India" />

</div>

---

## 👋 About Me

I'm a **BCA student at SSMRV Degree College, Bengaluru**, pursuing an **Advanced Diploma in Cloud Architecture and Cybersecurity**. My primary focus is designing and hardening **Microsoft Azure** infrastructure, identity governance, and security-minded web workloads.

> **My engineering approach:** *Understand the threat → Architect least-privilege controls → Test & validate → Document the proof → Improve it.*

<table>
<tr>
<td width="50%" valign="top">

**🌐 Network & Workload Isolation**  
*How should cloud networks and workloads be separated?*  
Applied through segmented Azure VNets, public/private subnet design, restrictive NSG rules, Nginx TLS reverse-proxying, and hardened Ubuntu hosts.

</td>
<td width="50%" valign="top">

**🔐 Identity & Least-Privilege Access**  
*How do identities access resources without over-permissioning?*  
Applied through Microsoft Entra ID security groups, scoped Azure RBAC assignments, and System-Assigned Managed Identities.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🗝️ Secret Hygiene & Zero Hardcoded Keys**  
*How should applications handle secrets safely?*  
Applied by centralizing secrets in Azure Key Vault and authenticating workloads via Managed Identity (`DefaultAzureCredential`) instead of static `.env` keys.

</td>
<td width="50%" valign="top">

**🛡️ Early Misconfiguration & AppSec Checks**  
*How can policy violations and threats be caught early?*  
Applied through Azure Policy guardrails, declarative Terraform configurations, Checkov static security scans, and strict input/URL validation.

</td>
</tr>
</table>

---

## 🚀 Featured Projects

I use hands-on projects to solve practical infrastructure and security challenges, validate configurations, and document working proof—including architecture diagrams, portal/CLI verification, and troubleshooting notes.

<table>
<tr>
<td width="50%" valign="top">

<h3>☁️ <a href="https://github.com/Faizankhan-cyber/togetherly-azure-platform">Togetherly Azure Platform</a></h3>
<code>Flagship Cloud Engineering</code> · <code>v1.0.0 & v2.0.0 Released</code>

Versioned Azure cloud engineering project hosting and hardening the Togetherly Workforce workload using a **build → verify → document → decommission** lifecycle.

- **V1 (Infrastructure & Hosting):** Azure VNet/subnet segmentation, NSG perimeter rules, Ubuntu 24.04 VM, Nginx with Let's Encrypt TLS, and systemd Express API.
- **V2 (Identity & Governance):** System-Assigned Managed Identity, Key Vault (`SecretClient` + VNet ACLs/service endpoint), scoped RBAC, `Project=Togetherly` Azure Policy (`8/8` compliant), and 26 sanitised evidence screenshots.

<p>
<img src="https://img.shields.io/badge/AZURE-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure" />
<img src="https://img.shields.io/badge/KEY_VAULT_%26_RBAC-173D5C?style=flat-square" alt="Key Vault & RBAC" />
<img src="https://img.shields.io/badge/AZURE_POLICY-168C83?style=flat-square" alt="Azure Policy" />
</p>

<a href="https://github.com/Faizankhan-cyber/togetherly-azure-platform"><img src="https://img.shields.io/badge/VIEW_ARCHITECTURE_%26_EVIDENCE-0F172A?style=flat-square&logo=github&logoColor=white" alt="View Repo" /></a>

</td>
<td width="50%" valign="top">

<h3>🔐 <a href="https://github.com/Faizankhan-cyber/microsoft-entra-id-azure-rbac-standalone">Entra ID & Azure RBAC Lab</a></h3>
<code>Identity & Access Management</code> · <code>Terraform + Checkov</code>

Hands-on IAM and Infrastructure-as-Code lab built around repeatable identity provisioning and automated static policy checks, applying SC-900 security principles.

- Microsoft Entra ID test users and security groups (`Cloud-Developers`, `Security-Team`, `Cloud-Administrators`)
- Group-based, least-privilege Azure RBAC role assignments validated at resource-group scope
- Declarative infrastructure in **Terraform (HCL)** with **Checkov** scanning (`CKV2_AZURE_31` remediated; remaining findings documented)

<p>
<img src="https://img.shields.io/badge/ENTRA_ID-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Entra ID" />
<img src="https://img.shields.io/badge/TERRAFORM-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
<img src="https://img.shields.io/badge/CHECKOV-111827?style=flat-square&logo=checkov&logoColor=white" alt="Checkov" />
</p>

<a href="https://github.com/Faizankhan-cyber/microsoft-entra-id-azure-rbac-standalone"><img src="https://img.shields.io/badge/VIEW_LAB_%26_TERRAFORM-0F172A?style=flat-square&logo=github&logoColor=white" alt="View Repo" /></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>👥 <a href="https://github.com/Rohith-Dev-01/togetherly-workforce">Togetherly Workforce</a></h3>
<code>Collaborative Full-Stack Platform</code> · <code>Security & Persistence Contributor</code>

Workforce intelligence platform built with **Team Weird Minds** (AMC Engineering College Hackathon) to match employees to projects by skills, experience, and workload.

- **My contributions:** led Phase 0 security remediation, hardened TinyFish URL/hostname validation, removed insecure demo/local fallbacks, persisted training & project state in **Supabase**, and tightened GitHub Actions CI.
- Built with React, TypeScript, Vite, Tailwind CSS, and Supabase (Auth, PostgreSQL RLS, Edge Functions).

<p>
<img src="https://img.shields.io/badge/REACT-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/TYPESCRIPT-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/SUPABASE-3ECF8E?style=flat-square&logo=supabase&logoColor=black" alt="Supabase" />
</p>

<a href="https://togetherly-tinyfish.vercel.app/"><img src="https://img.shields.io/badge/OPEN_LIVE_DEMO-167C80?style=flat-square&logo=vercel&logoColor=white" alt="Togetherly Workforce live demo" /></a>
<a href="https://github.com/Rohith-Dev-01/togetherly-workforce"><img src="https://img.shields.io/badge/CANONICAL_REPO-0F172A?style=flat-square&logo=github&logoColor=white" alt="Canonical Repo" /></a>

</td>
<td width="50%" valign="top">

<h3>🛡️ <a href="https://github.com/Faizankhan-cyber/ThreatLens">ThreatLens</a></h3>
<code>Digital Fraud Triage</code> · <code>SIH Internal Round</code>

Cybersecurity awareness and fraud triage web application developed with **Team Cloud Sentinals** (SSMRV College) to help users inspect suspicious indicators safely.

- Multi-format triage for suspicious URLs, SMS/chat messages, emails, screenshots, QR payloads, and phone numbers
- Guided, plain-language safe-response steps and prebuilt scam demo scenarios (phishing, UPI, KYC, delivery)

<p>
<img src="https://img.shields.io/badge/CYBERSECURITY-B91C1C?style=flat-square" alt="Cybersecurity" />
<img src="https://img.shields.io/badge/TYPESCRIPT-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/REACT-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
</p>

<a href="https://threatlens-project.vercel.app/"><img src="https://img.shields.io/badge/OPEN_LIVE_DEMO-167C80?style=flat-square&logo=vercel&logoColor=white" alt="ThreatLens live demo" /></a>
<a href="https://github.com/Faizankhan-cyber/ThreatLens"><img src="https://img.shields.io/badge/SOURCE_CODE-0F172A?style=flat-square&logo=github&logoColor=white" alt="Source Code" /></a>

</td>
</tr>
</table>

### 🧩 Additional Engineering Builds & Labs

| Project | Architecture & Scope | Stack |
| :--- | :--- | :--- |
| **[BountyVault](https://github.com/Faizankhan-cyber/bountyvault)** · **[Live Demo](https://bountyvault-project.vercel.app/)** | Full-stack bounty escrow prototype on **Algorand Testnet** handling bounty lifecycle, applicant workflows, dispute resolution, and **Pera Wallet** flows. | `TypeScript` `React 19` `Express 5` `SQLite` `Pera Wallet` |
| **[CACS (Bren's Jarvis)](https://github.com/Faizankhan-cyber/CACS)** | Interactive **Streamlit** assistant for college course registration, prerequisite evaluation, track recommendations, and live credit planning. | `Python` `Streamlit` |
| **[Secure Linux Web Server on Azure](https://github.com/Faizankhan-cyber/secure-linux-web-server-azure)** | Foundational AZ-900 Azure lab deploying an **Ubuntu 24.04 LTS** VM with VNet/subnet isolation, NSG rules (TCP 22/80), SSH key-only auth, and **Nginx**. | `Azure VNet` `NSG` `Ubuntu` `SSH` `Nginx` |
| **[Personal Portfolio](https://github.com/Faizankhan-cyber/portfolio)** · **[Live Site](https://faizankhank.vercel.app/)** | Terminal-inspired developer portfolio showcasing cloud labs, verified credentials, and engineering projects. | `React 19` `TypeScript` `Vite` |
| **[Cloud & Cyber Learning Journal](https://github.com/Faizankhan-cyber/cloud-cyber-learning)** | Structured study notes and commands for **AZ-900** and **SC-900** preparation. | `Markdown` `Azure` `Security` |

---

## 🧰 Technology Stack

### Cloud, Identity & Security Infrastructure

<p>
<img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure" />
<img src="https://img.shields.io/badge/Microsoft_Entra_ID-005A9E?style=for-the-badge&logo=microsoft&logoColor=white" alt="Entra ID" />
<img src="https://img.shields.io/badge/Azure_RBAC_%26_Policy-1E3A8A?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure RBAC & Policy" />
<img src="https://img.shields.io/badge/Azure_Key_Vault-0F172A?style=for-the-badge&logo=microsoftazure&logoColor=38BDF8" alt="Key Vault" />
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
<img src="https://img.shields.io/badge/Checkov_IaC_Scan-1F2937?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Checkov" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu" />
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx" />
</p>

### Programming, Databases & Application Development

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Node.js_%26_Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/Supabase_%26_PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=black" alt="Supabase & PostgreSQL" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

---

## 🏅 Certifications & Active Roadmap

<table>
<tr>
<td width="72%" valign="middle">

**Microsoft Certified: Azure Fundamentals**  
`AZ-900` · Microsoft · [Verify Credential](https://learn.microsoft.com/api/credentials/share/en-us/FaizanKhanKhaleel-1618/40E9FFCA8136FE18?sharingId=8E452CCC72BB601C)

</td>
<td width="28%" align="center" valign="middle">

<a href="https://learn.microsoft.com/api/credentials/share/en-us/FaizanKhanKhaleel-1618/40E9FFCA8136FE18?sharingId=8E452CCC72BB601C"><img src="https://img.shields.io/badge/PASSED-16845B?style=for-the-badge&logo=microsoft&logoColor=white" alt="Passed" /></a>

</td>
</tr>
<tr>
<td width="72%" valign="middle">

**Microsoft Certified: Security, Compliance, and Identity Fundamentals**  
`SC-900` · Microsoft · [Verify Credential](https://learn.microsoft.com/en-us/users/faizankhankhaleel-1618/credentials/69f9fef53535b00b)

</td>
<td width="28%" align="center" valign="middle">

<a href="https://learn.microsoft.com/en-us/users/faizankhankhaleel-1618/credentials/69f9fef53535b00b"><img src="https://img.shields.io/badge/PASSED-16845B?style=for-the-badge&logo=microsoft&logoColor=white" alt="Passed" /></a>

</td>
</tr>
<tr>
<td width="72%" valign="middle">

**Microsoft Certified: Azure Administrator Associate**  
`AZ-104` · Microsoft

</td>
<td width="28%" align="center" valign="middle">

<img src="https://img.shields.io/badge/IN_PROGRESS-BA812B?style=for-the-badge" alt="In Progress" />

</td>
</tr>
<tr>
<td width="72%" valign="middle">

**GitHub Foundations Certification** *(DataCamp course completed)*  
`GH-900` · GitHub / Microsoft

</td>
<td width="28%" align="center" valign="middle">

<img src="https://img.shields.io/badge/PLANNED-475569?style=for-the-badge" alt="Planned" />

</td>
</tr>
</table>

### Additional Training & Open Source

- **GirlScript Summer of Code (GSSoC 2026)** · Open-Source Contributor (May–Aug 2026)
- **Cisco Networking Academy** · Introduction to Cybersecurity
- **TryHackMe** · Pre-Security Learning Path
- **Deloitte Australia (Forage)** · Cyber Job Simulation
- **Abstream Technologies** · Linux System Engineering & Virtualization (CentOS VM) · Data Center & Cloud Fundamentals

<details>
<summary><strong>📌 Next Engineering & Certification Milestones (Click to expand)</strong></summary>
<br/>

- **Certifications:** Complete **AZ-104** administration labs & exam, with **GH-900** planned next.
- **Togetherly Azure Platform V3:** Rebuild the V1/V2 baseline declaratively with **Azure Bicep**, passwordless **GitHub Actions OIDC**, Azure Monitor/Log Analytics, and backup/patching runbooks.
- **Togetherly Azure Platform V4:** Add **Microsoft Sentinel**, KQL detection rules, and incident investigation playbooks.

</details>

---

<div align="center">

### Building Secure Azure Infrastructure. Verified by Design.

**Build thoughtfully · Verify every boundary · Secure by design**

<br/>

<a href="https://faizankhank.vercel.app">Portfolio</a> · <a href="https://www.linkedin.com/in/faizan-khan-khaleel">LinkedIn</a> · <a href="mailto:faizankhanex@gmail.com">Email</a>

</div>