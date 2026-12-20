# DelgadoLogic Suite — Official Releases, Verification, WinGet & Unified MCP Registry

**Delgado Creative Enterprises LLC d/b/a DelgadoLogic**  
`6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA` · **Minimum User Age:** `18+` (or legal age of majority in your jurisdiction)

[![Website](https://img.shields.io/badge/Website-delgadologic.tech-00c8ff?style=flat-square)](https://delgadologic.tech)
[![Docs](https://img.shields.io/badge/Docs-docs.delgadologic.tech-a855f7?style=flat-square)](https://docs.delgadologic.tech)
[![Aeon Browser](https://img.shields.io/badge/Aeon_Browser-browseaeon.com-7c3aed?style=flat-square)](https://browseaeon.com)
[![Ed25519 Signed](https://img.shields.io/badge/Updates-RFC_8032_Ed25519_%2B_SHA256-00e676?style=flat-square)](https://api.delgadologic.tech/v1/keys/delgadologic_root_v1.pub.pem)

This repository is the **public verification, distribution, schema, and issue-tracking front door** for the DelgadoLogic Windows 10/11 (`win-x64`) software ecosystem:

1. **Cryptographic Release Verification** — Pinned RFC 8032 Ed25519 root public key ([`keys/delgadologic_root_v1.pub.pem`](keys/delgadologic_root_v1.pub.pem)) and immutable SHA-256 digests for every official offline installer.
2. **WinGet Package Manifests (`1.12.0`)** — Validated community package manifests ([`winget/manifests/d/DelgadoLogic/`](winget/manifests/d/DelgadoLogic)) for `DelgadoLogic.OmniHub`, `DelgadoLogic.LogicFlow`, and `DelgadoLogic.AeonBrowser`.
3. **Unified 55-Tool Local MCP Registry Manifest** — Official Model Context Protocol (`2025-12-11` schema) & Windows 11 Agent Registry (`odr.exe`) server definition ([`mcp/server.json`](mcp/server.json)).
4. **Public Issue Tracker & Changelogs** — Structured bug reports, feature requests, [`CHANGELOG.md`](CHANGELOG.md), [`SECURITY.md`](SECURITY.md), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

> **Architecture Note:** Core desktop engine source repositories (`logicflow-core`, `aeon-engine`, `omnihub`) are maintained as private proprietary repositories by Delgado Creative Enterprises LLC. All public verification keys, signed update manifests, open-source attributions, MCP schemas, and issue workflows live transparently here.

---

## 1. Official Offline Installers & SHA-256 Checksums

All installers target **Windows 10 (version 1607 / build 14393+) and Windows 11 (`x64`)** and ship with **0 telemetry by default (`ConsentLevel.None`)**.

| Product | Version | Edition / Pricing | Size (Bytes) | SHA-256 Checksum | Direct Download / WinGet |
| :--- | :--- | :--- | ---: | :--- | :--- |
| **OmniHub** | `v1.0.0` | **$0.00 Forever** | `10,518,528` | `F48B03FB255BB1861405934FE76E1DB3D0B25DC6977E3D5DC73C4F4359DB4C8A` | [`OmniHubSetup.exe`](https://delgadologic.tech/downloads/OmniHubSetup.exe)<br>`winget install DelgadoLogic.OmniHub` |
| **LogicFlow** | `v1.0.0` | **Free ($0 Personal)** · Community ($0 Opt-In) · Pro Launching in 2027 ($19.99 / $14.99 Launch Offer) | `184,792,064` | `45990406C8EF85DF80F1B800E8ABC469F324E7B70497B968689AB449AFB050B3` | [`LogicFlowSetup.exe`](https://delgadologic.tech/downloads/LogicFlowSetup.exe)<br>`winget install DelgadoLogic.LogicFlow` |
| **Aeon Browser** | `v0.23.0` | **Free Developer Preview ($0 Forever, Unlimited Local AI)** · Pro Launching in 2027 ($2.99/mo or $24.99/yr) | `34,383,360` | `9F684DDDB288C0D48C6F40265B24F1B02238D45842E896D14B3484E19FEDFA5E` | [`AeonSetup.exe`](https://delgadologic.tech/downloads/AeonSetup.exe)<br>`winget install DelgadoLogic.AeonBrowser` |

### Verify Any Downloaded Installer in PowerShell

```powershell
Get-FileHash .\OmniHubSetup.exe, .\LogicFlowSetup.exe, .\AeonSetup.exe -Algorithm SHA256 | Format-List Algorithm, Hash, Path
```

Live machine-readable manifests:
- **Downloads Manifest**: [`https://delgadologic.tech/downloads-manifest.json`](https://delgadologic.tech/downloads-manifest.json)
- **Product Catalog API**: [`https://api.delgadologic.tech/v1/products`](https://api.delgadologic.tech/v1/products)
- **OTA Stable Channels**:
  - [`https://api.delgadologic.tech/v1/update/omnihub/stable`](https://api.delgadologic.tech/v1/update/omnihub/stable)
  - [`https://api.delgadologic.tech/v1/update/logicflow/stable`](https://api.delgadologic.tech/v1/update/logicflow/stable)
  - [`https://api.delgadologic.tech/v1/update/aeon/stable`](https://api.delgadologic.tech/v1/update/aeon/stable)

---

## 2. Pinned DelgadoLogic Ed25519 Root Verification Key

Every DelgadoLogic application compiles in the pinned RFC 8032 Ed25519 public key below (also published at [`keys/delgadologic_root_v1.pub.pem`](keys/delgadologic_root_v1.pub.pem) and [`https://api.delgadologic.tech/v1/keys/delgadologic_root_v1.pub.pem`](https://api.delgadologic.tech/v1/keys/delgadologic_root_v1.pub.pem)):

```text
Raw 32-Byte Public Key (Hex):
05fa079d2d35e2682ec7d7cd1f07b4cf344f12a568cb438e27ee6d56f7eeddae

Raw 32-Byte Public Key (Base64):
BfoHnS014mgux9fNHwe0zzRPEqVoy0OOJ+5tVvfu3a4=

SPKI PEM:
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEABfoHnS014mgux9fNHwe0zzRPEqVoy0OOJ+5tVvfu3a4=
-----END PUBLIC KEY-----
```

---

## 3. Product Ecosystem Overview

### OmniHub (`v1.0.0` · .NET 10.0 LTS · `$0.00` Forever)
- **`Alt+Space` Universal Launcher**: Instant Win32 command bar across local apps, files, 16+ allowlisted `lf.exe` diagnostics, live Aeon Browser tabs (`\\.\pipe\aeon-agent`), and `@ai` local inference (`OmniBroker` `http://127.0.0.1:38145`).
- **Shared GGUF Model Vault**: Hardware-aware 1-click downloads (`Gemma 4 E2B/E4B`, `Qwen3-4B`, `bge-small-en-v1.5`) deduplicated across apps via NTFS `CreateHardLinkW`.
- **1-Click Unified 55-Tool MCP Hub**: Automatic configuration for Claude Desktop, Cursor, VS Code, Windsurf, Antigravity, and Windows 11 `odr.exe` Agent Registry.

### LogicFlow (`v1.0.0` · .NET 10.0 LTS · `$0` Free Personal / Pro Launching in 2027)
- **LogicFlow Free (`$0`, 0 telemetry)**: Unlocks all 8 interactive personal modules — Junk Cleaner, Memory Optimizer, `/boost` Game Mode, 16-rule Defender & Windows AI Privacy Hardener, Registry Surgeon (with `.reg` rollback), NTFS WOF Game Vault Compression, HyperStore `FastCDC` + `BLAKE3` + `Zstandard` `.lfc` pack/unpack, and unlimited local Gemma 4 E2B AI (`lf.exe` CLI: 10 groups, 58 subcommands).
- **LogicFlow Community (`$0`, voluntary opt-in)**: Shares pseudonymous `Standard` diagnostics (`installId` with 0 IP persistence and self-service erasure) to unlock the Crowd-Sourced Driver Compatibility Index & Hardware Benchmarks. Turning diagnostics off reverts cleanly to Free with all personal tools unlocked.
- **LogicFlow Pro (`$19.99` perpetual v1.x · `$14.99` 60-day launch promo · 60-day refund guarantee)**: Commercial & technician servicing rights (up to 3 PCs), 24/7 autonomous `LogicFlowAgent` Windows Service, and Lazarus raw sector/MFT carving.

### Aeon Browser (`v0.23.0` · Win32/DWM C++ & Rust · `$0` Free Developer Preview / Pro Launching in 2027)
- **128,000+ C++ Shields & Camoufox Stealth**: Native ad/tracker blocking, non-blocking DoH CNAME uncloaking, per-site C++ allowlist exceptions, Canvas/WebGL/AudioContext fingerprint protection, and 0 Google background pings.
- **AeonCE v2.0 Rust Smart SOCKS5 Router (`aeon_router.dll`)**: User-mode ByeDPI TLS ClientHello SNI record splitting, direct-IP RFC 8484 DoH with poison-IP filtering, embedded pure-Rust `arti-client` 3-hop Tor + `.onion` v3 hidden services, bundled Tor Project `snowflake-client.exe` (`v2.15.5`) WebRTC censorship bridge (China/Iran/GFW), Psiphon/Shadowsocks Firewall Mode, and Custom Local SOCKS5 upstream chaining.
- **Local AI, Extensions & Productivity**: WebView2 Manifest V3 extension support (Bitwarden, 1Password, Dark Reader), 1-click Chrome/Edge/Brave/Firefox/Zen importer, `Alt+T` in-page Local AI Page Translation, Windows COM native spellcheck, 49 WebMCP browser tools with prompt-injection fencing, Sentinel Download Shield, and Game-Sync auto tab hibernation.

---

## 4. Support, Issues & Security Disclosures

- **Bug Reports & Feature Requests**: Open an issue in [DelgadoLogic/delgadologic-suite/issues](https://github.com/DelgadoLogic/delgadologic-suite/issues)
- **Community Q&A**: [DelgadoLogic Discussions](https://github.com/orgs/DelgadoLogic/discussions)
- **Technical Support**: `support@delgadologic.tech` (Mon–Fri, 9:00 AM – 5:00 PM EST)
- **Security Vulnerabilities (Private CVD)**: Email **`security@delgadologic.tech`** or see [`SECURITY.md`](SECURITY.md) & [`/.well-known/security.txt`](https://delgadologic.tech/.well-known/security.txt) — please never report undisclosed security vulnerabilities in public issues.

---

*© 2026 Delgado Creative Enterprises LLC d/b/a DelgadoLogic · 6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA · Minimum User Age: 18+*
