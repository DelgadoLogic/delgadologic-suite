# DelgadoLogic Suite — Official Releases, Verification, WinGet (`x64` + `ARM64`) & Unified 60-Tool MCP Registry

**Delgado Creative Enterprises LLC d/b/a DelgadoLogic** (District of Columbia LLC · Governing Law: District of Columbia)  
`6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA` · **Minimum User & Licensee Age:** `18+` (or legal age of majority in your jurisdiction, whichever is higher)

[![Website (EN/ES)](https://img.shields.io/badge/Website_(EN%2FES)-delgadologic.tech-00c8ff?style=flat-square)](https://delgadologic.tech)
[![Signed Changelog & Atom Feed](https://img.shields.io/badge/Signed_Changelog_%26_Atom-delgadologic.tech%2Fchangelog-38bdf8?style=flat-square)](https://delgadologic.tech/changelog)
[![Interactive Sandboxes](https://img.shields.io/badge/Live_Sandboxes-delgadologic.tech%2Fsandbox-f59e0b?style=flat-square)](https://delgadologic.tech/sandbox)
[![18 Engineering Guides](https://img.shields.io/badge/18_Engineering_Guides-docs.delgadologic.tech-a855f7?style=flat-square)](https://docs.delgadologic.tech)
[![Zero-Upload Verifier](https://img.shields.io/badge/WebCrypto_Ed25519_Verifier-audit.delgadologic.tech-00e676?style=flat-square)](https://audit.delgadologic.tech)
[![Aeon Browser](https://img.shields.io/badge/Aeon_Browser-browseaeon.com-7c3aed?style=flat-square)](https://browseaeon.com)

This repository is the **public cryptographic verification, WinGet distribution, MCP Registry schema, and issue-tracking front door** for the DelgadoLogic Windows 10 (1607+) & Windows 11 (**native `win-x64` and `win-arm64` Copilot+**) software ecosystem:

1. **Zero-Upload Cryptographic Release Verification** — Pinned RFC 8032 Ed25519 root public key ([`keys/delgadologic_root_v1.pub.pem`](keys/delgadologic_root_v1.pub.pem), raw Base64 `sQs7iceNCUlZJ//6MFSRgOBZhruwZ9FkeGjumO2qDXw=`) + interactive browser-RAM SHA-256 & Ed25519 verifier at [`https://audit.delgadologic.tech`](https://audit.delgadologic.tech) (`0` bytes uploaded).
2. **WinGet Package Manifests (`1.12.0` · `x64` & `ARM64`)** — Validated community package manifests ([`winget/manifests/d/DelgadoLogic/`](winget/manifests/d/DelgadoLogic)) for `DelgadoLogic.OmniHub` (`v1.2.0`), `DelgadoLogic.LogicFlow` (`v1.2.0`), and `DelgadoLogic.AeonBrowser` (`v0.26.0`).
3. **Unified 60-Tool Local MCP Registry Manifest (`v0.26.0`)** — Official Model Context Protocol (`2025-12-11` schema) & Windows 11 On-Device Agent Registry (`odr.exe`) server definition ([`mcp/server.json`](mcp/server.json)) hardened by a 4-layer indirect DOM Prompt-Injection Firewall and atomic pre-dispatch `url-guard` SSRF validation.
4. **Interactive "Try in Browser" Sandboxes, Signed `/changelog` + `/feed.xml` & MSP ROI Calculator (`EN` / `ES`)** — Test the 4-Layer WebMCP Prompt-Injection Firewall Playground, `LF-TECH` Single-PC & Multi-PC Fleet HTML Report Previewer, and `Ctrl+Alt+Space` + `HyperStore` FastCDC Dedup Simulator live at [`https://delgadologic.tech/sandbox`](https://delgadologic.tech/sandbox), subscribe to [`https://delgadologic.tech/feed.xml`](https://delgadologic.tech/feed.xml), and model repair-shop fleet savings at [`https://delgadologic.tech/technician`](https://delgadologic.tech/technician).
5. **Public Issue Tracker & Changelogs** — Structured bug reports, feature requests, [`CHANGELOG.md`](CHANGELOG.md), [`SECURITY.md`](SECURITY.md), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

> **Architecture Note:** Core desktop engine source repositories (`logicflow-core`, `aeon-engine`, `omnihub`) are maintained as private proprietary repositories by Delgado Creative Enterprises LLC. All public verification keys, signed update manifests, open-source attributions, MCP schemas, and issue workflows live transparently here.

---

## 1. Official Offline Installers, MSIX Packages (`x64` & `ARM64`) & SHA-256 Checksums

All packages target **Windows 10 (version 1607 / build 14393+) and Windows 11 (`x64` & `ARM64`)** and ship with **0 telemetry by default (`ConsentLevel.None`)**.

### Primary Offline `.exe` Installers & ARM64 Portable Archives

| Product & Version | Arch | Artifact | Exact Bytes | SHA-256 Checksum | Direct Download / WinGet |
| :--- | :---: | :--- | ---: | :--- | :--- |
| **OmniHub `v1.2.0`** (`$0.00` Forever) | `x64` | `OmniHubSetup.exe` | `10,587,648` | `6AFFB697DAF08E1A79EFC2555E35DF24E8E7245CA310CD75DD561BDE6C8F0AD1` | [`OmniHubSetup.exe`](https://delgadologic.tech/downloads/OmniHubSetup.exe)<br>`winget install DelgadoLogic.OmniHub` |
| **OmniHub `v1.2.0`** (`$0.00` Forever) | `arm64` | `OmniHub_Portable_v1.2.0_win-arm64.zip` | `6,849,340` | `56F377FBF25FF431357D54B7AC4607E2F11EA7BA2AD41274CAD86C6F9B1CD310` | [Downloads Portal](https://delgadologic.tech/download) |
| **LogicFlow `v1.2.0`** (Free `$0` / Pro `$14.99` Launch / Team-10 `$79` Launch / Tech USB `$149/yr`) | `x64` | `LogicFlowSetup.exe` | `185,033,216` | `B38F20C9D2D118B07526BBF3B3BA2FB091839A00FE279F9D0C758A4BE448A8C3` | [`LogicFlowSetup.exe`](https://delgadologic.tech/downloads/LogicFlowSetup.exe)<br>`winget install DelgadoLogic.LogicFlow` |
| **LogicFlow `v1.2.0`** | `arm64` | `LogicFlowSetup_arm64.exe` | `177,101,824` | `794050CFDE6685844EF8595A64682B158A032F9AA1407C427C45BAF3F344AC32` | [`LogicFlowSetup_arm64.exe`](https://delgadologic.tech/downloads/LogicFlowSetup_arm64.exe) |
| **Aeon Browser `v0.26.0`** (`$0.00` Forever + `Aeon Pro` Waitlist) | `x64` | `AeonSetup.exe` | `34,464,256` | `C4A995265ED559E5654ADFEA24425B58F2EA0FC2E06E04D14E24BDD70B9EC547` | [`AeonSetup.exe`](https://delgadologic.tech/downloads/AeonSetup.exe)<br>`winget install DelgadoLogic.AeonBrowser` |
| **Aeon Browser `v0.26.0`** *(Native `0xAA64`)* | `arm64` | `AeonSetup_arm64.exe` | `33,712,128` | `FBD0E3B5EFAE1C8A1F79D9AA41851AA3AA98F39C606125357C396CC011A490BD` | [`AeonSetup_arm64.exe`](https://delgadologic.tech/downloads/AeonSetup_arm64.exe) |
| **Aeon Browser `v0.26.0`** *(Native `0xAA64`)* | `arm64` | `AeonBrowser_Portable_v0.26.0_win-arm64.zip` | `30,271,999` | `AA19E8A4CA5D7A60A17766414982D4810246A3079308DA6ECAE6E60BCE449BAA` | [Downloads Portal](https://delgadologic.tech/download) |

### Official Dual-Architecture `.msix` Packages (`x64` & `ARM64`)

| MSIX Package | Arch | Exact Bytes | SHA-256 Checksum |
| :--- | :---: | ---: | :--- |
| `DelgadoLogic.OmniHub_1.2.0.0_x64.msix` | `x64` | `6,835,127` | `E0A62F7F9DB97AD15ADD10EC27CADB95BBB858A65284468F0E4B2B133134ECDD` |
| `DelgadoLogic.OmniHub_1.2.0.0_arm64.msix` | `arm64` | `6,822,979` | `402C457ECF970A4949B61AF036BDC63BD42AC139864D699822EE96441A89690A` |
| `DelgadoLogic.LogicFlow_1.2.0.0_x64.msix` | `x64` | `171,737,666` | `B46411941BE4680826337BAC0520BDE167F7B668FB5AFE406DA0C9874CC792D8` |
| `DelgadoLogic.LogicFlow_1.2.0.0_arm64.msix` | `arm64` | `164,285,055` | `66999072440483CB7FBC3D0BF054DAF7C94EEE330773246CD5ADD38EA55A083F` |
| `DelgadoLogic.AeonBrowser_0.26.0.0_x64.msix` | `x64` | `31,992,492` | `EAE8632FC2AD9FF202294428C1CBE1EB019B42E07E6A9C5BF1D51EE0F25C7132` |
| `DelgadoLogic.AeonBrowser_0.26.0.0_arm64.msix` | `arm64` | `30,714,204` | `E4527C967A99D9FFC77FE1AC3D40A8663178D25010CDE6E884081506F57321E9` |

### Verify Any Downloaded Binary Zero-Upload in Browser or PowerShell

1. **Zero-Upload WebCrypto Browser Verifier (`0` bytes uploaded):** Drag-and-drop your local `.exe`, `.msix`, or `stable.json` onto [**`https://audit.delgadologic.tech`**](https://audit.delgadologic.tech) to hash in 4 MiB RAM chunks and verify the live RFC 8032 Ed25519 signature.
2. **PowerShell Terminal Check:**
   ```powershell
   Get-FileHash .\OmniHubSetup.exe, .\LogicFlowSetup.exe, .\AeonSetup.exe -Algorithm SHA256 | Format-List Algorithm, Hash, Path
   ```

Live machine-readable manifests & feeds:
- **Signed Release Changelog & Atom Feed**: [`https://delgadologic.tech/changelog`](https://delgadologic.tech/changelog) · [`https://delgadologic.tech/feed.xml`](https://delgadologic.tech/feed.xml)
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

### OmniHub (`v1.2.0` · .NET 10.0 LTS `x64` + `ARM64` · `$0.00` Forever)
- **1-Click Cross-Suite `"AI & Gaming Focus Boost"` (`SuiteFocusBoostService` / `suite.focus_boost`)**: Bounded 3s fault-isolated RAM reclamation coordinating `GlobalMemoryStatusEx`, Aeon Browser `v0.26.0` `ui.memory_saver` background WebView2 tab hibernation, LogicFlow `v1.2.0` working-set trimming, and `OmniBroker` (`127.0.0.1:38145`) GGUF readiness—pinned `#1` in `Ctrl+Alt+Space` HUD and on `MainWindow`.
- **Global `Ctrl+Alt+Space` Quick-Launcher HUD & Zero-UAC `HKCU\Software\Classes` Explorer Verbs**: Frameless `#060A14` HUD (`DWMWCP_ROUND`) + per-user right-click verbs (*"Deep-Audit with LogicFlow Sentinel"*, *"Pack Folder to HyperStore .lfc Archive"*, *"Summarize in Aeon Local AI"*) with canonical path/ADS/reparse-point safety and 1-click clean removal (`--unregister-shell`).
- **64 KiB Named-Pipe Control Plane, Shared GGUF Vault & 60-Tool MCP Hub**: Zero-copy NTFS `CreateHardLinkW` GGUF deduplication (`Gemma 4`, `Qwen3-4B`, `bge-small-en-v1.5`) and 1-click MCP configuration for Claude Desktop, Cursor, Windsurf, VS Code, Antigravity, and Windows 11 `odr.exe`.

### LogicFlow (`v1.2.0` · .NET 10.0 LTS `x64` + `ARM64` · `$0` Free / `$14.99` Launch Pro / `$79` Launch Team-10 / `$149/yr` Technician USB)
- **LogicFlow Free (`$0` Forever, 0 telemetry)**: Unlocks all interactive personal maintenance — **Deterministic Zero-Delete Cleanup Dry-Run & Byte-Preview** (`CleanupDryRunEngine` / `lf clean --dry-run --json` with NTFS junction immunity & hard credential exclusions), Junk Cleaner, Memory Optimizer, `/boost` Turbo Mode, Windows 11 24H2/25H2 Recall & Click-to-Do GPO Guard, 16-rule Defender ASR Hardener, Registry Surgeon (`.reg` rollback), DirectStorage-safe (`dstorage.dll`) NTFS WOF `XPRESS16K` Game Vault, and **HyperStore `.lfc` Visual Archive Browser, Snapshot Diff & Single-File Extractor**.
- **LogicFlow Pro (`$14.99` 60-day launch promo / `$24.99` regular one-time · 3 Personal Household PCs, `+$9.99` 5-PC Power bump · 60-day refund)**: Adds 24/7 autonomous `LogicFlowAgent` maintenance/WOF decay compaction and full-batch `Lazarus` NTFS `$MFT` + raw physical sector carving.
- **LogicFlow Business 10-Pack (`LF-TEAM10`, `$79` launch / `$99` regular one-time)**: Covers 10 internal commercial workstations with headless `lf.exe --json` automation (`<250ms` `lf status --json` & dry-run audit manifests), Multi-PC Fleet Executive HTML Reports, and Group Policy `TelemetryDisabled=1`.
- **LogicFlow Technician / MSP Portable (`LF-TECH`, `$149/yr`)**: Roaming `--portable-tech` USB diagnostics & Lazarus recovery across **unlimited client repair PCs** via **72-hour ephemeral non-HWID-consuming tokens** (`--tech-cleanup`), single-PC HTML/Print Client Service Certificates, and **Multi-PC Fleet Executive HTML Reports** (`lf report --fleet-dir` across `2..500` machines · [MSP ROI Calculator](https://delgadologic.tech/technician)).

### Aeon Browser (`v0.26.0` · Native Win32/DWM C++20 & Rust `x64` + `ARM64` · `$0` Forever / Aeon Pro Waitlist)
- **Instant Tab Memory Hibernation (`Ctrl+Shift+M` / `ui.memory_saver`) & Upgraded `Ctrl+K` Command Palette**: Suspends non-active background WebView2 tabs (`ICoreWebView2_3::TrySuspend`, preserving visible Split-View panes and anti-aliased GDI+ sleeping badges with instant auto-wake) + single-keystroke `Ctrl+K` fuzzy tab/workspace/command overlay.
- **Native `x64` + `ARM64` (`0xAA64`), Side-by-Side Split-View (`Ctrl+Shift+S`), Workspaces & 128,500+ C++ Shields**: Dual-WebView2 panes with privileged-route isolation, color-coded Workspace Tab Groups (`Work`, `Research`, `Sovereign`), `Alt+R` Closed-Shadow-DOM Obsidian Reader Mode + 0-cloud Local AI TL;DR, and Rust `aeon_router.dll` (ByeDPI TLS SNI splitter, pure-Rust `arti-client` Tor + `.onion` v3, native `x64`/`ARM64` `snowflake-client.exe v2.15.5` WebRTC bridge).
- **60-Tool `@delgadologic/aeon-mcp v0.26.0` & 4-Layer Prompt-Injection Firewall**: Adds `aeon_extract_structured`, `aeon_compare_panes`, and SSRF-validated `aeon_session_playbook`, protected by invisible Unicode/CSS DOM trap pruning, CSPRNG-nonced `<UNTRUSTED_WEB_CONTENT>` fences, full IPv4/IPv6/IMDS/DNS-rebinding SSRF blocking, and `INJECTION_GATE` human approval enforcement.

---

## 4. Support, Issues & Security Disclosures

- **Bug Reports & Feature Requests**: Open an issue in [DelgadoLogic/delgadologic-suite/issues](https://github.com/DelgadoLogic/delgadologic-suite/issues)
- **18 Deep-Dive Engineering Guides**: [https://docs.delgadologic.tech](https://docs.delgadologic.tech)
- **Technical Support**: `support@delgadologic.tech` · `contact@delgadologic.tech` (Mon–Fri, 9:00 AM – 5:00 PM EST)
- **Security Vulnerabilities (Private CVD)**: Email **`security@delgadologic.tech`** or see [`SECURITY.md`](SECURITY.md) & [`/.well-known/security.txt`](https://delgadologic.tech/.well-known/security.txt) — please never report undisclosed security vulnerabilities in public issues.

---

*© 2026–2027 Delgado Creative Enterprises LLC d/b/a DelgadoLogic · 6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA · Governing Law: District of Columbia · Minimum User & Licensee Age: 18+*