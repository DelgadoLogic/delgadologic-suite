# Changelog — DelgadoLogic Product Suite

All notable public release changes across **OmniHub**, **LogicFlow**, **Aeon Browser**, and **`@delgadologic/aeon-mcp`** are documented in this file (and syndicated via [`https://delgadologic.tech/changelog`](https://delgadologic.tech/changelog) and [`https://delgadologic.tech/feed.xml`](https://delgadologic.tech/feed.xml)).

---

## Aeon Browser `v0.26.0` & `@delgadologic/aeon-mcp v0.26.0` (`60` Tools · `x64` + `ARM64`) — Developer Preview (2026-12-25)

- **Installers & Packages**:
  - `AeonSetup.exe` (`x64` · `34,464,256` bytes · SHA-256 `C4A995265ED559E5654ADFEA24425B58F2EA0FC2E06E04D14E24BDD70B9EC547`)
  - `AeonSetup_arm64.exe` (`arm64` `0xAA64` · `33,712,128` bytes · SHA-256 `FBD0E3B5EFAE1C8A1F79D9AA41851AA3AA98F39C606125357C396CC011A490BD`)
  - `DelgadoLogic.AeonBrowser_0.26.0.0_x64.msix` (`31,992,492` bytes · SHA-256 `EAE8632FC2AD9FF202294428C1CBE1EB019B42E07E6A9C5BF1D51EE0F25C7132`)
  - `DelgadoLogic.AeonBrowser_0.26.0.0_arm64.msix` (`30,714,204` bytes · SHA-256 `E4527C967A99D9FFC77FE1AC3D40A8663178D25010CDE6E884081506F57321E9`)
  - `AeonBrowser_Portable_v0.26.0_win-arm64.zip` (`30,271,999` bytes · SHA-256 `AA19E8A4CA5D7A60A17766414982D4810246A3079308DA6ECAE6E60BCE449BAA`)

- **Instant Background Tab Memory Hibernation (`Ctrl+Shift+M` + `AppMenu` + `ui.memory_saver` Named-Pipe Bridge)**:
  - Suspends non-active, non-visible Split-View background WebView2 tabs (`ICoreWebView2_3::TrySuspend` + instant restore-URL/title bookmarking), renders anti-aliased GDI+ sleeping indicator badges (`Segoe Fluent Icons`, `SmoothingModeHighQuality` + `PixelOffsetModeHalf`), and auto-wakes tabs on focus while exposing `ui.memory_saver` on `\\.\pipe\aeon-agent` for OmniHub `v1.2.0` Focus Boost.
- **Upgraded `Ctrl+K` Obsidian Command Palette**:
  - Anti-aliased command overlay supporting instant fuzzy tab jump, Workspace Tab Group switching (`Work` / `Research` / `Sovereign`), `Split View (Ctrl+Shift+S)`, `Reader Mode + Local AI TL;DR (Alt+R)`, and `Hibernate Background Tabs — Free RAM for Local AI (Ctrl+Shift+M)`.
- **60-Tool Unified MCP Server (`@delgadologic/aeon-mcp v0.26.0`)**:
  - Added `aeon_extract_structured` (zero-interpolation parameterized CDP `cdpCallFunction` extraction of headings, 2D tables, safe links, JSON-LD, meta, and code blocks sanitized via 4-layer `prompt-guard` + active cryptographic nonce), `aeon_compare_panes` (dual-pane Split-View diffing), and `aeon_session_playbook` (portable zero-credential JSON workspace export/import/validate enforcing `<= 64` tabs, `<= 256 KiB` cap, prototype-pollution key rejection, and atomic pre-dispatch `assertAllowedNavigationUrl` SSRF validation).

---

## OmniHub `v1.2.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `OmniHubSetup.exe` (`x64` · `10,587,648` bytes · SHA-256 `6AFFB697DAF08E1A79EFC2555E35DF24E8E7245CA310CD75DD561BDE6C8F0AD1`)
  - `DelgadoLogic.OmniHub_1.2.0.0_x64.msix` (`6,835,127` bytes · SHA-256 `E0A62F7F9DB97AD15ADD10EC27CADB95BBB858A65284468F0E4B2B133134ECDD`)
  - `DelgadoLogic.OmniHub_1.2.0.0_arm64.msix` (`6,822,979` bytes · SHA-256 `402C457ECF970A4949B61AF036BDC63BD42AC139864D699822EE96441A89690A`)
  - `OmniHub_Portable_v1.2.0_win-arm64.zip` (`6,849,340` bytes · SHA-256 `56F377FBF25FF431357D54B7AC4607E2F11EA7BA2AD41274CAD86C6F9B1CD310`)

- **1-Click Cross-Suite `"AI & Gaming Focus Boost"` Orchestrator (`SuiteFocusBoostService` + `suite.focus_boost`)**:
  - Pinned `#1` action in `Ctrl+Alt+Space` `QuickLauncherWindow`, live Hero Card on `MainWindow`, and `suite.focus_boost` RPC over `\\.\pipe\delgadologic-omnihub` (64 KiB cap, current-user SID ACL). Orchestrates before/after `GlobalMemoryStatusEx` physical RAM sampling, Aeon `v0.26.0` `ui.memory_saver` background tab hibernation, LogicFlow `v1.2.0` working-set reclamation, and `OmniBroker` (`127.0.0.1:38145`) GGUF readiness with strict 3s per-step fault isolation.
- **60-Tool MCP Hub Baseline & Dependency Hardening**:
  - Aligned suite baselines (`LogicFlowBaselineVersion = "1.2.0"`, `AeonBaselineVersion = "0.26.0"`) and `.NET 10.0 LTS` build/test dependency matrices.

---

## LogicFlow `v1.2.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `LogicFlowSetup.exe` (`x64` · `185,033,216` bytes · SHA-256 `B38F20C9D2D118B07526BBF3B3BA2FB091839A00FE279F9D0C758A4BE448A8C3`)
  - `LogicFlowSetup_arm64.exe` (`arm64` · `177,101,824` bytes · SHA-256 `794050CFDE6685844EF8595A64682B158A032F9AA1407C427C45BAF3F344AC32`)
  - `DelgadoLogic.LogicFlow_1.2.0.0_x64.msix` (`171,737,666` bytes · SHA-256 `B46411941BE4680826337BAC0520BDE167F7B668FB5AFE406DA0C9874CC792D8`)
  - `DelgadoLogic.LogicFlow_1.2.0.0_arm64.msix` (`164,285,055` bytes · SHA-256 `66999072440483CB7FBC3D0BF054DAF7C94EEE330773246CD5ADD38EA55A083F`)

- **Deterministic Zero-Delete Cleanup Dry-Run & Byte-Preview Engine (`CleanupDryRunEngine`)**:
  - Unlocked at `$0` in LogicFlow Free via Dashboard 1-click *"Preview Cleanup (Dry-Run)"* and headlessly via `lf clean --dry-run [--categories ...] [--json]`. Enumerates `%TEMP%`, DirectX/GPU shader caches, transient browser caches, crash dumps, and thumbnails strictly read-only (`0` deletes, `0` writes), vetoes NTFS `FileAttributes.ReparsePoint` junctions/symlinks prior to traversal, skips locked handles, and enforces hard protected-path exclusions for `.ssh`, credentials, DPAPI vaults, browser logins, and user documents.
- **Sub-250ms Fast Cross-Suite Health Snapshot (`lf status --json`)**:
  - Emits `{ version: "1.2.0", edition, techSessionRemainingHours, cpuPercent, ramUsedMb, ramTotalMb, systemDriveFreeGb, sentinelReady: true }` in `< 250ms` for OmniHub Focus Boost and RMM scripts.

---

## Aeon Browser `v0.25.0` & `@delgadologic/aeon-mcp v0.25.0` (`x64` + `ARM64`) — Developer Preview (2026-12-25)

- **Installers & Packages**:
  - `AeonSetup.exe` (`x64` · `34,450,432` bytes · SHA-256 `549F8983AF49996DA29A33944C80AFC0A9E578205F2B2C8DE5F213FB5C382450`)
  - `AeonSetup_arm64.exe` (`arm64` `0xAA64` · `33,662,464` bytes · SHA-256 `BA3428A2D3F67EC76DA741594B63717B267174E90D92C4DFA77C3AB37A85A1DE`)
  - `DelgadoLogic.AeonBrowser_0.25.0.0_x64.msix` (`31,960,747` bytes · SHA-256 `1A01E4E63D0E8402E66474F8A16CBCEE79FBCE7273AA2138DE09B81DD768770D`)
  - `DelgadoLogic.AeonBrowser_0.25.0.0_arm64.msix` (`30,681,487` bytes · SHA-256 `B2B08F5B0C1D045FACF53481C8F85993EA34AEBB7CAC23B3CF28E21FFF7FEFAD`)
  - `AeonBrowser_Portable_v0.25.0_win-arm64.zip` (`30,237,157` bytes · SHA-256 `F80E0EAFCB3A837BCAE4EC54C9DAD25674D21D8317D7ED1AA826126919851136`)

- **Native Windows `ARM64` (`0xAA64`) + `x64` Dual-Architecture Builds, Side-by-Side Split-View (`Ctrl+Shift+S`), and Workspace Tab Groups (`57` Unified MCP Tools)**.

---

## OmniHub `v1.1.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `OmniHubSetup.exe` (`x64` · `10,566,656` bytes · SHA-256 `1A8A19AAC956FF03C2CCD42C448773A43847360EEA2E4C41CC5E35A8867B9E28`)
  - `DelgadoLogic.OmniHub_1.1.0.0_x64.msix` (`6,820,116` bytes · SHA-256 `BC7DF5FA74CA93B3A52D9F92A9F23879C7DD1D7913BEE39E788ACACB531CC640`)
  - `DelgadoLogic.OmniHub_1.1.0.0_arm64.msix` (`6,807,945` bytes · SHA-256 `AAA5607722F40495296D152F464C9BD0E98B6945BA1E34DDB4ED31BAE8420334`)
  - `OmniHub_Portable_v1.1.0_win-arm64.zip` (`6,831,665` bytes · SHA-256 `0F88D1AF4AE31E53DD04412E0B7640B402E314C688F439A184ECA1A7EE2F104F`)

- **Global `Ctrl+Alt+Space` Quick-Launcher HUD, Zero-UAC `HKCU\Software\Classes` Windows Explorer Context-Menu Verbs, and 64 KiB Named-Pipe Control Plane**.

---

## LogicFlow `v1.1.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `LogicFlowSetup.exe` (`x64` · `184,986,112` bytes · SHA-256 `552647711A0FD71F1C19EA18095BFD2BCEA8A4DE55AE885FB7B5FBFCCFE3D941`)
  - `LogicFlowSetup_arm64.exe` (`arm64` · `177,056,768` bytes · SHA-256 `F397AAE6C70A9922AF9F42117126FE6E82714B3B8E6E1BB44E7EABE5E77D21A0`)
  - `DelgadoLogic.LogicFlow_1.1.0.0_x64.msix` (`171,694,058` bytes · SHA-256 `919EC1A3956EDA86EA44D4230FFAC07656F9504599D80C767176681D679D1E21`)
  - `DelgadoLogic.LogicFlow_1.1.0.0_arm64.msix` (`164,252,498` bytes · SHA-256 `922CB8B602DF5F1B5C6AB1282F78120D48488E679A6AF941AA86FCA6EAAE13A7`)

- **Multi-PC Fleet Executive HTML Report Aggregator (`FleetReportAggregator`), `HyperStore .lfc` Visual Archive Browser/Diff/Extractor (`LfcDiffEngine`), and `LF-TECH` (`$149/yr`) 72h Ephemeral USB Tokens**.

---

## Aeon Browser `v0.24.0` & `@delgadologic/aeon-mcp v0.24.0` — Developer Preview (2026-12-25)

- **Closed-Shadow-DOM Obsidian Reader Mode (`Alt+R`) + 0-Cloud Local AI TL;DR, 210px Vertical Tab Sidebar (`Ctrl+Shift+V`), Sentinel Deep-Audit, and 4-Layer WebMCP Prompt-Injection Firewall**.

---

## Aeon Browser `v0.23.0` — Developer Preview (2026-12-20)

- **Censorship Circumvention & Smart SOCKS5 (`aeon_router.dll` AeonCE v2.0)**, **128,500+ C++ Shields, `Alt+T` Local AI Page Translation, MV3 Extensions & 1-Click Browser Importer**.

---

## OmniHub `v1.0.0` & LogicFlow `v1.0.0` — Initial .NET 10.0 LTS Release (2026-12-09)

- Initial public release of **OmniHub** (`$0.00` Forever) and **LogicFlow** (`ConsentLevel.None` zero default telemetry).