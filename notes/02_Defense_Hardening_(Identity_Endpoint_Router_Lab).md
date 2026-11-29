# B. Defense Hardening (Identity, Endpoint, Router & Lab)

## 4. Identity Hardening
- **Password Manager:** Strong, unique master password + MFA + unique password per service.
- **Passkeys / FIDO2:** Enable for critical accounts + store a backup security key in a separate, secure location.
- **Recovery Codes:** Store outside the primary device in an encrypted/physical safe location (never inside the same email account).
- **Primary Email:** Phishing-resistant MFA; audit Forwarding, Filters, Connected Apps, and Active Sessions monthly.
- **GitHub & APIs:** MFA, separate Token per project with least-privilege Scopes and expiration, `.env` in `.gitignore`. If a Secret leaks: revoke and rotate from a clean device immediately.

---

## 5. Endpoint Hardening
### 5.1 Primary Workstation
- Enable automatic OS and browser updates.
- Enable Full-Disk Encryption (**BitLocker / LUKS**) and store the Recovery Key off-device.
- Enable **Secure Boot + TPM** and short auto-lock timeouts.
- Use a **Standard User** account for daily work; keep a separate Admin account.
- Keep **Firewall** enabled and never open untrusted client files on your personal host.

### 5.2 Phone & Removable Media
- Strong PIN, regular updates, official app stores only, and enable **Find My / Remote Wipe**.
- Enable **Account PIN / Port-Out Lock** with your mobile carrier (distinct from SIM PIN).
- Encrypt external drives; never plug in unknown USBs or auto-mount them into a VM.

---

## 6. Home Network & Router Hardening
- Change default admin credentials, update **Firmware**, and check End-of-Life (EoL) status.
- Disable **Remote Administration**, **WPS**, and unnecessary **UPnP**.
- Use **WPA3-Personal** (or WPA2-AES).
- Create a separate **Guest Wi-Fi** for guests and IoT devices.
- Audit **DHCP Leases** and connected devices periodically.

---

## 7. Pentest Environment & Tooling
- **Isolated VMs:** Official images + **Clean Snapshot** before each engagement (not a substitute for Backup).
- **Networking:** `NAT` or `Host-only/Internal` (avoid `Bridged` by default).
- **Lock Bridges:** Disable Shared Clipboard / Shared Folders / Drag-and-Drop / USB Passthrough by default.
- **Supply Chain:** Download from official sources, verify Checksums/Signatures, and audit any Script before running as Root/Admin.
- **Client Secrets:** Isolated Vault per client, short-lived Tokens, never leave Credentials in Command History or Screenshots.
