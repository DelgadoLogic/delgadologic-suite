# Changelog — DelgadoLogic Product Suite

All notable public release changes across **OmniHub**, **LogicFlow**, **Aeon Browser**, and **`@delgadologic/aeon-mcp`** are documented in this file.

---

## Aeon Browser `v0.25.0` & `@delgadologic/aeon-mcp v0.25.0` (`x64` + `ARM64`) — Developer Preview (2026-12-25)

- **Installers & Packages**:
  - `AeonSetup.exe` (`x64` · `34,450,432` bytes · SHA-256 `549F8983AF49996DA29A33944C80AFC0A9E578205F2B2C8DE5F213FB5C382450`)
  - `AeonSetup_arm64.exe` (`arm64` `0xAA64` · `33,662,464` bytes · SHA-256 `BA3428A2D3F67EC76DA741594B63717B267174E90D92C4DFA77C3AB37A85A1DE`)
  - `DelgadoLogic.AeonBrowser_0.25.0.0_x64.msix` (`31,960,747` bytes · SHA-256 `1A01E4E63D0E8402E66474F8A16CBCEE79FBCE7273AA2138DE09B81DD768770D`)
  - `DelgadoLogic.AeonBrowser_0.25.0.0_arm64.msix` (`30,681,487` bytes · SHA-256 `B2B08F5B0C1D045FACF53481C8F85993EA34AEBB7CAC23B3CF28E21FFF7FEFAD`)
  - `AeonBrowser_Portable_v0.25.0_win-arm64.zip` (`30,237,157` bytes · SHA-256 `F80E0EAFCB3A837BCAE4EC54C9DAD25674D21D8317D7ED1AA826126919851136`)

- **Native Windows `ARM64` (`0xAA64`) + `x64` Dual-Architecture Builds**:
  - Cross-compiled `Aeon.exe` (MSVC ARM64 + WebView2 `arm64`), `aeon_router.dll` (`aarch64-pc-windows-msvc`), and static native Go `arm64` `snowflake-client.exe` (`v2.15.5`) for zero-emulation execution on Snapdragon X Elite/Plus Windows 11 Copilot+ laptops alongside `x64` desktops.
- **Side-by-Side Split-View Dual Panes (`Ctrl+Shift+S` + Toolbar/AppMenu + MCP `aeon_split_view`)**:
  - Genuine dual-WebView2 side-by-side workspace panes (`50/50` split + draggable anti-aliased `4px` splitter rail and active-pane focus ring), strictly blocking privileged internal pages (`aeon://passwords`, `aeon://settings`, `javascript:`, `file://`, and SSRF destinations) in secondary panes.
- **Color-Coded Workspace Tab Groups (`Work`, `Research`, `Sovereign` & Custom + MCP `aeon_workspace_group`)**:
  - Anti-aliased GDI+ (`SmoothingModeHighQuality` + `PixelOffsetModeHalf`) group pills across both Vertical Tab Sidebar (`Ctrl+Shift+V`) and Horizontal Tab Strip, persisted across sessions (`SessionManager` `--restore-session`) and exposed via `@delgadologic/aeon-mcp v0.25.0` (now **57 Unified MCP Tools**).

---

## OmniHub `v1.1.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `OmniHubSetup.exe` (`x64` · `10,566,656` bytes · SHA-256 `1A8A19AAC956FF03C2CCD42C448773A43847360EEA2E4C41CC5E35A8867B9E28`)
  - `DelgadoLogic.OmniHub_1.1.0.0_x64.msix` (`6,820,116` bytes · SHA-256 `BC7DF5FA74CA93B3A52D9F92A9F23879C7DD1D7913BEE39E788ACACB531CC640`)
  - `DelgadoLogic.OmniHub_1.1.0.0_arm64.msix` (`6,807,945` bytes · SHA-256 `AAA5607722F40495296D152F464C9BD0E98B6945BA1E34DDB4ED31BAE8420334`)
  - `OmniHub_Portable_v1.1.0_win-arm64.zip` (`6,831,665` bytes · SHA-256 `0F88D1AF4AE31E53DD04412E0B7640B402E314C688F439A184ECA1A7EE2F104F`)

- **Global `Ctrl+Alt+Space` Floating Quick-Launcher HUD (`QuickLauncherWindow`)**:
  - Frameless `#060A14` dark-obsidian Spotlight/Raycast-style command bar (`DWMWCP_ROUND` + `DWMWA_BORDER_COLOR`, instant fuzzy search, keyboard navigation) triggering live cross-suite RAM optimization, Sentinel Deep-Audit, HyperStore `.lfc` packing, Aeon Reader Mode launches, Single/Fleet HTML reports, and GGUF model switching.
- **Zero-UAC Per-User (`HKCU\Software\Classes`) Windows Explorer Context-Menu Verbs**:
  - Opt-in UI toggle & CLI switches (`--register-shell`, `--unregister-shell`) adding right-click verbs (*"Deep-Audit with LogicFlow Sentinel"*, *"Pack Folder to HyperStore .lfc Archive"*, *"Summarize in Aeon Local AI"*) with canonical path resolution, UNC/device rejection, `FileAttributes.ReparsePoint` rejection, and 0 `HKLM` / 0 UAC requirements.
- **64 KiB Named-Pipe Suite Control Plane**:
  - Bounded 64 KiB JSON-RPC server over `\\.\pipe\delgadologic-omnihub` (`suite.status`, `logicflow.audit_file`, `logicflow.optimize_ram`, `aeon.open_url`, `omnibroker.models`) with live Ed25519 + Authenticode trust telemetry cards.

---

## LogicFlow `v1.1.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `LogicFlowSetup.exe` (`x64` · `184,986,112` bytes · SHA-256 `552647711A0FD71F1C19EA18095BFD2BCEA8A4DE55AE885FB7B5FBFCCFE3D941`)
  - `LogicFlowSetup_arm64.exe` (`arm64` · `177,056,768` bytes · SHA-256 `F397AAE6C70A9922AF9F42117126FE6E82714B3B8E6E1BB44E7EABE5E77D21A0`)
  - `DelgadoLogic.LogicFlow_1.1.0.0_x64.msix` (`171,694,058` bytes · SHA-256 `919EC1A3956EDA86EA44D4230FFAC07656F9504599D80C767176681D679D1E21`)
  - `DelgadoLogic.LogicFlow_1.1.0.0_arm64.msix` (`164,252,498` bytes · SHA-256 `922CB8B602DF5F1B5C6AB1282F78120D48488E679A6AF941AA86FCA6EAAE13A7`)

- **Multi-PC Fleet Executive HTML Report Aggregator (`FleetReportAggregator`)**:
  - `lf report --export-node-json <node.json>` and `lf report --fleet-dir <dir> --out <fleet.html> [--shop "<name>"] [--json]` (+ 1-click Dashboard action) aggregate `2..500` machine diagnostics (`<= 16 MiB` bounded JSON, `MaxDepth = 32`, reparse-point & UNC guards) into a self-contained `#060A14` dark-obsidian + `@media print` white **Fleet Executive Service Summary** with strict `HtmlEncode` and inline `default-src 'none'` CSP.
- **`HyperStore .lfc` Visual Archive Browser, Snapshot Diff & Single-File Extractor (`LfcDiffEngine`)**:
  - `lf archive inspect`, `lf archive diff <old.lfc> <new.lfc>`, and `lf archive extract <a.lfc> --entry "<relPath>" --out "<destDir>"` (+ interactive Dashboard HyperStore view) inspect logical vs. deduplicated FastCDC chunk metrics, diff snapshots (`Added`/`Modified`/`Deleted`/`Unchanged` + shared chunks), and extract single files with fail-closed zip-slip and NTFS junction guards.
- **Commercial B2B Technician Tier (`LF-TECH`, `$149/yr`) & Pricing Alignment**:
  - Added roaming `--portable-tech` USB technician licensing with **72-hour ephemeral non-HWID-consuming tokens** (`lf license --tech-cleanup` wipe) and 1-click HTML/Print Client Service & Lazarus SHA-256 Recovery Certificates, alongside **Free (`$0` Forever)**, **Pro 3-PC (`$14.99` 60-day launch promo / `$24.99` regular, `+$9.99` 5-PC Power bump)**, and **Business 10-Pack (`LF-TEAM10`, `$79` launch / `$99` regular)**.

---

## Aeon Browser `v0.24.0` & `@delgadologic/aeon-mcp v0.24.0` — Developer Preview (2026-12-25)

- **Closed-Shadow-DOM Obsidian Reader Mode (`Alt+R`) & 0-Cloud Local AI TL;DR**:
  - Distraction-free `#060A14` Reader Mode with `OmniBroker` (`127.0.0.1:38145`) Local AI TL;DR and deterministic offline TF-IDF extractive fallback (`0` `.innerHTML` sinks).
- **Anti-Aliased 210px Vertical Tab Sidebar (`Ctrl+Shift+V`) & Sentinel Deep-Audit**:
  - DPI-scaled GDI+ vertical rail + 1-click `Sentinel Deep Audit` (BCrypt SHA-256, `WinVerifyTrust` Authenticode, PE `ASLR`/`DEP`, Shannon entropy, `:Zone.Identifier` MOTW) in `aeon://downloads`.
- **4-Layer WebMCP Prompt-Injection Firewall (`prompt-guard.ts` + `url-guard.ts`)**:
  - Unicode Tag `U+E0000..U+E007F` stripping, `DOMSnapshot` invisible CSS/contrast pruning, CSPRNG-nonced `<UNTRUSTED_WEB_CONTENT>` fences, `INJECTION_GATE` human approval enforcement, and full IPv4/IPv6/IMDS/octal/DNS-rebinding SSRF blocking.

---

## Aeon Browser `v0.23.0` — Developer Preview (2026-12-20)

- **Censorship Circumvention & Smart SOCKS5 (`aeon_router.dll` AeonCE v2.0)**:
  - Bundled Tor Project `snowflake-client.exe` (`v2.15.5`, BSD-3-Clause) + pure-Rust `arti-client` (`0.48.0`) `.onion` v3 & WebRTC Snowflake bridging, user-mode ByeDPI TLS ClientHello SNI splitting, direct-IP RFC 8484 DoH poison filtering, and Custom SOCKS5 chaining.
- **128,500+ C++ Shields, `Alt+T` Local AI Page Translation, MV3 Extensions & 1-Click Browser Importer**.

---

## OmniHub `v1.0.0` & LogicFlow `v1.0.0` — Initial .NET 10.0 LTS Release (2026-12-09)

- Initial public release of **OmniHub** (`$0.00` Forever, `Alt+Space` launcher, NTFS `CreateHardLinkW` GGUF vault, Unified Local MCP Hub) and **LogicFlow** (`ConsentLevel.None` zero default telemetry, Windows 11 24H2/25H2 Recall & Defender ASR Hardener, DirectStorage-safe WOF Game Compression, FastCDC + BLAKE3 `.lfc` HyperStore, and Lazarus NTFS `$MFT` + raw sector recovery).
