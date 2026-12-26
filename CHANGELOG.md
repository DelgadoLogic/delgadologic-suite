# Changelog — DelgadoLogic Product Suite

All notable public release changes across **OmniHub**, **LogicFlow**, **Aeon Browser**, and **`@delgadologic/aeon-mcp`** are documented in this file (and syndicated via [`https://delgadologic.tech/changelog`](https://delgadologic.tech/changelog) and [`https://delgadologic.tech/feed.xml`](https://delgadologic.tech/feed.xml)).

---

## Aeon Browser `v0.28.0` & `@delgadologic/aeon-mcp v0.28.0` (`64` Tools · `x64` + `ARM64`) — Developer Preview (2026-12-26)

- **Installers & Packages**:
  - `AeonSetup.exe` (`x64` · `34,541,056` bytes · SHA-256 `8BB0674B318F75909BFE3F8602E33585428BE36F46CAA6A2557279E33B3529D6`)
  - `AeonSetup_arm64.exe` (`arm64` `0xAA64` · `33,769,472` bytes · SHA-256 `728C90C80B8F22C7CB86267314BCAB02467B53B6629F8B915C59521CF59B8BE7`)
  - `DelgadoLogic.AeonBrowser_0.28.0.0_x64.msix` (`32,080,153` bytes · SHA-256 `534CC6413099905A6237D607A36BB8673E549130771F02C3BD730AEBEA06EF1D`)
  - `DelgadoLogic.AeonBrowser_0.28.0.0_arm64.msix` (`30,802,665` bytes · SHA-256 `FE6F4C23C17C5ABD4E4ABA69A7263948FA8071AC32934138199D15EE05E2AF6C`)
  - `AeonBrowser_Portable_v0.28.0_win-arm64.zip` (`30,356,063` bytes · SHA-256 `2A6BE3A20BFC56FF7B6563F03A870233A7FF98D7D06F1939066D7C9115073123`)

- **1-Click Offline `.mhtml` / Markdown Page Archiver (`Ctrl+S` + `AppMenu` + `Ctrl+K` + `page.archive`) & Full Menu Polish**:
  - Bounded WebView2 `Page.captureSnapshot` offline archival with optional 1-step `rag.ingest_file` local RAG indexing, live 4-way `25%..500%` `AppMenu` zoom + `F11` borderless fullscreen, dynamic `Sovereign Local` profile row, and `Ctrl+Shift+Del` Clear Browsing Data modal (`0` dead menu items).
- **Zero-Leak Closed-Shadow-DOM Local Clipboard Secret Guard (`ClipboardGuard`)**:
  - On-device `< 5ms` capture-phase paste DLP (`<= 256 KiB`, `0` network calls) detecting `sk-`, `ghp_`/`github_pat_`, `AKIA`, `AIza`, `[sr]k_live_`, `xox[baprs]-`, PEM private keys, `.env` secrets, and JWTs on external `http://`/`https://` pages inside `attachShadow({ mode: "closed" })`.
- **64-Tool Unified MCP Server (`@delgadologic/aeon-mcp v0.28.0`)**:
  - Added `aeon_archive_page` and `delgadologic_battery_standby_audit` (`64` exact unique tools, `1:1` handler bijection, `0` dead branches).

---

## OmniHub `v1.4.0` (`x64` + `ARM64`) — Stable (2026-12-26)

- **Installers & Packages**:
  - `OmniHubSetup.exe` (`x64` · `10,635,264` bytes · SHA-256 `EECBC438B0D0D2D8C8A449D1A737F91E02F2D7DBD5B8932CB286E6D2374A5A15`)
  - `DelgadoLogic.OmniHub_1.4.0.0_x64.msix` (`6,898,390` bytes · SHA-256 `A6435C01D6003B842809A6EC7C18F4FA9E05FDCF049536291D04E18297CECF0E`)
  - `DelgadoLogic.OmniHub_1.4.0.0_arm64.msix` (`6,886,242` bytes · SHA-256 `74A173FD911B49F9F4A76F6A8C69DED7EB7359CCA3B6DC05E707AF06B95559A2`)
  - `OmniHub_Portable_v1.4.0_win-arm64.zip` (`6,936,532` bytes · SHA-256 `D91B0DF0F18AD5CB20834DAF18233C4C721115ED0254312D2310C126A342C521`)

- **1-Click Encrypted Laptop-to-Laptop Migration Kit (`PcMigrationBundleService` · `.dlmig` + `WinGet`)**:
  - `DLMIG1` container encrypted with `PBKDF2-HMAC-SHA256` (`600,000` iterations) + `AES-256-GCM` (`<= 128 MiB`, `>= 10`-char passphrase, zero-partial-write in-memory GCM tag & zip-slip verification) packing `winget-packages.json`, `omnihub-settings.json`, `shared_rag.json`, and `aeon-portable-state.json` via `PcMigrationKitCard`, `Ctrl+Alt+Space` QuickLauncher, and `migration.status` RPC, plus CycloneDX 1.6 SBOM supply-chain attestation on `audit.delgadologic.tech`.

---

## LogicFlow `v1.4.0` (`x64` + `ARM64`) — Stable (2026-12-26)

- **Installers & Packages**:
  - `LogicFlowSetup.exe` (`x64` · `185,272,832` bytes · SHA-256 `D3E1B8EF49A6113B8568DDECACE4EA410A7E92E7EC0140C0D70136CB6CCC0B8F`)
  - `LogicFlowSetup_arm64.exe` (`arm64` · `177,342,464` bytes · SHA-256 `6E74C4375AC5D2CFA95E0311EDE5071BBAA1232C0A9DCE7EAEF1ECE07D8572EC`)
  - `DelgadoLogic.LogicFlow_1.4.0.0_x64.msix` (`172,000,695` bytes · SHA-256 `5AB3902C5B00BCEEAD86611E9021FCC268213BE5ABC2B49D7362602252CBC8F9`)
  - `DelgadoLogic.LogicFlow_1.4.0.0_arm64.msix` (`164,492,663` bytes · SHA-256 `3AA57C4A08CC654CB81DC4D46B80DB9250A46130EFB1D685120367024D506255`)

- **Native Laptop Battery Wear, Cycle-Count & Modern Standby (`S0` Drain) Auditor (`BatteryAndPowerAuditor` — Unlocked at `$0` Free)**:
  - Read-only Win32 `CallNtPowerInformation(SystemPowerCapabilities)` + `IOCTL_BATTERY_QUERY_INFORMATION` / `IOCTL_BATTERY_QUERY_STATUS` power diagnostics (`lf sys battery --json`, `lf sys migrate --json`, `<250ms` `lf status --json` `hasBattery`/`batteryHealthPct`/`standbyMode`, `PageMonitor` `BatteryAndStandbyCard`, and `WebUtility.HtmlEncode`-sanitized `LF-TECH` Single-PC & Fleet HTML battery tables).

---

## Aeon Browser `v0.27.0` & `@delgadologic/aeon-mcp v0.27.0` (`62` Tools · `x64` + `ARM64`) — Developer Preview (2026-12-25)

- **Installers & Packages**:
  - `AeonSetup.exe` (`x64` · `34,511,872` bytes · SHA-256 `5C40431909DA0F61465003BDB6335DB2C4EA3337C9402A347E73B87A53CA0E95`)
  - `AeonSetup_arm64.exe` (`arm64` `0xAA64` · `33,730,560` bytes · SHA-256 `00F7E1FB64CF28D16D228D563EBE4F8B40A6C39BF9116AF20570B6CB714BDC40`)
  - `DelgadoLogic.AeonBrowser_0.27.0.0_x64.msix` (`32,048,419` bytes · SHA-256 `A5BD255507F052BCFD4500C9394C65E725C62070F60C690E0AAA04EE867DA9EA`)
  - `DelgadoLogic.AeonBrowser_0.27.0.0_arm64.msix` (`30,768,913` bytes · SHA-256 `4B113F1182D26FA6F3C29F4626590ED4332982A879146A70609146EE750CB93C`)
  - `AeonBrowser_Portable_v0.27.0_win-arm64.zip` (`30,323,616` bytes · SHA-256 `09201D289AFB868F9ABBFEAEA17A46761FB1C379CFDE4121CEA775BEDC6C38B5`)

- **`aeon://intelligence` Zero-Cloud Local PDF & Log RAG Workspace**:
  - Origin-gated (`http://`/`https://` blocked) pure-DOM local document drop-zone (`0` `.innerHTML` sinks) indexing `.pdf`, `.md`, `.txt`, `.log`, and `.json` files over `\\.\pipe\delgadologic-omnihub` (`256 KiB` cap) with offline hybrid BM25 + Cosine chunk citations, paired with `146,000+` C++ Shields and `<= 64 KiB` Ed25519 `license.dllic` support.
- **62-Tool Unified MCP Server (`@delgadologic/aeon-mcp v0.27.0`)**:
  - Added `aeon_rag_ingest_document` (all-or-nothing pre-IPC validation blocking UNC/SMB/device/ADS/reparse/credential paths & `> 32 MiB` files, bounded `256 KiB` pipe reader, 4-layer `prompt-guard` + active `nonce` fencing) and `delgadologic_crash_diagnostics` (`shell: false` `execFile` `lf.exe sys crash --json` with flag-smuggling & path-traversal rejection; exact `62` unique tools, `1:1` handler bijection).

---

## OmniHub `v1.3.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `OmniHubSetup.exe` (`x64` · `10,614,784` bytes · SHA-256 `2E102DD44F74A23D8A99BDD2FDE00D40CA09D24F44830632DD911F1F2FF6DB71`)
  - `DelgadoLogic.OmniHub_1.3.0.0_x64.msix` (`6,877,428` bytes · SHA-256 `5E2234E33B515F679AD376C3D6A76339FCC095D63D92D5B7D724CCB4994F5D94`)
  - `DelgadoLogic.OmniHub_1.3.0.0_arm64.msix` (`6,865,263` bytes · SHA-256 `2092F834DAAC924E0D761DEF9126FB1DE22FAD4DB4E7A35AFA1115CC987BC42D`)
  - `OmniHub_Portable_v1.3.0_win-arm64.zip` (`6,910,243` bytes · SHA-256 `EA043BBA75A7DBCB73826C09B8FADF62C712DC29637B63F6803ACA11FB3B1642`)

- **Zero-Cloud Local PDF & Log RAG Extractor (`LocalDocumentExtractor` + `SharedRagIndexService`)**:
  - Pure managed PDF 1.3-2.0 text extractor (`/FlateDecode` + section-scoped `ToUnicode` CMaps capped at `4,096` entries/range, `32 MiB` input / `8 MiB` decompressed / `500` streams / `2s` deadline, UNC/device/ADS/reparse/credential rejections) + `.md`/`.txt`/`.log`/`.json`/`.csv` indexing via `LocalRagVaultCard`, QuickLauncher `rag.ingest_local_file`, and `rag.ingest_file` named-pipe RPC.
- **Air-Gapped `.dllic` Licensing & Self-Service Laptop Seat Release (`UnifiedLicenseHubService`)**:
  - Added `license.dllic` (`<= 64 KiB` pre-read guard), `ExportAirGappedRequestJson()`, and `DeactivateLocalAndCloudSeatAsync()` (`action: "release_seat"` + zero-overwrite local seat cleanup).

---

## LogicFlow `v1.3.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `LogicFlowSetup.exe` (`x64` · `185,180,160` bytes · SHA-256 `47CB5AA3149704008222BAA847E896C3C7E6669A21DA110152089A1609785BF3`)
  - `LogicFlowSetup_arm64.exe` (`arm64` · `177,248,256` bytes · SHA-256 `CF0F6C057055859AB9E722F53CD309EE7071FC19BC52EAB9207ADAF75F7B28AA`)
  - `DelgadoLogic.LogicFlow_1.3.0.0_x64.msix` (`171,887,953` bytes · SHA-256 `D4AFB9571A5B9F24909471CD2555B631A870510DCF73E3F849080919016A8470`)
  - `DelgadoLogic.LogicFlow_1.3.0.0_arm64.msix` (`164,442,538` bytes · SHA-256 `AC77FE7FBB9ED3BEA8516EF92B64EFEC67CA6EA33D5C75A6B499F6C1D948A089`)

- **Native BSOD & Minidump (`*.dmp`) Root-Cause Analyzer (`MinidumpAnalyzerEngine` — Unlocked at `$0` Free)**:
  - Safe managed C# `MDMP` (`0x504D444D`) & 64-bit `KBUGCHECK_DATA` parser (`NumberOfStreams <= 256`, `64 MiB` cap, UNC/ADS/reparse rejected, `0` symbol-server pings) mapping `40+` bugchecks, ranking third-party `.sys`/`.dll` drivers, correlating read-only `Kernel-Power 41` / `WHEA 18/19` / `BugCheck 1001` events, exposing `lf sys crash [--dir <path>|--file <dmp>] [--json]`, and enriching `< 250ms` `lf status --json` (`recentCrashCount`, `lastBugcheckSummary`), `PageMonitor` `BsodCrashAuditorCard`, and sanitized `LF-TECH` HTML certificates.
- **Air-Gapped `.dllic` & Offline CLI Seat Management**:
  - Added `lf license hwid --json`, `lf license activate --file <path.dllic>` (`<= 64 KiB` Ed25519 envelope verification), and `lf license deactivate [--local]`.

---

## Aeon Browser `v0.26.0` & `@delgadologic/aeon-mcp v0.26.0` (`60` Tools · `x64` + `ARM64`) — Developer Preview (2026-12-25)

- **Installers & Packages**:
  - `AeonSetup.exe` (`x64` · `34,461,696` bytes · SHA-256 `C1CB2FD6A2EF69C0C68227C03F8A0CE6F7F933758C4FDD83F82DA9E72DC16464`)
  - `AeonSetup_arm64.exe` (`arm64` `0xAA64` · `33,719,296` bytes · SHA-256 `3BB4F56FF4416408D94801FAACEA237EBA3F18FDCB2C7CA744C75D01735725A9`)
  - `DelgadoLogic.AeonBrowser_0.26.0.0_x64.msix` (`31,997,360` bytes · SHA-256 `22A23EB07C66B7CCE0AD053B91541786872AD879856986F887348F72AD403261`)
  - `DelgadoLogic.AeonBrowser_0.26.0.0_arm64.msix` (`30,719,112` bytes · SHA-256 `4C28DFD60EB3EF3919D8F4675BFABD1EF1AFE0C7BA948D8497E8F84E6936BCE9`)
  - `AeonBrowser_Portable_v0.26.0_win-arm64.zip` (`30,276,031` bytes · SHA-256 `91789DA9FD64F4C747A6DD221587DA696770EA89A9F77E6D26911AAB055E8DA7`)

- **Instant Background Tab Memory Hibernation (`Ctrl+Shift+M` + `AppMenu` + `ui.memory_saver` Named-Pipe Bridge)**:
  - Suspends non-active, non-visible Split-View background WebView2 tabs (`ICoreWebView2_3::TrySuspend` + instant restore-URL/title bookmarking), renders anti-aliased GDI+ sleeping indicator badges (`Segoe Fluent Icons`, `SmoothingModeHighQuality` + `PixelOffsetModeHalf`), and auto-wakes tabs on focus while exposing `ui.memory_saver` on `\\.\pipe\aeon-agent` for OmniHub `v1.2.0` Focus Boost.
- **Upgraded `Ctrl+K` Obsidian Command Palette**:
  - Anti-aliased command overlay supporting instant fuzzy tab jump, Workspace Tab Group switching (`Work` / `Research` / `Sovereign`), `Split View (Ctrl+Shift+S)`, `Reader Mode + Local AI TL;DR (Alt+R)`, and `Hibernate Background Tabs — Free RAM for Local AI (Ctrl+Shift+M)`.
- **60-Tool Unified MCP Server (`@delgadologic/aeon-mcp v0.26.0`)**:
  - Added `aeon_extract_structured` (zero-interpolation parameterized CDP `cdpCallFunction` extraction of headings, 2D tables, safe links, JSON-LD, meta, and code blocks sanitized via 4-layer `prompt-guard` + active cryptographic nonce), `aeon_compare_panes` (dual-pane Split-View diffing), and `aeon_session_playbook` (portable zero-credential JSON workspace export/import/validate enforcing `<= 64` tabs, `<= 256 KiB` cap, prototype-pollution key rejection, and atomic pre-dispatch `assertAllowedNavigationUrl` SSRF validation), plus Multi-GPU `gpuTopology` forwarding in `aeon_omnibroker_status` (`60` unique tools, `0` redundant tools).

---

## OmniHub `v1.2.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `OmniHubSetup.exe` (`x64` · `10,596,352` bytes · SHA-256 `9A84B3D0D5B59EDB73AA7447814670E7332017562F4D3C0AC68BD5C73112A40E`)
  - `DelgadoLogic.OmniHub_1.2.0.0_x64.msix` (`6,848,594` bytes · SHA-256 `EAF306F05FEF7C3D1C72364B2D4A334337B20F622CE47F02D3FB00BCA8284952`)
  - `DelgadoLogic.OmniHub_1.2.0.0_arm64.msix` (`6,836,435` bytes · SHA-256 `2CDD8263745D9046DD4B486AF03606B6CAC0039717A882E84E85EF24C5CB581B`)
  - `OmniHub_Portable_v1.2.0_win-arm64.zip` (`6,865,179` bytes · SHA-256 `92B2D7DE787DCE3DD04B640FBABFAF7FDE2E7BBA72EEDED0DD0F9A79CA260A60`)

- **Cross-Vendor Multi-GPU Vulkan Layer-Split VRAM Pooler (`MultiGpuVulkanPlanner` + `AI Model Vault`)**:
  - Enumerates physical hardware GPUs (`NVIDIA`, `AMD`, `Intel`, `Qualcomm`, skipping software `0x1414`) via Win32 DXGI (`CreateDXGIFactory1` -> `EnumAdapters1`) + `GlobalMemoryStatusEx`, computes combined cross-vendor pooled VRAM and shell-injection-free `ggml-vulkan` `--device Vulkan0,Vulkan1 --split-mode layer --tensor-split <weights> -ngl 99` arguments, enriches `omnibroker.models` with `gpuTopology`, and displays live *"Fits in Pooled VRAM / System RAM"* badges on GGUF model cards.
- **1-Click Cross-Suite `"AI & Gaming Focus Boost"` Orchestrator (`SuiteFocusBoostService` + `suite.focus_boost`)**:
  - Pinned `#1` action in `Ctrl+Alt+Space` `QuickLauncherWindow`, live Hero Card on `MainWindow`, and `suite.focus_boost` RPC over `\\.\pipe\delgadologic-omnihub` (64 KiB cap, current-user SID ACL). Orchestrates before/after `GlobalMemoryStatusEx` physical RAM sampling, Aeon `v0.26.0` `ui.memory_saver` background tab hibernation, LogicFlow `v1.2.0` working-set reclamation, and `OmniBroker` (`127.0.0.1:38145`) GGUF readiness with strict 3s per-step fault isolation.
- **60-Tool MCP Hub Baseline & Dependency Hardening**:
  - Aligned suite baselines (`LogicFlowBaselineVersion = "1.2.0"`, `AeonBaselineVersion = "0.26.0"`) and `.NET 10.0 LTS` build/test dependency matrices.

---

## LogicFlow `v1.2.0` (`x64` + `ARM64`) — Stable (2026-12-25)

- **Installers & Packages**:
  - `LogicFlowSetup.exe` (`x64` · `185,077,760` bytes · SHA-256 `F78A8D425EF5E7DED4BE752CC4AB04D0DC3EFB286655BF997AA9E9382C6772BA`)
  - `LogicFlowSetup_arm64.exe` (`arm64` · `177,152,000` bytes · SHA-256 `5E0E7ABA91EC0319C6C4215CCCFF354A2898A77B7A13353318322944917563F2`)
  - `DelgadoLogic.LogicFlow_1.2.0.0_x64.msix` (`171,802,916` bytes · SHA-256 `856289079446218EB9D45D027F353491E7C690D043765E288EDEBA301ADB9F97`)
  - `DelgadoLogic.LogicFlow_1.2.0.0_arm64.msix` (`164,298,291` bytes · SHA-256 `F39EC9AF61A89EE97459826534F68956B0195C18D5AFE6B554F481FAAD7875F1`)

- **Native Multi-GPU Topology, Resizable BAR (`ReBAR`) & Local AI Model-Fit Auditor (`GpuTopologyAuditor`)**:
  - Read-only DXGI + PCIe display-class registry inspection (`lf sys gpu --json`, compact `gpuCount`/`pooledVramMb`/`maxGgufFit` in `lf status --json`, and `PageResourceMonitor` readiness card) reporting per-GPU VRAM, Resizable BAR (`>256 MB BAR` vs legacy 256 MB aperture), HAGS status, combined Cross-Vendor Vulkan pooled VRAM, auto `--tensor-split` weights, and Max Recommended Local GGUF Tier (`70B`/`32B`/`14B`/`8B`/`4B`/`2B`).
- **Deterministic Zero-Delete Cleanup Dry-Run & Byte-Preview Engine (`CleanupDryRunEngine`)**:
  - Unlocked at `$0` in LogicFlow Free via Dashboard 1-click *"Preview Cleanup (Dry-Run)"* and headlessly via `lf clean --dry-run [--categories ...] [--json]`. Enumerates `%TEMP%`, DirectX/GPU shader caches, transient browser caches, crash dumps, and thumbnails strictly read-only (`0` deletes, `0` writes), vetoes NTFS `FileAttributes.ReparsePoint` junctions/symlinks prior to traversal, skips locked handles, and enforces hard protected-path exclusions for `.ssh`, credentials, DPAPI vaults, browser logins, and user documents.
- **Sub-250ms Fast Cross-Suite Health Snapshot (`lf status --json`)**:
  - Emits `{ status: "OPERATIONAL", version: "1.2.0", edition, techSessionRemainingHours, cpuPercent, ramUsedMb, ramTotalMb, systemDriveFreeGb, gpuCount, pooledVramMb, maxGgufFit, sentinelReady: true }` in `< 250ms` for OmniHub Focus Boost and RMM scripts.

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