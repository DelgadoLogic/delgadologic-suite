# DelgadoLogic Suite — Official Releases, Verification, WinGet (`x64` + `ARM64`) & Unified MCP Registry

**Delgado Creative Enterprises LLC d/b/a DelgadoLogic** (District of Columbia LLC · Governing Law: District of Columbia)  
`6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA` · **Minimum User & Licensee Age:** `18+` (or legal age of majority in your jurisdiction, whichever is higher)

[![Website (EN/ES)](https://img.shields.io/badge/Website_(EN%2FES)-delgadologic.tech-00c8ff?style=flat-square)](https://delgadologic.tech)
[![Interactive Sandboxes](https://img.shields.io/badge/Live_Sandboxes-delgadologic.tech%2Fsandbox-f59e0b?style=flat-square)](https://delgadologic.tech/sandbox)
[![15 Engineering Guides](https://img.shields.io/badge/15_Engineering_Guides-docs.delgadologic.tech-a855f7?style=flat-square)](https://docs.delgadologic.tech)
[![Zero-Upload Verifier](https://img.shields.io/badge/WebCrypto_Ed25519_Verifier-audit.delgadologic.tech-00e676?style=flat-square)](https://audit.delgadologic.tech)
[![Aeon Browser](https://img.shields.io/badge/Aeon_Browser-browseaeon.com-7c3aed?style=flat-square)](https://browseaeon.com)

This repository is the **public cryptographic verification, WinGet distribution, MCP Registry schema, and issue-tracking front door** for the DelgadoLogic Windows 10 (1607+) & Windows 11 (**native `win-x64` and `win-arm64` Copilot+**) software ecosystem:

1. **Zero-Upload Cryptographic Release Verification** — Pinned RFC 8032 Ed25519 root public key ([`keys/delgadologic_root_v1.pub.pem`](keys/delgadologic_root_v1.pub.pem), raw Base64 `sQs7iceNCUlZJ//6MFSRgOBZhruwZ9FkeGjumO2qDXw=`) + interactive browser-RAM SHA-256 & Ed25519 verifier at [`https://audit.delgadologic.tech`](https://audit.delgadologic.tech) (`0` bytes uploaded).
2. **WinGet Package Manifests (`1.12.0` · `x64` & `ARM64`)** — Validated community package manifests ([`winget/manifests/d/DelgadoLogic/`](winget/manifests/d/DelgadoLogic)) for `DelgadoLogic.OmniHub` (`v1.1.0`), `DelgadoLogic.LogicFlow` (`v1.1.0`), and `DelgadoLogic.AeonBrowser` (`v0.25.0`).
3. **Unified 57-Tool Local MCP Registry Manifest (`v0.25.0`)** — Official Model Context Protocol (`2025-12-11` schema) & Windows 11 On-Device Agent Registry (`odr.exe`) server definition ([`mcp/server.json`](mcp/server.json)) hardened by a 4-layer indirect DOM Prompt-Injection Firewall.
4. **Interactive "Try in Browser" Sandboxes (`EN` / `ES`)** — Test the 4-Layer WebMCP Prompt-Injection Firewall Playground, `LF-TECH` Single-PC & Multi-PC Fleet HTML Report Previewer, and `Ctrl+Alt+Space` + `HyperStore` FastCDC Dedup Simulator live at [`https://delgadologic.tech/sandbox`](https://delgadologic.tech/sandbox).
5. **Public Issue Tracker & Changelogs** — Structured bug reports, feature requests, [`CHANGELOG.md`](CHANGELOG.md), [`SECURITY.md`](SECURITY.md), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

> **Architecture Note:** Core desktop engine source repositories (`logicflow-core`, `aeon-engine`, `omnihub`) are maintained as private proprietary repositories by Delgado Creative Enterprises LLC. All public verification keys, signed update manifests, open-source attributions, MCP schemas, and issue workflows live transparently here.

---

## 1. Official Offline Installers, MSIX Packages (`x64` & `ARM64`) & SHA-256 Checksums

All packages target **Windows 10 (version 1607 / build 14393+) and Windows 11 (`x64` & `ARM64`)** and ship with **0 telemetry by default (`ConsentLevel.None`)**.

### Primary Offline `.exe` Installers & ARM64 Portable Archives

| Product & Version | Arch | Artifact | Exact Bytes | SHA-256 Checksum | Direct Download / WinGet |
| :--- | :---: | :--- | ---: | :--- | :--- |
| **OmniHub `v1.1.0`** (`$0.00` Forever) | `x64` | `OmniHubSetup.exe` | `10,566,656` | `1A8A19AAC956FF03C2CCD42C448773A43847360EEA2E4C41CC5E35A8867B9E28` | [`OmniHubSetup.exe`](https://delgadologic.tech/downloads/OmniHubSetup.exe)<br>`winget install DelgadoLogic.OmniHub` |
| **OmniHub `v1.1.0`** (`$0.00` Forever) | `arm64` | `OmniHub_Portable_v1.1.0_win-arm64.zip` | `6,831,665` | `0F88D1AF4AE31E53DD04412E0B7640B402E314C688F439A184ECA1A7EE2F104F` | [Downloads Portal](https://delgadologic.tech/download) |
| **LogicFlow `v1.1.0`** (Free `$0` / Pro `$14.99` Launch / Team-10 `$79` Launch / Tech USB `$149/yr`) | `x64` | `LogicFlowSetup.exe` | `184,986,112` | `552647711A0FD71F1C19EA18095BFD2BCEA8A4DE55AE885FB7B5FBFCCFE3D941` | [`LogicFlowSetup.exe`](https://delgadologic.tech/downloads/LogicFlowSetup.exe)<br>`winget install DelgadoLogic.LogicFlow` |
| **LogicFlow `v1.1.0`** | `arm64` | `LogicFlowSetup_arm64.exe` | `177,056,768` | `F397AAE6C70A9922AF9F42117126FE6E82714B3B8E6E1BB44E7EABE5E77D21A0` | [`LogicFlowSetup_arm64.exe`](https://delgadologic.tech/downloads/LogicFlowSetup_arm64.exe) |
| **Aeon Browser `v0.25.0`** (`$0.00` Forever + `Aeon Pro` Waitlist) | `x64` | `AeonSetup.exe` | `34,450,432` | `549F8983AF49996DA29A33944C80AFC0A9E578205F2B2C8DE5F213FB5C382450` | [`AeonSetup.exe`](https://delgadologic.tech/downloads/AeonSetup.exe)<br>`winget install DelgadoLogic.AeonBrowser` |
| **Aeon Browser `v0.25.0`** *(Native `0xAA64`)* | `arm64` | `AeonSetup_arm64.exe` | `33,662,464` | `BA3428A2D3F67EC76DA741594B63717B267174E90D92C4DFA77C3AB37A85A1DE` | [`AeonSetup_arm64.exe`](https://delgadologic.tech/downloads/AeonSetup_arm64.exe) |
| **Aeon Browser `v0.25.0`** *(Native `0xAA64`)* | `arm64` | `AeonBrowser_Portable_v0.25.0_win-arm64.zip` | `30,237,157` | `F80E0EAFCB3A837BCAE4EC54C9DAD25674D21D8317D7ED1AA826126919851136` | [Downloads Portal](https://delgadologic.tech/download) |

### Official Dual-Architecture `.msix` Packages (`x64` & `ARM64`)

| MSIX Package | Arch | Exact Bytes | SHA-256 Checksum |
| :--- | :---: | ---: | :--- |
| `DelgadoLogic.OmniHub_1.1.0.0_x64.msix` | `x64` | `6,820,116` | `BC7DF5FA74CA93B3A52D9F92A9F23879C7DD1D7913BEE39E788ACACB531CC640` |
| `DelgadoLogic.OmniHub_1.1.0.0_arm64.msix` | `arm64` | `6,807,945` | `AAA5607722F40495296D152F464C9BD0E98B6945BA1E34DDB4ED31BAE8420334` |
| `DelgadoLogic.LogicFlow_1.1.0.0_x64.msix` | `x64` | `171,694,058` | `919EC1A3956EDA86EA44D4230FFAC07656F9504599D80C767176681D679D1E21` |
| `DelgadoLogic.LogicFlow_1.1.0.0_arm64.msix` | `arm64` | `164,252,498` | `922CB8B602DF5F1B5C6AB1282F78120D48488E679A6AF941AA86FCA6EAAE13A7` |
| `DelgadoLogic.AeonBrowser_0.25.0.0_x64.msix` | `x64` | `31,960,747` | `1A01E4E63D0E8402E66474F8A16CBCEE79FBCE7273AA2138DE09B81DD768770D` |
| `DelgadoLogic.AeonBrowser_0.25.0.0_arm64.msix` | `arm64` | `30,681,487` | `B2B08F5B0C1D045FACF53481C8F85993EA34AEBB7CAC23B3CF28E21FFF7FEFAD` |

### Verify Any Downloaded Binary Zero-Upload in Browser or PowerShell

1. **Zero-Upload WebCrypto Browser Verifier (`0` bytes uploaded):** Drag-and-drop your local `.exe`, `.msix`, or `stable.json` onto [**`https://audit.delgadologic.tech`**](https://audit.delgadologic.tech) to hash in 4 MiB RAM chunks and verify the live RFC 8032 Ed25519 signature.
2. **PowerShell Terminal Check:**
   ```powershell
   Get-FileHash .\OmniHubSetup.exe, .\LogicFlowSetup.exe, .\AeonSetup.exe -Algorithm SHA256 | Format-List Algorithm, Hash, Path
   ```

Live machine-readable manifests:
- **Downloads Manifest**: [`https://delgadologic.tech/downloads-manifest.json`](https://delgadologic.tech/downloads-manifest.json)
- **Product Catalog API**: [`https://api.delgadologic.tech/v1/products`](https://api.delgadologic.tech/v1/products)
- **Signed OTA Stable Channels**:
  - [`https://api.delgadologic.tech/v1/update/omnihub/stable`](https://api.delgadologic.tech/v1/update/omnihub/stable)
  - [`https://api.delgadologic.tech/v1/update/logicflow/stable`](https://api.delgadologic.tech/v1/update/logicflow/stable)
  - [`https://api.delgadologic.tech/v1/update/aeon/stable`](https://api.delgadologic.tech/v1/update/aeon/stable)

---

## 2. Pinned DelgadoLogic Ed25519 Root Verification Key

Every DelgadoLogic application compiles in the pinned RFC 8032 Ed25519 public key below (also published at [`keys/delgadologic_root_v1.pub.pem`](keys/delgadologic_root_v1.pub.pem) and [`https://api.delgadologic.tech/v1/keys/delgadologic_root_v1.pub.pem`](https://api.delgadologic.tech/v1/keys/delgadologic_root_v1.pub.pem)):

```text
Raw 32-Byte Public Key (Hex):
b10b3b89c78d09495927fffa30549180e05986bbb067d1647868ee98edaa0d7c

Raw 32-Byte Public Key (Base64):
sQs7iceNCUlZJ//6MFSRgOBZhruwZ9FkeGjumO2qDXw=

SPKI PEM:
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAsQs7iceNCUlZJ//6MFSRgOBZhruwZ9FkeGjumO2qDXw=
-----END PUBLIC KEY-----
```

---

## 3. Product Ecosystem Overview

### OmniHub (`v1.1.0` · .NET 10.0 LTS `x64` + `ARM64` · `$0.00` Forever)
- **Global `Ctrl+Alt+Space` Quick-Launcher HUD & `Alt+Space` Command Bar**: Frameless `#060A14` Spotlight/Raycast-style HUD (`DWMWCP_ROUND`) executing live RAM optimization, Sentinel file audits, HyperStore `.lfc` packing, Aeon Reader Mode launches, Single/Fleet HTML reports, and `@ai` local copilot inference (`OmniBroker` `http://127.0.0.1:38145`).
- **Zero-UAC `HKCU\Software\Classes` Explorer Context-Menu Verbs**: Per-user right-click verbs (*"Deep-Audit with LogicFlow Sentinel"*, *"Pack Folder to HyperStore .lfc Archive"*, *"Summarize in Aeon Local AI"*) with canonical path/ADS/reparse-point safety and 1-click clean removal (`--unregister-shell`).
- **64 KiB Named-Pipe Control Plane, Shared GGUF Vault & 57-Tool MCP Hub**: Zero-copy NTFS `CreateHardLinkW` GGUF deduplication (`Gemma 4`, `Qwen3-4B`, `bge-small-en-v1.5`) and 1-click MCP configuration for Claude Desktop, Cursor, Windsurf, VS Code, Antigravity, and Windows 11 `odr.exe`.

### LogicFlow (`v1.1.0` · .NET 10.0 LTS `x64` + `ARM64` · `$0` Free / `$14.99` Launch Pro / `$79` Launch Team-10 / `$149/yr` Technician USB)
- **LogicFlow Free (`$0` Forever, 0 telemetry)**: Unlocks all interactive personal maintenance — Junk Cleaner, Memory Optimizer, `/boost` Turbo Mode, Windows 11 24H2/25H2 Recall & Click-to-Do GPO Guard, 16-rule Defender ASR Hardener, Registry Surgeon (`.reg` rollback), DirectStorage-safe (`dstorage.dll`) NTFS WOF `XPRESS16K` Game Vault, and **HyperStore `.lfc` Visual Archive Browser, Snapshot Diff & Single-File Extractor** (`FastCDC 2020` + `BLAKE3-256` + `Zstd`).
- **LogicFlow Pro (`$14.99` 60-day launch promo / `$24.99` regular one-time · 3 Personal Household PCs, `+$9.99` 5-PC Power bump · 60-day refund)**: Adds 24/7 autonomous `LogicFlowAgent` maintenance/WOF decay compaction and full-batch `Lazarus` NTFS `$MFT` + raw physical sector carving.
- **LogicFlow Business 10-Pack (`LF-TEAM10`, `$79` launch / `$99` regular one-time)**: Covers 10 internal commercial workstations with headless `lf.exe --json` automation, Multi-PC Fleet Executive HTML Reports, and Group Policy `TelemetryDisabled=1`.
- **LogicFlow Technician / MSP Portable (`LF-TECH`, `$149/yr`)**: Roaming `--portable-tech` USB diagnostics & Lazarus recovery across **unlimited client repair PCs** via **72-hour ephemeral non-HWID-consuming tokens** (`--tech-cleanup`), single-PC HTML/Print Client Service Certificates, and **Multi-PC Fleet Executive HTML Reports** (`lf report --fleet-dir` across `2..500` machines).

### Aeon Browser (`v0.25.0` · Native Win32/DWM C++20 & Rust `x64` + `ARM64` · `$0` Forever / Aeon Pro Waitlist)
- **Native `x64` + `ARM64` (`0xAA64`), Side-by-Side Split-View (`Ctrl+Shift+S`) & Workspace Tab Groups**: Dual-WebView2 side-by-side panes with active focus ring and privileged-route isolation, color-coded Workspace Tab Groups (`Work`, `Research`, `Sovereign`, custom), `Ctrl+Shift+V` 210px Vertical Tab Sidebar, and `Alt+R` Closed-Shadow-DOM Obsidian Reader Mode + 0-cloud Local AI TL;DR.
- **128,500+ C++ Shields & Rust AeonCE v2.0 Router (`aeon_router.dll` `x64` + `ARM64`)**: Non-blocking DoH CNAME uncloaking, Camoufox stealth, user-mode ByeDPI TLS SNI splitting, embedded pure-Rust `arti-client` 3-hop Tor + `.onion` v3, and bundled native `x64`/`ARM64` Tor Project `snowflake-client.exe` (`v2.15.5`) WebRTC bridge.
- **57-Tool `@delgadologic/aeon-mcp v0.25.0` & 4-Layer Prompt-Injection Firewall**: Adds `aeon_split_view` and `aeon_workspace_group`, protected by invisible Unicode/CSS DOM trap pruning, CSPRNG-nonced `<UNTRUSTED_WEB_CONTENT>` fences, full IPv4/IPv6/IMDS/DNS-rebinding SSRF blocking, and `INJECTION_GATE` human approval enforcement.

---

## 4. Support, Issues & Security Disclosures

- **Bug Reports & Feature Requests**: Open an issue in [DelgadoLogic/delgadologic-suite/issues](https://github.com/DelgadoLogic/delgadologic-suite/issues)
- **15 Deep-Dive Engineering Guides**: [https://docs.delgadologic.tech](https://docs.delgadologic.tech)
- **Technical Support**: `support@delgadologic.tech` · `contact@delgadologic.tech` (Mon–Fri, 9:00 AM – 5:00 PM EST)
- **Security Vulnerabilities (Private CVD)**: Email **`security@delgadologic.tech`** or see [`SECURITY.md`](SECURITY.md) & [`/.well-known/security.txt`](https://delgadologic.tech/.well-known/security.txt) — please never report undisclosed security vulnerabilities in public issues.

---

*© 2026–2027 Delgado Creative Enterprises LLC d/b/a DelgadoLogic · 6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA · Governing Law: District of Columbia · Minimum User & Licensee Age: 18+*
