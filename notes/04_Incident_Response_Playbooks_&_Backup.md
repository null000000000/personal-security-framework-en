# D. Incident Response Playbooks & Backup

> **Fixed Order:** `Detect → Triage → Contain → Preserve → Eradicate → Recover → Lessons Learned`

> **Incident Prohibitions:** Never Hack Back, never negotiate/pay under pressure, never delete Logs, and never reuse a suspected device to change passwords.

---

## 10. Incident Response Playbooks

### 10.1 Primary Workstation Suspected Compromised
1. Stop sensitive activity (do not enter new passwords).
2. Isolate the device from the network (Wi-Fi/Ethernet); do not connect clean Backup drives.
3. From a clean device: rotate critical account passwords, revoke sessions/tokens, and audit Email & OAuth.
4. Preserve incident details (timestamps, symptoms, alerts).
5. Notify client/employer if work data is affected.
6. Rebuild from a trusted source and rotate secrets.

### 10.2 Email or Critical Account Compromised
- From a clean device: change password/Passkey, revoke all sessions/devices, audit MFA and Recovery Email/Phone.
- Delete unknown Forwarding/Filters/Delegates rules.
- Rotate passwords for all accounts using this email for recovery.

### 10.3 Home Router or Network Suspected
- Document symptoms and unknown devices.
- Disable Remote Admin and unknown Port Forwarding (or disconnect WAN temporarily).
- Update Firmware or Factory Reset and reconfigure manually with new passwords (never restore a suspect Config).
- Change Wi-Fi Credentials and scan connected devices.

### 10.4 Family Member's Device Compromised
- Stay calm and blame-free; ask consent before inspecting.
- Isolate the device from the network; from a clean device, secure accounts and contact the bank/carrier if financial or SIM Swap risk exists.

### 10.5 VM or Testing Tool Compromised
- Halt the VM, isolate the lab network, and verify Shared Folders/Clipboard are disabled.
- Treat all Secrets inside the VM as exposed: revoke them from a clean device.
- Rebuild the VM from a trusted image (never reuse a tainted Snapshot).

### 10.6 Client Data or Account Leak
- Halt testing immediately; do not hide traces.
- Notify the RoE emergency contact immediately with known facts, and follow client instructions for preservation and investigation.

---

## 11. Backup & Recovery
- **3-2-1 Rule:** 3 copies, on 2 different media, with 1 **Offline** or immutable copy.
- Encrypt backups and store decryption keys separately.
- Test file restore monthly and broader restore quarterly.
- **Restore Priority:** 1. Identity & Access → 2. Secure Network & Router → 3. Workstation → 4. Work Files → 5. Client Data (per contract only).
