# A. Governing Rules, Charter, Threat Model & Trust Zones

> **Governing Principle:** Assume any single layer can fail, and design the system so that a breach in one layer does not collapse the entire ecosystem.

## Non-Negotiable Rules
- Never test any system, device, or account without clear ownership or explicit written authorization from the rightful authority, with a defined scope and Rules of Engagement (RoE).
- Do not treat a device's presence on your home network as permission to test it. Family members' devices require their consent or appropriate guardian/owner authorization.
- Do not use your personal device or family network as a client testing platform without proper risk assessment and approval; use a dedicated, approved path.
- Never upload client data, evidence files, or secrets to AI tools or cloud services not approved by the client.
- Never perform Hack Back, retaliation, or counter-intrusion. When suspicious activity occurs, stop, contain, and report.
- Never assume a VPN makes activity anonymous or secure, or that it replaces authorization or network isolation.
- Never treat a VM Snapshot as a Backup, nor cloud file syncing as an independent backup.

---

## 1. Charter & Scope

### 1.1 Assets Protected by This Framework
| Domain | Example Assets | Desired Outcome |
| :--- | :--- | :--- |
| **D1 — Identity & Accounts** | Primary email, Password Manager, MFA, Cloud, GitHub, Social Media | Prevent identity takeover and limit the blast radius of a single compromised account |
| **D2 — Personal Devices** | Windows/Linux, Phone, External Drives, USB | Data confidentiality, device integrity, and recoverability |
| **D3 — Home Network** | Router, Wi-Fi, DNS, DHCP, IoT devices, Printer | Prevent unauthorized access and lateral movement between devices |
| **D4 — Family** | Family members' phones, devices, and accounts | Protect privacy and reduce fraud and compromise risk |
| **D5 — Testing Environment** | Kali/VMs, Tools, Scripts, Browser Profiles, API Tokens | Contain testing and isolate tools/secrets from personal life |
| **D6 — Clients** | Credentials, Scope, Evidence, Reports, Findings | Protect confidentiality, honor contracts, and minimize retention |

### 1.2 Crown Jewels (Highest-Sensitivity Assets)
- Primary email and its recovery channels.
- Password Manager, recovery keys, and Hardware Security Keys.
- Developer, Cloud, and GitHub accounts, project secrets, `.env` files, and API Tokens.
- Primary workstation used to manage accounts and work, plus backups.
- Client data, testing evidence, and client-provided credentials.

### 1.3 Data Classification
| Classification | Examples | Handling Rules |
| :--- | :--- | :--- |
| **Public** | Published materials, public portfolio | May be published after verifying ownership and ensuring no internal data is exposed |
| **Internal** | Personal notes, non-sensitive configs | Restricted access; do not publish unnecessarily |
| **Confidential** | Private correspondence, personal data, internal diagrams | Encryption, least privilege, limited sharing |
| **Restricted** | Client Credentials, Tokens, sensitive evidence, private keys | Encrypted & isolated storage, least privilege, no unnecessary copies, delete per contract |

---

## 2. Threat Model & Risk Assessment

### 2.1 Attack Paths to Break
| Attack Path | Potential Impact | Core Controls |
| :--- | :--- | :--- |
| Phishing → Email → Account Recovery | Broad digital identity takeover | Passkeys/FIDO2, MFA, hardened recovery email, session/forwarding audits |
| Weak Router → Home Device → Work Device | Lateral movement across trusted devices | Firmware updates, disable Remote Admin, network segmentation, Firewall |
| Malicious Tool/Package → VM → Host/Secrets | Secret or client data exfiltration | Official sources, signature/Hash verification, disable shared folders & clipboard |
| Stolen Device → Open Session / Unencrypted Disk | Access to files and accounts | Full-disk encryption, auto-lock, session revocation, Remote Lock/Wipe |
| Compromised Family Device → Shared Accounts/Devices | Data leak or internal network spread | Separate network, independent accounts, MFA, blame-free support plan |

### 2.2 Risk Scoring (`Risk Score = Likelihood × Impact`, 1–5)
- **1–4 (Low):** Accept with monitoring or address during routine maintenance.
- **5–9 (Medium):** Assign an action, owner, and review date.
- **10–15 (High):** Remediate with clear priority or reduce exposure immediately.
- **16–25 (Critical):** Halt affected activity/access until remediated or formally accepted with documented approval.

---

## 3. Trust Zones & Isolation Architecture
| Zone | Contents | Access Policy |
| :--- | :--- | :--- |
| **Personal Zone** | Personal device, accounts, and files | Direct internet/service access; do not host unnecessary tools/services |
| **Family Zone** | Family members' devices | No admin access to Personal/Pentest; file sharing only with explicit permission |
| **Pentest Zone** | Kali, VMs, and testing tools | Block access to Personal/Family by default; allow only approved paths |
| **IoT / Guest** | TVs, cameras, guests, smart devices | Internet-only where possible; no access to files or admin panels |
| **Client Engagement** | Testing connection and client data | Dedicated path, client-specific data, temporary privileges, logged & wiped |
