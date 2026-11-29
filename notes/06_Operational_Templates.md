# 14. Operational Templates

## 14.1 Asset Register
| Asset ID | Device / Account | Owner | Location / Zone | Classification | OS / Version | MFA / Encryption | Last Review |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A-001 | | | | | | | |
| A-002 | | | | | | | |
| A-003 | | | | | | | |

---

## 14.2 Risk Register
| Risk ID | Scenario | L (1-5) | I (1-5) | Score | Action / Owner | Due Date / Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R-001 | | | | | | |
| R-002 | | | | | | |
| R-003 | | | | | | |

---

## 14.3 Pre-Engagement Gate
- [ ] Written authorization is valid and signed by the rightful authority.
- [ ] Scope, exclusions, testing windows, and source IPs are clear.
- [ ] Rules of Engagement, rate limits, and prohibited activities are approved.
- [ ] Emergency stop and escalation contact is available.
- [ ] Tools, VM, and network are updated and isolated as required.
- [ ] Client accounts are separated and least-privileged.
- [ ] Evidence storage is encrypted and isolated; retention/wipe policy is understood.
- [ ] Stop-testing plan for unexpected impact or out-of-scope discovery is clear.

- **Client Name:** ____________________
- **Engagement ID / Name:** ____________________
- **Authorized Tester:** ____________________
- **Testing Window:** ____________________
- **Emergency Contact:** ____________________
- **Approval Date:** ____________________

---

## 14.4 Incident Log
| Field | Details |
| :--- | :--- |
| **Incident ID / Date & Time** | |
| **Initial Indicator / Detection Source** | |
| **Affected Devices / Accounts** | |
| **Classification & Potential Impact** | |
| **Containment Actions & Timestamps** | |
| **Preserved Evidence & Location** | |
| **Who Was Notified & When** | |
| **Eradication & Recovery Actions** | |
| **Root Cause & Lessons Learned** | |

---

## 14.5 Exception Register
- **Unimplemented Control:** ____________________
- **Reason:** ____________________
- **Residual Risk:** ____________________
- **Risk Approver:** ____________________
- **Expiration / Review Date:** ____________________
- **Exception Revocation Condition:** ____________________

---

## 14.6 Monthly Review Checklist
- [ ] Review email/critical account sessions, MFA, and recovery methods.
- [ ] Review OAuth apps, API keys, and SSH tokens; revoke unused ones.
- [ ] Update OS, browsers, work tools, and router firmware.
- [ ] Review network-connected devices and any unknown Port Forwarding or DNS.
- [ ] Review VM permissions, shared folders, clipboard, and USB passthrough.
- [ ] Verify Backup success and perform a file restore test.
- [ ] Update Asset, Risk, and Exception Registers.
- [ ] Review family members' device/account security with their consent.
