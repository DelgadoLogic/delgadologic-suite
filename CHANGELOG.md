# Changelog — DelgadoLogic Product Suite

All notable public release changes across **OmniHub**, **LogicFlow**, and **Aeon Browser** are documented in this file.

---

## Aeon Browser `v0.23.0` — Developer Preview (2026-12-20)

- **Installer**: `AeonSetup.exe` (`34,383,360` bytes · SHA-256 `9F684DDDB288C0D48C6F40265B24F1B02238D45842E896D14B3484E19FEDFA5E`)
- **Censorship Circumvention & Smart SOCKS5 (`aeon_router.dll` AeonCE v2.0)**:
  - Bundled official Tor Project `snowflake-client.exe` (`v2.15.5`, BSD-3-Clause) and enabled `arti-client` (`0.48.0`) `pt-client`, `bridge-client`, and `onion-service-client` for zero-server-cost WebRTC domain-fronted Snowflake bridging (China/Iran/GFW) and native `.onion` v3 routing, with automatic direct-Tor → Snowflake failover.
  - Added built-in Rust user-mode ByeDPI TLS ClientHello SNI record splitting and direct-IP RFC 8484 DoH with poison-IP filtering.
  - Wired Custom Local SOCKS5 upstream proxy chaining (`#proxy_host`, `#proxy_port`) for local `Xray` / `VLESS-REALITY` / `sing-box` / `SSH -D` clients.
  - Added 1-click session-preserving transport relaunch (`--restore-session`) when switching between Direct HTTP/3 QUIC and Loopback Tunnel modes.
- **128,000+ C++ Shields & Non-Blocking CNAME Uncloaking**:
  - Upgraded `DnsResolver::UncloakCnameAsync` + `NativeAdBlock::ShouldBlockRequestNonBlocking` (`0 ms` UI-thread cost), wired native C++ per-site shield exceptions (`shield_allowlist.txt`), and surfaced live `cnameUncloaked` counters in `aeon://shields` and `ShieldHUD`.
- **Local AI Page Translation & Native OS Spellcheck**:
  - Added `Alt+T` (**Translate page (Local AI)**) powered by local `OmniBroker` (`127.0.0.1:38145`) with `<0.1 ms` UTF-8 script + stopword language detection (`0` cloud calls).
  - Upgraded `aeon_spell` with automatic zero-byte fallback to Windows 10/11 COM `ISpellCheckerFactory` across all installed OS dictionaries.
- **Extensions, Migration & Interoperability**:
  - Native WebView2 Manifest V3 extension support (Bitwarden, 1Password, Dark Reader), 1-click Chrome/Edge/Brave/Firefox/Zen profile importer, Sentinel Download Shield (`WinVerifyTrust` + NTFS MOTW + SHA-256), and Game-Sync background tab hibernation.

---

## OmniHub `v1.0.0` — Stable (2026-12-09)

- **Installer**: `OmniHubSetup.exe` (`10,518,528` bytes · SHA-256 `F48B03FB255BB1861405934FE76E1DB3D0B25DC6977E3D5DC73C4F4359DB4C8A`)
- **Free Forever (`$0.00`) .NET 10.0 LTS Command Center**:
  - Global `Alt+Space` floating launcher across installed apps, files, 16+ allowlisted `lf.exe` diagnostics, live Aeon Browser tabs, and `@ai` local copilot queries.
  - Shared GGUF AI Model Vault (`Gemma 4 E2B/E4B`, `Qwen3-4B`, `bge-small-en-v1.5`) with hardware-aware recommendations and zero-copy NTFS `CreateHardLinkW` deduplication.
  - 1-click Unified 55-Tool Local MCP Hub configuration for Claude Desktop, Cursor, VS Code, Windsurf, Antigravity, and Windows 11 `odr.exe` Agent Registry (`mcp/server.json`).
  - Default-off telemetry (`ConsentLevel.None`), HyperStore `.lfc` Vault snapshots, and RFC 8032 Ed25519 + SHA-256 verified updates.

---

## LogicFlow `v1.0.0` — Generous-First Stable Release (2026-12-09)

- **Installer**: `LogicFlowSetup.exe` (`184,792,064` bytes · SHA-256 `45990406C8EF85DF80F1B800E8ABC469F324E7B70497B968689AB449AFB050B3`)
- **Generous-First Edition Architecture (Self-Contained .NET 10.0 LTS)**:
  - **LogicFlow Free (`$0.00`, `ConsentLevel.None` — 0 telemetry)**: Unlocks all 8 interactive personal modules (Dashboard, Sentinel 16-rule Defender & Windows 11 24H2/25H2 Recall/Click-to-Do Hardener, Guardian `/boost` & Memory Optimizer, HyperStore `FastCDC` + `BLAKE3` + `Zstd` `.lfc` pack/unpack & NTFS WOF Game Vault, Resource Monitor, Toolbox, Lazarus file undelete, Registry Surgeon with `.reg` rollback) + unlimited local Gemma 4 E2B AI and `lf.exe` CLI (10 groups, 58 subcommands).
  - **LogicFlow Community (`$0.00`, voluntary opt-in)**: Pseudonymous `installId` diagnostics (0 IP persistence, self-service erasure) unlocking the Crowd-Sourced Driver Compatibility Index & Hardware Benchmarks; turning telemetry off reverts cleanly to Free with all personal tools unlocked.
  - **LogicFlow Pro (`$19.99` perpetual v1.x · `$14.99` launch promo · Launching in 2027 · 60-day refund guarantee)**: Commercial/MSP rights (3 PCs), 24/7 autonomous `LogicFlowAgent` Windows Service, and Lazarus raw sector/MFT carving.
