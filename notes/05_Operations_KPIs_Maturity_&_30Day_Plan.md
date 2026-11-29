# E. Operations, KPIs, Maturity Model & 30-Day Plan

## 12. Continuous Operations & Security KPIs
- **Daily (2–5 min):** Account alerts, critical updates, unusual behavior.
- **Weekly (15 min):** OS/app updates, connected devices audit, backups.
- **Monthly (30–45 min):** Account sessions & OAuth, Router, Tokens, Asset/Risk Register.
- **Quarterly (60–90 min):** Restore test, Trust Zones review, Incident Tabletop exercise.

### Security KPIs
- **Critical accounts with MFA/Passkeys:** 100%
- **Known assets inventoried:** 100%
- **Disk encryption on primary devices:** 100%
- **Unreviewed high/critical risks:** 0
- **Engagements with signed authorization:** 100%
- **Backup restore test:** Monthly (file) / Quarterly (broad)
- **Secrets remaining after engagement:** 0

---

## 13. Maturity Model
- **L0 — Unmanaged:** No inventory or register; unhardened accounts and devices.
- **L1 — Baseline:** MFA, updates, encryption, Firewall, backups.
- **L2 — Segmented:** Trust Zones separated, isolated lab, separated secrets.
- **L3 — Monitored & Recoverable:** Periodic reviews, alerts, IR plan, tested restores.
- **L4 — Validated & Adaptive:** Regular testing and continuous risk-based improvement.

---

## 15. Practical 30-Day Implementation Plan
| Period | Outcome | Execution Tasks |
| :--- | :--- | :--- |
| **Days 1–3** | Establish Visibility | Inventory devices, accounts, router; classify data; identify critical accounts |
| **Days 4–7** | Harden Identity | Unique passwords; MFA/Passkeys; backup keys; Recovery Codes; audit Sessions |
| **Days 8–12** | Harden Endpoints | Updates; encryption; Firewall; Standard User; screen lock; Find My on phone |
| **Days 13–17** | Harden Network | Update router; change admin; WPA2/3; disable Remote Admin/WPS/UPnP; Guest Network |
| **Days 18–22** | Harden Lab | Separate VM; disable Shared Clipboard/Folders; check Network Mode; isolate client secrets |
| **Days 23–26** | Backup & IR | Encrypted Offline backup; restore test; emergency contacts; fill Incident Playbooks |
| **Days 27–30** | Validate | Simulated compromised account drill; isolated device drill; review Trust Zones; update Risk Register |

---

## 16. Official References
1. NIST Cybersecurity Framework (CSF) 2.0 (Feb 2024)
2. NIST SP 800-61 Rev. 3 (Apr 2025)
3. NIST SP 800-63B-4 (Jul 2025)
4. CIS Critical Security Controls v8.1
5. CISA Secure Our World
6. NSA — Best Practices for Securing Your Home Network (2023)
7. OWASP Web Security Testing Guide
