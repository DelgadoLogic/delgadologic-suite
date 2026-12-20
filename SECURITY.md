# Security & Coordinated Vulnerability Disclosure Policy

**Operator:** Delgado Creative Enterprises LLC d/b/a DelgadoLogic  
**Postal Address:** `6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA`  
**Security Contact:** `security@delgadologic.tech`  
**RFC 9116 `security.txt`:** [`https://delgadologic.tech/.well-known/security.txt`](https://delgadologic.tech/.well-known/security.txt)  
**Full Web Policy:** [`https://delgadologic.tech/security`](https://delgadologic.tech/security)

---

## Supported Versions

| Product | Supported Versions | Target Platform | Security Updates |
| :--- | :--- | :--- | :--- |
| **OmniHub** | `v1.0.x` | Windows 10 (1607+) / Windows 11 (`win-x64`) | Active |
| **LogicFlow** | `v1.0.x` | Windows 10 (1607+) / Windows 11 (`win-x64`) | Active |
| **Aeon Browser** | `v0.23.x` *(Developer Preview)* | Windows 10 (1607+) / Windows 11 (`win-x64`) | Active |

---

## Reporting a Vulnerability

**Do not open public GitHub issues for suspected security vulnerabilities.**

Please report security findings privately through either channel:

1. **GitHub Private Vulnerability Reporting**: Click **Security → Advisories → Report a vulnerability** in this repository (`DelgadoLogic/delgadologic-suite`).
2. **Direct PSIRT Email**: Email **`security@delgadologic.tech`** with `[SECURITY]` in the subject line.

### What to Include
- Affected product, version, installer SHA-256, or web endpoint (`delgadologic.tech` / `api.delgadologic.tech` / `browseaeon.com`)
- Minimal reproduction steps or proof-of-concept (scrubbed of personal credentials)
- Estimated security or privacy impact (e.g., RCE, privilege escalation, Ed25519/SHA-256 verification bypass, named-pipe ACL bypass, WebMCP sandbox escape)

### Response Targets & Safe Harbor
- **Initial Acknowledgement**: Within **48 business hours** (Mon–Fri, 9:00 AM – 5:00 PM EST)
- **Triage & Assessment**: Within **5–7 business days**
- **Safe Harbor**: Good-faith security research conducted in compliance with [`https://delgadologic.tech/security`](https://delgadologic.tech/security) (avoiding user privacy violations, service disruption, or data destruction, and allowing reasonable remediation time prior to disclosure) is authorized by DelgadoLogic.
