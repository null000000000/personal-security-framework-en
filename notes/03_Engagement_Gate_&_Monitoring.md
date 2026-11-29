# C. Professional Operations (Engagement Gate & Monitoring)

## 8. Engagement Security Gate
> **Entry Condition:** No testing begins until written authorization is complete and Scope, Rules of Engagement (RoE), and escalation channels are verified. If you cannot prove an asset is in-scope, treat it as out-of-scope.

### 8.1 Pre-Engagement
- Review signed authorization, scope, and explicit exclusions.
- Perform passive/safe **Scope Validation** first (never expand scope by assumption).
- Verify testing windows, time zones, rate limits, and emergency contacts.
- Update testing environment, verify isolation, and take a Clean Snapshot.
- Prepare an encrypted, client-specific evidence folder.

### 8.2 During Engagement
- Stick strictly to scope, time windows, and rate limits.
- **Halt testing immediately** upon unexpected availability impact, out-of-scope assets, or unexpected sensitive data.
- Escalate critical findings or operational impact immediately via the agreed channel.
- Do not establish Persistence or make permanent changes unless explicitly authorized.

### 8.3 Post-Engagement
- Stop all scanners and temporary connections; delete temporary accounts/keys.
- Deliver findings securely via the agreed channel.
- Retain or wipe evidence per contract, and revoke/rotate all testing credentials.

---

## 9. Detection & Monitoring
| Domain | Indicators to Watch | Review Source |
| :--- | :--- | :--- |
| **Accounts** | Unknown logins, MFA changes, mail forwarding rules, new OAuth apps | Security Activity, Active Sessions |
| **Endpoint** | Malware alerts, unknown processes/apps, security setting changes | Windows Security/Defender, Update Logs |
| **Network** | Unknown devices, DNS changes, new Port Forwards, disabled Firewall | Router Client List, DHCP, Admin Logs |
| **Lab** | Files outside client folder, shared Clipboard/Folder, unexpected Listeners | Hypervisor Settings, System Logs |
| **Clients** | Unauthorized access attempts or credential use post-engagement | Client logs & agreed channels |
