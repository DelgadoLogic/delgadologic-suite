# Security & Coordinated Vulnerability Disclosure Policy

**Operator:** Delgado Creative Enterprises LLC d/b/a DelgadoLogic (District of Columbia LLC · Governing Law: District of Columbia)  
**Postal Address:** `6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA`  
**Minimum User & Researcher Eligibility Age:** `18+`  
**Security Contact:** `security@delgadologic.tech`  
**Zero-Upload Binary & Ed25519 Verifier:** [`https://audit.delgadologic.tech`](https://audit.delgadologic.tech)  
**RFC 9116 `security.txt`:** [`https://delgadologic.tech/.well-known/security.txt`](https://delgadologic.tech/.well-known/security.txt)  
**Full Web Policy:** [`https://delgadologic.tech/security`](https://delgadologic.tech/security)

---

## Supported Versions

| Product | Supported Versions | Target Platform & Architectures | Security Updates |
| :--- | :--- | :--- | :--- |
| **OmniHub** | `v1.2.x` (`v1.1.x` & `v1.0.x` supported) | Windows 10 (1607+) / Windows 11 (`win-x64` & `win-arm64`) | Active |
| **LogicFlow** | `v1.2.x` (`v1.1.x` & `v1.0.x` supported) | Windows 10 (1607+) / Windows 11 (`win-x64` & `win-arm64`) | Active |
| **Aeon Browser & `aeon-mcp`** | `v0.26.x` *(Developer Preview)* | Windows 10 (1607+) / Windows 11 (`win-x64` & `win-arm64`) | Active |

---

## Reporting a Vulnerability

**Do not open public GitHub issues for suspected security vulnerabilities.**

Please report security findings privately through either channel:

1. **GitHub Private Vulnerability Reporting**: Click **Security → Advisories → Report a vulnerability** in this repository (`DelgadoLogic/delgadologic-suite`).
2. **Direct PSIRT Email**: Email **`security@delgadologic.tech`** with `[SECURITY]` in the subject line.

### What to Include
- Affected product, version, architecture (`x64` / `arm64`), installer SHA-256, or web endpoint (`delgadologic.tech` / `api.delgadologic.tech` / `audit.delgadologic.tech` / `docs.delgadologic.tech` / `browseaeon.com`)
- Minimal reproduction steps or proof-of-concept (scrubbed of personal credentials)
- Estimated security or privacy impact (e.g., RCE, privilege escalation, Ed25519/SHA-256 verification bypass, named-pipe/shell-verb argument bypass, dry-run/archive reparse escape, or WebMCP `prompt-guard` / `url-guard` / Split-View isolation escape)

### Response Targets & Safe Harbor
- **Initial Acknowledgement**: Within **48 business hours** (Mon–Fri, 9:00 AM – 5:00 PM EST)
- **Triage & Assessment**: Within **5–7 business days**
- **Safe Harbor**: Good-faith security research conducted in compliance with [`https://delgadologic.tech/security`](https://delgadologic.tech/security) (avoiding user privacy violations, service disruption, or data destruction, and allowing reasonable remediation time prior to disclosure) is authorized by DelgadoLogic.