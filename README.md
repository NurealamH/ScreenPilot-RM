# SaySkip

*Say it, skip the clicking — a local-first voice, vision, and replay desktop agent for Windows 10/11.*

Built with a dark-glass **C# .NET 10 LTS WPF** floating pill and click-through overlay, the Apache-2.0 **`vercel-labs/agent-desktop`** Windows UI Automation core (`v1.4.1`), on-device **`Windows.Media.Ocr`**, and an optional zero-dependency **Chrome/Edge Manifest V3** browser bridge (`SaySkip Browser Bridge`).

> **Status:** Active development toward `v1.0.0` (internal codename/solution/namespaces remain `ScreenPilot` / `ScreenPilot.sln`). Last committed baseline: `9c6714d` · `492/492` Release unit tests passing (per [MEMORY.md](file:///d:/Code/ScreenPilot/docs/MEMORY.md); live smoke checks for Slice A, `T1–T8`, 4 minor post-Slice 5 follow-ups, and Slice B Store readiness remain open).

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Repository Layout](#repository-layout)
- [AI Providers](#ai-providers)
- [Automation Tool Catalog](#automation-tool-catalog)
- [Shortcuts & Controls](#shortcuts--controls)
- [Security, Safety Modes & Privacy](#security-safety-modes--privacy)
- [Local Data Storage](#local-data-storage)
- [Getting Started](#getting-started)
- [Chrome / Edge Browser Extension](#chrome--edge-browser-extension)
- [Packaging & Distribution](#packaging--distribution)
- [UIPI & Windows Limitations](#uipi--windows-limitations)
- [Licensing & Third-Party Notices](#licensing--third-party-notices)
- [Roadmap](#roadmap)

---

## Overview

SaySkip lets you speak or type commands in **English, Hindi, or Hinglish** to inspect, guide, and automate Windows desktop apps and Chromium browser pages — **bring your own API key (BYOK)**, encrypted locally with Windows DPAPI, with **zero telemetry**.

Core design principles:
- **Hybrid Speed + 3-Layer Reach:** Routes Chrome/Edge actions through a lightweight loopback Manifest V3 DOM bridge when connected, and uses a fast **3-layer perception pipeline** (UIA `<= 1.8 s` → on-device `Windows.Media.Ocr` → opt-in Vision with merged Set-of-Mark badges) plus DPI-aware Win32 `SendInput` for native desktop and Electron apps.
- **Offline-First Deterministic Replay:** Recorded browser workflows replay directly through the extension with **no API key or cloud call required**, using semantic selectors and live target verification.
- **Explicit Safety Gates:** Hard-gates destructive, financial, terminal, and sensitive operations (`Delete`, `Pay`, `Terminal`, `SensitiveField`, plus payment/checkout/banking windows) behind a `Confirm` modal defaulting to **Cancel**.
- **Instant Global Kill-Switch:** Pressing **`Esc×2`** (twice within 450 ms) from any standard window cancels active LLM turns, aborts audio capture/playback, cancels browser batches, stops automation, hides overlays, and pauses SaySkip immediately.
- **Local-First & Zero Telemetry:** No analytics SDKs, no crash beacons, no cloud proxy, and no hardcoded keys.

---

## Key Features

### Floating Pill & Dark-Glass UI (`ScreenPilot.Desktop`)
- **Obsidian Dark-Glass Theme (`Themes/DarkFluent.xaml` & `Themes/Icons.xaml`):** Solid `#F50B1120` surfaces, crisp `#334155` / `#EF4444` borders, custom rounded dark controls, slim `6px` scrollbars, cyan focus rings, and uniform vector icons. Zero external UI NuGet packages.
- **Compact Chip & Idle Fade:** Switches cleanly to a **`38×38` compact chip** with live state rings/dots (`Listening` cyan pulse, `Working` amber ring, `Error` red ring/dot; reduced-motion safe). After 5 s idle (configurable via `FadeAndClickThroughWhenIdle`), the pill fades and turns cross-process click-through (`WS_EX_TRANSPARENT`) with a companion **`PillWakeHandleWindow`**.
- **Screen Capture Toggle:** `ExcludePillFromCapture` (default `true`, Windows 10 2004+) live-toggles `WDA_EXCLUDEFROMCAPTURE` / `WDA_NONE` across the floating pill, wake handle, quick workflow popup, and overflow flyout.
- **Smart Placement & Edge Snap:** 3-row auto-flip placement with strict `rcWork` monitor clamping (`PillPlacementCalculator`), magnetic edge snap, and persisted `PillPosition`.
- **Dynamic Overflow & Pinned Controls:** Fixed-width 1–2 word status slot with no layout jitter. Pin/unpin `mic`, `drawer`, `record`, `overlay`, `snapshot`, `clear_session`, and `settings`; the **`>`** overflow flyout automatically omits already-pinned buttons.
- **Dark Tray Menu (`TrayMenuWindow`):** Clicking `×` hides to the system tray (built-in `System.Windows.Forms.NotifyIcon` + custom dark WPF menu). Double-click restores; **Exit** cleanly unhooks global shortcuts and disposes services.
- **Win11 Chrome:** Dark title bar (`DWMWA_USE_IMMERSIVE_DARK_MODE`), rounded corners, and Mica backdrop on Windows 11 (graceful fallback on Windows 10).

### Click-Through Overlay & AI Ghost Cursor
- **Annotation Overlay (`OverlayWindow`):** Full-virtual-screen, Per-Monitor v2 DPI-aware transparent window supporting negative multi-monitor origins.
- **Desktop Ghost Cursor (`AiCursorOverlayWindow`):** `80×80` DIP click-through arrow with aura and click ripple displayed during active desktop pointer/type/hotkey actions (automatic fade and optional `RestoreCursorAfterAiClicks`; respects Windows reduced motion).
- **Browser Virtual Arrow (`content.js`):** Click-through (`pointer-events: none`) virtual SVG arrow + aura + click ripple inside the webpage DOM, with a `350 ms` glow pulse on `dom_click`, `dom_type`, and `dom_fill_batch`.

### Smart Command Drawer
- **Live Foreground Target Badge:** Updated in real time via Win32 `EVENT_SYSTEM_FOREGROUND` (`ForegroundWindowWatcher`) — shows the active app (`Chrome`, `Edge`, `Notepad`, `Desktop`) including UWP `ApplicationFrameHost` window titles.
- **In-Memory Command History & Slash Commands:** Press `Up` / `Down` to recall the last 10 prompts (never persisted). Type `/<name>` to trigger saved workflows, or `/new` / `/clear` to reset rolling conversation memory.
- **Quick Replay Popup:** Launch, rename (with empty/duplicate validation), or delete saved workflows directly from the pill without opening Settings.
- **Selectable Reply Card & Error Toast:** Clean, selectable/copyable reply card (Copy button, Markdown/thought parts stripped) and a non-truncated wrapped error toast (`500`-char ceiling) with **Retry** bound to the failed operation.

### Voice Push-to-Talk & Language Modes (`winmm.dll`)
- Zero-dependency Windows Multimedia API (`waveIn*` / `waveOut*`) audio pipeline: **`16 kHz` / 16-bit / mono PCM** capture and **`24 kHz` / 16-bit / mono PCM** playback.
- Triggered by holding the **Mic** button or holding **`RightCtrl`** (configurable to **`LeftCtrl`** or custom binding; `200 ms` hold threshold; auto-repeat and chord combinations rejected safely).
- **Response Language Mode:** `RomanHindi` *(default)* or `English` (`ResponseLanguageMode`). Built-in offline `DevanagariTransliterator` ensures readable Latin subtitles without external dependencies; typing tools default to Latin script unless `allowNonLatin=true`.
- Live `inputAudioTranscription`, `AudioStreamEnd` signaling, and immediate `waveOutReset` / `waveInReset` silence on **`Esc×2`**.

### 3-Layer Desktop Perception, Autonomy & Takeover
- **Fast 3-Layer Fallback:**
  1. **Layer 1 — UIA (`<= 1800 ms` timeout):** `agent-desktop.exe mcp` with slim prioritized controls (`r`/`t`/`n`/`d`/`c`/`a`) and optional allowlisted Electron `--force-renderer-accessibility`.
  2. **Layer 2 — On-Device OCR (`Windows.Media.Ocr`):** Built into `net10.0-windows10.0.19041.0` (0 MB extra, zero NuGet). Returns quadrant-balanced `{text, x, y, width, height}` screen coordinates and powers `desktop_click_text`.
  3. **Layer 3 — Opt-In Vision (`SupportsVision` only):** Compressed active-window JPEG (`<= 1280px`, `q=60`) with merged UIA + OCR numbered Set-of-Mark badges for `desktop_click_mark` and `type_at_mark`.
- **Desktop Context & Focus-First Reuse:** `DesktopContextBuilder`, `AppShortcutHints`, `DWMWA_EXTENDED_FRAME_BOUNDS`, and `InstalledAppIndex` (Start Menu `.lnk` + `shell:AppsFolder` UWP/Store apps with space-insensitive matching like `"GitHubDesktop"`) let SaySkip reuse existing windows instead of spawning duplicates.
- **Win32 Raw Input Takeover (`WM_INPUT`):** Detects real user mouse/keyboard takeover and immediately yields active desktop batches.
- **Deterministic TSV & Spreadsheet Flow:** Standalone `paste_text` (`plainText=true` sends `Ctrl+Shift+V`; `400 ms` hold for payloads `> 200` chars or containing `\t`/`\n`, `140 ms` for short text) powers a strict 4-step Google Sheets / Excel Web workflow (`window_control("focus", "chrome")` → `"Name Box"` `dom_click`/`dom_type("A1")` → OS-level `press_hotkey("return", "chrome")` → single `paste_text(plainText=true, app="chrome")`).
- **Clipboard Safety (Slice A `9c6714d`):** Non-text `DataObject` backup skips unrecoverable payloads instead of wiping images/files, binds paste to the foreground HWND, process, and pre-dispatch title, checks clipboard sequence numbers before send and restore, and avoids blind retries after uncertain delivery.
- **Truthfulness & Turn Continuation:** `TurnOutcomeTracker` separates **data-writing mutations** from navigation/focus calls; `TruthfulnessReplyGuard` catches unverified Roman Hindi/English completion claims (`"likh diya"`, `"bhar diya"`, `"kar diya"`, `"ho gaya"`, `"done"`, etc.) and intent-only replies; bounded continuation nudges prevent premature stops after inspection or zero-tool action turns; `TurnLoopGuard` (`MaxToolRounds = 25`), `25 s` model watchdog timeout, and rolling 8-turn conversation memory keep multi-step tasks reliable.

### Workflow Recorder, Offline-First Replay & Self-Healing AI
- Toggle recording with **`Ctrl+Alt+R`** (or the pill Record button). Requires extension acknowledgement and stays scoped to the recorded tab (`chrome.storage.session` survives MV3 service worker restarts).
- **Semantic Selectors & Privacy Masking:** Uses a 7-tier semantic selector chain (Shadow DOM + same-origin `<iframe>` aware, zero X/Y coordinates). Masks passwords, OTP/2FA, card/sensitive fields (including `InputType`/`Placeholder`), and private URL parameters.
- **Offline-First Replay with Verification:** Replays directly through the extension with zero AI key needed, resolving a one-use target and checking the live control before execution (stopping honestly if a click has no observable effect).
- **Targeted Self-Healing:** Only a missing selector triggers the separate heal AI client (max 2 attempts/step); repaired selectors are re-verified before execution and can be saved back to the workflow.

---

## Architecture

```text
+-----------------------------------------------------------------------------+
|                    ScreenPilot.Desktop (WPF, .NET 10 LTS)                   |
|  +------------------+  +---------------------+  +------------------------+  |
|  | FloatingPill &   |  | OverlayWindow &     |  | Settings, Onboarding,  |  |
|  | WakeHandle /     |  | AiCursorOverlay     |  | Confirm Modal,         |  |
|  | QuickReplay /    |  | (Click-through,     |  | Dark TrayMenuWindow,   |  |
|  | Dark Tray Menu   |  |  WDA toggleable)    |  | About / Legal Notices  |  |
|  +--------+---------+  +----------+----------+  +-----------+------------+  |
|           +-----------------------+-------------------------+               |
|                                   | MVVM ViewModels + Win32 Services        |
|    +-----------------+------------+-------------+------------------+        |
|    |                 |                          |                  |        |
| [DoubleEscHook /  [WinMmAudio*]          [DesktopInput /     [WindowsOcr /  |
|  WakeHotkey /      (16k in / 24k out)     RawInput /          AppLauncher / |
|  ForegroundWatch]                         DWM / Vision]       Clipboard]    |
+----+-----------------+--------------------------+------------------+--------+
     |                 |                          |                  |
     v                 v                          v                  v
+-----------------------------------------------------------------------------+
|                     ScreenPilot.Core (.NET 10 LTS, UI-free)                 |
|  +--------------------------+  +---------------------+  +----------------+  |
|  | AgentSessionOrchestrator |  | SafetyPolicyEngine  |  | DPAPI Store,   |  |
|  | (State machine,          |  | (Strict / Testing   |  | Settings,      |  |
|  |  TurnLoopGuard,          |  |  Unrestricted,      |  | LogRedactor,   |  |
|  |  TurnOutcomeTracker,     |  |  WindowTitle Pay    |  | AuditLog,      |  |
|  |  TruthfulnessReplyGuard, |  |  hard gates)        |  | SessionTrace,  |  |
|  |  DevanagariTranslit.)    |  +----------+----------+  | Workflows      |  |
|  +----+----------------+----+             |             +----------------+  |
|       |                |                  |                                 |
|       v                v                  v                                 |
|  [IAiClient]     [IBrowserBridge]   [IDesktopAutomationBridge]              |
|  - Gemini Live   - Local WS          - McpStdioAutomationBridge             |
|  - OpenAI REST     127.0.0.1:47831     (agent-desktop.exe mcp)              |
|  - Groq REST       (tab+doc bound,                                          |
|  - Custom REST      MV3 extension)                                          |
+-------+----------------+-----------------------+----------------------------+
        | WSS/HTTPS      | ws://127.0.0.1:47831  | stdio JSON-RPC / CLI
        v (BYOK)         v                       v
 [AI Provider API]  [SaySkip Browser Bridge] [third_party/agent-desktop v1.4.1]
                    (MV3, Chrome/Edge 120+)  (Apache-2.0 Rust UIA core)
                                                        |
                                                        v
                                             [Target Windows Apps]
```

Key architectural choices:
- **Transport Locked for v1.0:** `stdio MCP` (`agent-desktop.exe mcp`) provides process isolation, `include_bounds: true` with `@<snapshot_id>:eN` refs, and instant hard-kill cancellation on `Esc×2`. (`--headed` CLI handles `press` and window operations without `--force`.)
- **Dynamic Tool Routing:** `SelectRelevantTools` sends only context-relevant tools per turn (browser DOM vs desktop/UIA, cross-app when needed, vision tools only when `SupportsVision = true`), keeping `paste_text` and `window_control` available on browser-active turns too.
- **Single-Source Key UX:** **Settings → AI & Models** is the sole place to enter, save, test, or clear API keys; **Readiness Check** (`OnboardingWindow`) is read-only.

---

## Repository Layout

```text
/
├── AGENTS.md                        # Agent & engineering rules for this repo
├── README.md                        # This file
├── ScreenPilot.sln                  # .NET 10 LTS solution
├── THIRD_PARTY_NOTICES.txt          # Apache-2.0 + full shipped Rust/NuGet notices
├── .agents/
│   ├── rules/                       # license-security, csharp-ui, rust-ffi, structured-engineering
│   └── skills/                      # Project engineering & release-verify skills
├── docs/
│   ├── PRD.md                       # v1.0 scope & v1.1/v1.2 roadmap
│   ├── ARCHITECTURE.md              # Module contracts & DPI/UIPI design
│   ├── DESIGN.md                    # Dark-glass design tokens & UI specs
│   ├── STORE_CHECKLIST.md           # Microsoft Store MSIX submission checklist
│   ├── TASKS.md                     # Phased engineering checklist
│   └── MEMORY.md                    # Session state, test logs & decisions
├── extensions/
│   └── screenpilot-browser/         # SaySkip Browser Bridge MV3 v1.0.0 (Chrome 120+)
├── packaging/
│   ├── inno/ScreenPilot.iss         # Local test installer script (Inno Setup)
│   └── msix/
│       ├── Package.appxmanifest     # Microsoft Store MSIX manifest template
│       └── Assets/                  # 44 generated SaySkip MSIX PNG assets
├── scripts/
│   ├── fetch-upstream.ps1           # Clones pinned vercel-labs/agent-desktop v1.4.1
│   ├── generate-brand-assets.ps1    # Generates 2 ICOs, 4 MV3 PNGs & 44 MSIX PNGs
│   ├── build-setup.ps1              # Publishes win-x64 & builds local Setup .exe
│   └── build-msix.ps1               # Stages, validates & packages MSIX
├── src/
│   ├── ScreenPilot.Core/            # UI-free .NET 10 library (49 .cs files)
│   └── ScreenPilot.Desktop/         # WPF .NET 10 Windows SDK app (33 .cs files)
├── tests/
│   └── ScreenPilot.Core.Tests/      # xUnit unit test suite (36 .cs files)
└── third_party/
    └── agent-desktop/               # Gitignored upstream v1.4.1 (unmodified)
```

---

## AI Providers

All implemented providers support **universal 3-slot DPAPI backup key rotation** (`#1`, `#2`, `#3` — 12 slots total): on HTTP `429` / `RESOURCE_EXHAUSTED` before any desktop action has run, the active key cools down for `60 s` and SaySkip retries once with the next available slot (logging metadata-only `key_rotated` events).

| Provider | Transport / Endpoint | Default Model (editable) | Live Native Voice | Vision Capture |
|---|---|---|---|---|
| **Gemini Live API** *(default)* | `BidiGenerateContent` WebSocket (`x-goog-api-key` header, `responseModalities: ["AUDIO"]`, sliding-window compression) | `models/gemini-live-1` *(auto-migrates legacy `gemini-2.5-flash-native-audio-preview-12-2025`)* | Yes (`16 kHz` in / `24 kHz` out) | Yes |
| **OpenAI (ChatGPT API)** | `https://api.openai.com/v1` (`/chat/completions`, Bearer) | `gpt-6.2-sol` | No (text + tools) | Yes |
| **Groq** | `https://api.groq.com/openai/v1` (`/chat/completions`, Bearer) | `openai/gpt-oss-120b` | No (text + tools) | No |
| **GitHub Models / Custom REST** | `https://models.github.ai/inference` *(editable HTTPS URL)* | `openai/gpt-4.1` | No (text + tools) | No |
| **Local Ollama** *(v1.1 roadmap)* | Local HTTP | `gemma4:e2b` / `gemma4:e4b` | Planned offline packs | Planned |

> Note: Standalone GitHub Models API was retired on July 30, 2026; point the Custom REST slot at Microsoft Foundry or any OpenAI-compatible `/chat/completions` HTTPS endpoint.

---

## Automation Tool Catalog

All **34 tools** are defined in [AssistantToolCatalog.cs](file:///d:/Code/ScreenPilot/src/ScreenPilot.Core/Ai/AssistantToolCatalog.cs) and dispatched by `AgentSessionOrchestrator`:

| Category | Count | Tools |
|---|---|---|
| **App, Window & UIA** | 9 | `launch_app`, `snapshot_window`, `click_element`, `type_text`, `paste_text`, `set_focus`, `press_hotkey`, `window_control`, `batch_actions` |
| **Browser DOM (`SaySkip Browser Bridge`)** | 14 | `dom_snapshot`, `get_form_state`, `get_page_metadata`, `list_open_tabs`, `dom_click`, `dom_type`, `dom_fill_batch`, `dom_navigate`, `dom_scroll`, `dom_download`, `dom_hover`, `dom_select`, `dom_wait`, `dom_press_key` |
| **Precision Desktop Input, OCR & SoM** | 9 | `desktop_click_at`, `desktop_hover_at`, `desktop_drag`, `desktop_scroll`, `desktop_wait`, `desktop_action_batch`, `desktop_click_text`, `desktop_click_mark`, `type_at_mark` |
| **On-Demand Vision Fallback** *(`SupportsVision` only)* | 2 | `capture_annotated_view`, `capture_desktop_view` |

Snapshot & DOM safeguards:
- UIA snapshots omit field `Value`s and include slim `"d"` placeholder/description and `"c"` parent/dialog context (capped at `120` prioritized interactive controls).
- Browser DOM snapshots traverse open Shadow DOM roots and same-origin `<iframe>`s, tag `inViewport`/`offscreen`, label Google Sheets `"Name Box"` (`t-name-box`), emit `isSensitive`, mask password/sensitive values, and skip hidden nodes, CSS, scripts, and SVGs.
- Element refs are strictly separated: snapshot-qualified `@<snapshot_id>:eN` for UIA tools and numeric IDs (`1`, `2`, ...) for `dom_*` tools.

---

## Shortcuts & Controls

| Action | Default Binding | Notes |
|---|---|---|
| **Global Emergency Kill-Switch** | **`Esc×2`** *(within 450 ms)* | Highest priority; ignores synthetic `LLKHF_INJECTED` events. Cancels LLM turns, audio, browser batches, workflows, and hides overlays immediately. |
| **Push-to-Talk Voice** | Hold **`RightCtrl`** *(200 ms)* or Mic button | Configurable (`RightCtrl` / `LeftCtrl` / custom) in **Settings → General**. Auto-repeat and chords (`Ctrl+C/V/T`) are ignored. |
| **Record / Stop Workflow** | **`Ctrl+Alt+R`** | Configurable in **Settings → General** (avoids Chrome `Ctrl+Shift+R` hard reload). |
| **Wake & Focus Pill** | **`Ctrl+Shift+Space`** | Configurable (`WakePillHotkey`). Brings the pill out of idle fade / tray without stealing target app focus unnecessarily. |
| **Dismiss Popup / Flyout** | Single **`Esc`** | Closes command drawer, overflow, or Quick Replay popup cleanly. |
| **Command History** | **`Up` / `Down`** in Command Drawer | Cycles last 10 submitted prompts in memory only. |
| **Run Saved Workflow / Reset** | **`/<name>`**, **`/new`**, **`/clear`** | Type in Command Drawer (zero-LLM replay for workflows). |
| **Hide Pill / Quit App** | Pill **`×`** → Tray · Tray **Exit** | `×` hides to the dark tray menu; **Exit** cleanly unhooks global hooks and disposes services. |

---

## Security, Safety Modes & Privacy

- **Safety Modes** (**Settings → General**):
  - **`Strict`** *(default)*: Requires explicit confirmation modal (**Cancel** default focus) for `Download`, `Install`, `Submit`, `Send`, `Delete`, `Pay`, `Terminal`, and `SensitiveField` (passwords, OTP/2FA, card/bank/SSN).
  - **`TestingUnrestricted`**: Opt-in local testing mode (amber indicator). Honors **`ConfirmAllActions`** when enabled (Slice A `9c6714d`). When `ConfirmAllActions` is off, allows `Download`, `Install`, `Submit`, `Send`, `Ctrl+Return`, `Alt+Tab`, and `Win+D/E/I` without prompts (still audited). **`Delete`, `Pay`, `Terminal`, `SensitiveField`, and risky actions/keys inside payment/checkout/banking window titles remain permanently hard-gated.**
- **Indian Payment & Booking Hard Gates:** `PayPattern` covers `confirm order`, `UPI`, `Net Banking`, `Make Payment`, `Proceed to Pay`, `Confirm Payment`, `Confirm & Pay`, `Book Now`, `Confirm Booking`, `Authorize Payment`, `Razorpay`, `Paytm`, `PhonePe`, `NEFT`, `RTGS`, `IMPS`, and `Wallet`. `WindowTitle` checks hard-gate `Submit`, `Enter`/`Space`, `paste_text`, and `desktop_click_at` on payment/checkout/banking pages.
- **API Key Protection:** Stored exclusively via Windows **DPAPI** (`ProtectedData`, `DataProtectionScope.CurrentUser`) with atomic writes and `CryptographicOperations.ZeroMemory` buffer clearing. Keys travel only in HTTP/WebSocket headers (`x-goog-api-key` or `Authorization: Bearer`), never in URLs or logs.
- **Browser Bridge Hardening:** Loopback-only (`127.0.0.1`), validates `Origin` (`chrome-extension://` / `extension://`), constant-time `FixedTimeEquals` pairing token auth in the first frame, tab + document binding, live cancellation reaching the extension, and `http://`/`https://`-only navigation/downloads.
- **Redaction & Privacy-Hardened Logs:**
  - `LogRedactor` scrubs registered secrets, Google API keys, Bearer tokens, JSON secret fields (`password`, `otp`, `pin`, `cvv`, `card`, `token`, etc.), `key=value` assignments, 13–19 digit payment cards (preserving 13-digit Unix ms timestamps), and boundary-safe registered 4–6 char PIN/OTP values (preserving years like `2026`).
  - `audit.jsonl`: Strict metadata-only schema allowlist, SHA-256 hash-chained across restarts, bounded rotation (`2 MB` × `5`).
  - `SessionTraceWriter` (optional, `.html` + `.txt`, max 15 retained sessions, default `true` in `DEBUG` / `false` in `RELEASE`): Scrubs sensitive `ToolCall` args and, as of `9c6714d`, **omits free-form prompts, transcripts, thoughts, final responses, and raw tool payloads**.
- **Zero Telemetry:** Zero analytics SDKs, zero crash beacons, and zero background network calls beyond user-initiated API requests.

---

## Local Data Storage

All local state resides under `%LOCALAPPDATA%\sayskip\` (with a safe, one-time, non-destructive migration copy of `settings.json`, `secrets.bin`, and `workflows\` from legacy `%LOCALAPPDATA%\ScreenPilot\` while preserving legacy DPAPI entropy and backup files):

| File / Folder | Contents |
|---|---|
| `settings.json` | Non-secret preferences (provider, models, base URLs, `SafetyMode`, `ResponseLanguageMode`, hotkeys incl. `WakePillHotkey`, `PinnedPillButtons`, `ShowAiCursorEffects`, `RestoreCursorAfterAiClicks`, `FadeAndClickThroughWhenIdle`, `ExcludePillFromCapture`, `EnableElectronAccessibilityFlag`, `ConfirmAllActions`, `AuditLogEnabled`, `EnableSessionTraces`, `PillPosition`). |
| `secrets.bin` | Windows DPAPI (`CurrentUser`) encrypted store holding up to 12 API key slots (4 providers × 3) and the persistent `browser-bridge-token`. |
| `logs/audit.jsonl` | Optional redacted SHA-256 hash-chained local activity & latency log (`snapshot_ms`, `llm_ms`, `action_ms`, `node_count`, `payload_bytes`). |
| `traces/` | Optional local offline `.html` + `.txt` session timelines (max 15 sessions; no free-form prompt/reply/payload text after `9c6714d`). |
| `workflows/*.json` | Recorded semantic browser workflows (zero X/Y coordinates; sensitive fields and private URL parameters masked). |

---

## Getting Started

### Prerequisites

- **OS:** Windows 10 (19041 / 2004+) or Windows 11 (`x64`)
- **.NET SDK:** `.NET 10` LTS (`10.0.x`)
- **For rebuilding `agent-desktop.exe` from source:** Rust `>= 1.89.0`, Visual Studio C++ Build Tools 2022, and optionally `cargo-deny`
- **Optional:** Node.js (for `node --check` validation of extension JS), Inno Setup `6.x` (local test installer), and Windows SDK `makeappx.exe` (MSIX packaging)

### 1. Fetch Pinned Upstream (`vercel-labs/agent-desktop` `v1.4.1`)

```powershell
powershell -ExecutionPolicy Bypass -File scripts/fetch-upstream.ps1
```

Clones commit `e00ed7ab4b53e5dbbe2a01600783b33ca97fbd29` into gitignored `third_party/agent-desktop/`.

### 2. Build the Rust Automation Core

```powershell
$env:RUSTUP_TOOLCHAIN = "stable"
cargo build --manifest-path third_party/agent-desktop/Cargo.toml --release -p agent-desktop
```

Produces `third_party/agent-desktop/target/release/agent-desktop.exe`, copied automatically beside the executable by `ScreenPilot.Desktop.csproj`.

### 3. Build, Run & Test (.NET 10 LTS)

```powershell
# Restore & build
dotnet restore ScreenPilot.sln
dotnet build ScreenPilot.sln -c Debug
dotnet build ScreenPilot.sln -c Release

# Run unit tests (492/492 passing at commit 9c6714d)
dotnet test ScreenPilot.sln -c Release

# Launch the desktop app
dotnet run --project src/ScreenPilot.Desktop -c Release
```

### 4. First-Run Setup

1. Open **Settings → AI & Models** and save + test your API key (Gemini Live recommended for voice + text + vision).
2. Return to **Settings → General → Readiness Check → Run Setup Check** to verify your key, `agent-desktop.exe`, `Esc×2` hook, and audio devices.

---

## Chrome / Edge Browser Extension

See [extensions/screenpilot-browser/README.md](file:///d:/Code/ScreenPilot/extensions/screenpilot-browser/README.md) (`SaySkip Browser Bridge` `v1.0.0`, `minimum_chrome_version: "120"`):

1. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
2. Click **Load unpacked** and select `extensions/screenpilot-browser`.
3. In **SaySkip → Settings → General → Browser Extension Bridge**, click **Copy Pairing Token**.
4. Open the **SaySkip Bridge** extension popup, paste the token (default port `47831`), and click **Save & Connect**.
5. After pairing, `chrome.alarms` keepalive + `1s → 15s` exponential backoff auto-reconnects across restarts.

> Note: After updating `content.js` or `background.js`, click **Reload** on the extension card and refresh open target tabs.

---

## Packaging & Distribution

### Brand Assets

All icons and PNGs are generated deterministically from vector geometry (zero external downloads/NuGet):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/generate-brand-assets.ps1
```

Outputs `2` Windows `.ico` files, `4` MV3 extension PNGs, and `44` MSIX PNG assets under `packaging/msix/Assets/`.

### Option A — Local Test Installer (Inno Setup)

```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-setup.ps1
```

Publishes self-contained `Release win-x64` and compiles a per-user test installer (defaults to `ScreenPilot-Setup-0.1.0.exe` via [ScreenPilot.iss](file:///d:/Code/ScreenPilot/packaging/inno/ScreenPilot.iss), no admin prompt required, bundles `THIRD_PARTY_NOTICES.txt`).

> **Licensing Caveat:** Free Inno Setup `6.7.3` prints `Non-commercial use only`. Use local Setup builds for **testing only** — do not distribute commercially.

### Option B — Microsoft Store MSIX (`v1.0` Target)

See [docs/STORE_CHECKLIST.md](file:///d:/Code/ScreenPilot/docs/STORE_CHECKLIST.md) for `rescap:runFullTrust` justification, certification notes, and submission checklist. `packaging/msix/Assets/` already contains the 44 generated PNGs; **remaining manual inputs** are replacing `TODO_PARTNER_CENTER_PACKAGE_IDENTITY_NAME` and `TODO_PARTNER_CENTER_PUBLISHER_ID` in [Package.appxmanifest](file:///d:/Code/ScreenPilot/packaging/msix/Package.appxmanifest).

```powershell
# Dry-run stage check (before Partner Center IDs are filled in)
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1 -AllowPlaceholders

# Unsigned Microsoft Store upload package (after placeholders are replaced)
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1
```

---

## UIPI & Windows Limitations

- Standard non-admin builds (including Microsoft Store MSIX with `rescap:runFullTrust`) run at **Medium Integrity** (`uiAccess="false"`).
- Under Windows **UIPI** (User Interface Privilege Isolation), a non-admin process cannot inspect, click, drag, type into, or intercept `Esc×2` / global hotkeys while an **elevated (Run as Administrator)** window or UAC prompt holds focus.
- SaySkip surfaces a clear notice when access is denied and never attempts privilege bypasses. Elevated UIA support (`uiAccess="true"`) is deferred to a future direct code-signed `.msi` installer (`v1.2+`).

---

## Licensing & Third-Party Notices

- **SaySkip Desktop & Core (`src/`):** Proprietary, closed-source commercial software (`VirtualLabs`).
- **Automation Core (`third_party/agent-desktop`):** Official [`vercel-labs/agent-desktop`](https://github.com/vercel-labs/agent-desktop) **`v1.4.1`** under **Apache License 2.0** (commit `e00ed7ab4b53e5dbbe2a01600783b33ca97fbd29`, unmodified).
- **Runtime NuGet Dependency:** Only `System.Security.Cryptography.ProtectedData 11.0.1` (**MIT**, Microsoft Corporation).
- **Transitive Rust Audit:** Verified via `cargo deny --manifest-path third_party/agent-desktop/Cargo.toml check licenses` (`licenses ok`; permissive licenses only).
- **Full Notices:** Bundled beside the executable as [THIRD_PARTY_NOTICES.txt](file:///d:/Code/ScreenPilot/THIRD_PARTY_NOTICES.txt) and viewable under **Settings → About / Legal Notices**.
- **Banned Dependencies (Hard Policy):** No `GPL`, `AGPL`, `SSPL`, `FSL-1.1-MIT`, `PolyForm Shield`, `CC-BY-NC`, `OmAI`, non-English Moonshine weights, `espeak-ng`/`piper`, `thefuzz`/`fuzzywuzzy`, `posthog`, `microsoft/OmniParser`, or `anntnzrb/agent-desktop`.

---

## Roadmap

- **v1.0 (Active):** SaySkip rebrand & generated assets, dark-glass WPF pill (`38×38` compact chip, idle fade + wake handle, capture-exclusion toggle, dark tray menu), 3-layer UIA + `Windows.Media.Ocr` + Vision/SoM perception, `WM_INPUT` user-takeover interrupt, 34-tool catalog incl. `paste_text` & 4-step Google Sheets TSV flow, Gemini Live (`models/gemini-live-1`, `AUDIO`) + OpenAI/Groq/Custom REST with 12-slot DPAPI rotation, `RomanHindi`/`English` transliteration, `TruthfulnessReplyGuard` & continuation nudges, offline-first workflow recorder/replay/targeted self-healing, `SessionTraceWriter` privacy hardening, Indian payment/`WindowTitle` safety gates, foreground/clipboard/browser target safety (Slice A `9c6714d`).
  - *Remaining before Store launch:* Slice A live smoke checks, `T1–T8` confirmation, 4 minor post-Slice 5 follow-ups, **Slice B** (preset dedup, single-instance guard, redacted crash handlers, Chrome extension onboarding card, Privacy Policy placeholder, Partner Center identity values, Store MSIX build & WACK/smoke checklist).
- **v1.1:** Local **Ollama** (`gemma4:e2b` / `gemma4:e4b`) offline mode and optional permissively licensed offline voice packs.
- **v1.2+:** Direct code-signed **`.msi`** installer (`Program Files`, `uiAccess="true"`) for elevated/Administrator UIA automation.
