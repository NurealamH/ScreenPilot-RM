# SaySkip

*Say it, skip the clicking — a local-first voice, vision, and replay desktop agent for Windows 10/11.*

Built with a dark-glass **C# .NET 10 LTS WPF** floating pill and click-through overlay, the Apache-2.0 **`vercel-labs/agent-desktop`** Windows UI Automation core (`v1.4.1`), on-device **`Windows.Media.Ocr`**, scoped deterministic **Tier 0** file/shortcut/Git operations, and a zero-dependency **Chrome/Edge Manifest V3** browser bridge (`SaySkip Browser Bridge`).

> **Status:** Approaching `v1.0.0` release (internal codename/solution/executable remain `ScreenPilot` / `ScreenPilot.sln` / `ScreenPilot.Desktop.exe`). Baseline commit **`faf0eae`** · **`842/842`** Release unit tests passing · **`14/14`** browser extension recovery tests passing · `0` warnings / `0` errors · `UPSTREAM_CLEAN` (`v1.4.1`).

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [What's New (Recent Updates)](#whats-new-recent-updates)
- [Architecture](#architecture)
- [Repository Layout](#repository-layout)
- [AI Providers](#ai-providers)
- [Automation Tool Catalog](#automation-tool-catalog)
- [Shortcuts & Controls](#shortcuts--controls)
- [Security, Safety Modes & Privacy](#security-safety-modes--privacy)
- [Local Data Storage](#local-data-storage)
- [Debug Conversation Recording & Export](#debug-conversation-recording--export)
- [Getting Started](#getting-started)
- [Chrome / Edge Browser Extension](#chrome--edge-browser-extension)
- [Packaging & Distribution](#packaging--distribution)
- [UIPI & Windows Limitations](#uipi--windows-limitations)
- [Licensing & Third-Party Notices](#licensing--third-party-notices)
- [Roadmap](#roadmap)

---

## Overview

SaySkip lets you speak or type commands in **English, Hindi, or Hinglish** to inspect, guide, and automate Windows desktop apps, local `Downloads` files, and Chromium browser pages — **bring your own API key (BYOK)** encrypted locally with Windows DPAPI, or run **key-free local Ollama** for text and tool actions, with **zero telemetry**.

Core design principles:
- **4-Tier Hybrid Execution:** Routes tasks cleanly across **Tier 0** (deterministic local operations: scoped `Downloads` file tools, allowlisted shortcuts, read-only Git, gated PowerShell), **Tier 1** (Chrome/Edge MV3 DOM bridge with live ref stability and automatic UIA fallback on pre-dispatch disconnect), **Tier 2** (Windows UIA `<= 1.8 s` + on-device `Windows.Media.Ocr` + Win32 `SendInput`), and **Tier 3** (opt-in Vision with Set-of-Mark fusion, frame expiry, and capture exclusion).
- **Offline-First Deterministic Replay:** Recorded browser workflows replay directly through the extension with **no API key or cloud call required**, using semantic selectors and live target verification.
- **Explicit 3-Mode Safety Policy:** `Strict`, `Balanced`, and `Autonomous` modes — destructive deletion, PC power actions (double confirmation in `Autonomous`), payments/booking, terminal execution, and sensitive fields remain strictly protected.
- **Instant Global Kill-Switch:** Pressing **`Esc×2`** (twice within `450 ms`) from any standard window cancels active LLM turns, aborts audio capture/playback, cancels browser batches, stops automation, hides overlays, and pauses SaySkip immediately.
- **Local-First & Zero Telemetry:** No analytics SDKs, no crash beacons, no cloud proxy, and no hardcoded keys.

---

## Key Features

### Floating Pill & Dark-Glass UI (`ScreenPilot.Desktop`)
- **Obsidian Dark-Glass Theme (`Themes/DarkFluent.xaml` & `Themes/Icons.xaml`):** Solid `#F50B1120` surfaces, crisp `#334155` / `#EF4444` borders, rounded dark controls, slim `6 px` scrollbars, cyan focus rings, unified mouse-wheel scrolling across nested `Settings` tabs, and custom vector icons with zero external UI NuGet packages.
- **Minimized Startup Emblem & Idle Fade:** Starts minimized (`StartMinimized = true`) as a **`38×38` compact emblem** with live state rings/dots (`Listening` cyan pulse, `Working` amber ring, `Error` red ring/dot; reduced-motion safe) and a dismissible, capture-excluded **Right Ctrl** guide popup (`HasDismissedRightCtrlGuide`). After idle delay (`FadeAndClickThroughWhenIdle = true`), the pill fades and turns cross-process click-through (`WS_EX_TRANSPARENT`) with a companion **`PillWakeHandleWindow`**.
- **Screen Capture Toggle:** `ExcludePillFromCapture` (default `true`, Windows 10 2004+) live-toggles `WDA_EXCLUDEFROMCAPTURE` / `WDA_NONE` across the floating pill, wake handle, quick workflow popup, overflow flyout, and live subtitles overlay.
- **Smart Placement & Edge Snap:** 3-row auto-flip placement with strict `rcWork` monitor clamping (`PillPlacementCalculator`), magnetic edge snap, and persisted `PillPosition`.
- **Dynamic Overflow & Pinned Controls:** Fixed-width status slot (zero layout jitter). Pin/unpin `mic`, `drawer`, `record`, `overlay`, `snapshot`, `clear_session`, and `settings`; the **`>`** overflow flyout omits already-pinned buttons.
- **Dark Tray Menu (`TrayMenuWindow`):** Clicking `×` hides to the system tray (built-in `System.Windows.Forms.NotifyIcon` + custom dark WPF menu). Double-click restores; **Exit** cleanly unhooks global shortcuts and disposes services.
- **Win11 Chrome:** Dark title bar (`DWMWA_USE_IMMERSIVE_DARK_MODE`), rounded corners, and Mica backdrop on Windows 11 (graceful fallback on Windows 10).

### Voice Input Gate, Live Subtitles & Audio (`winmm.dll`)
- **Zero-Dependency Audio Pipeline:** Built-in Windows Multimedia API (`waveIn*` / `waveOut*`) capturing **`16 kHz` / 16-bit / mono PCM** and playing **`24 kHz` / 16-bit / mono PCM**, with **per-session external audio ducking** restored after capture and **no Windows SAPI** fallback.
- **Push-to-Talk & Hands-Free Modes (`VoiceInputGate`):**
  - Default **`PushToTalk`**: Hold the **Mic** button or **`RightCtrl`** (`200 ms` hold threshold; auto-repeat, chords, and stuck-release recovery handled cleanly).
  - Configurable **`HandsFree`**: Optional **`SaySkip`** wake-prefix filtering (`RequireWakePrefixInHandsFree`), configurable silence duration (`700 ms`) and prefix padding (`200 ms`), echo/playback-bleed suppression, and side-talk silent ignore.
- **Model-Specific VAD & Live Protocol Safety:** Emits `activityStart`/`activityEnd` and Proactive Audio options safely per model capability while preserving `responseModalities: ["AUDIO"]`.
- **Opt-In Spoken Replies (`EnableVoiceReplies = false` default):** Guards native audio until turn completion so suppressed or rewritten replies are never spoken aloud.
- **Live User Subtitles Overlay (`LiveSubtitleWindow`, `ShowLiveSubtitles = false` default):** Click-through (`WS_EX_NOACTIVATE | WS_EX_TRANSPARENT`), capture-excluded, DPI-aware bottom-center rolling 3-line tail (`680 px` physical cap) with `2.5 s` silence fade-out (`SubtitleFadeOutMs = 2500`), interim→final updates, out-of-order rejection, and honest unavailability on text-only providers like Ollama.
- **Language Modes:** `RomanHindi` *(default)* or `English`, powered by offline `DevanagariTransliterator`; typing tools default to Latin script unless `allowNonLatin=true`.

### Click-Through Overlay & AI Ghost Cursor
- **Annotation Overlay (`OverlayWindow`):** Full-virtual-screen, Per-Monitor v2 DPI-aware transparent window supporting negative multi-monitor origins.
- **Desktop Ghost Cursor (`AiCursorOverlayWindow`):** `80×80` DIP click-through arrow with aura and click ripple displayed during active desktop pointer/type/hotkey actions (optional `RestoreCursorAfterAiClicks = true`; respects Windows reduced motion).
- **Browser Virtual Arrow (`content.js`):** Click-through (`pointer-events: none`) SVG arrow + aura + click ripple inside the webpage DOM with a `350 ms` glow pulse on `dom_click`, `dom_type`, and `dom_fill_batch`.

### Smart Command Drawer & Quick Replay
- **Live Foreground Target Badge:** Updated via Win32 `EVENT_SYSTEM_FOREGROUND` (`ForegroundWindowWatcher`), resolving UWP `ApplicationFrameHost` window titles.
- **In-Memory History & Slash Commands:** `Up`/`Down` recalls the last 10 prompts (never persisted). Type `/<name>` to trigger saved workflows, or `/new` / `/clear` to reset rolling conversation memory.
- **Workflow Recorder & Offline-First Replay:** Toggle recording with **`Ctrl+Alt+R`**. Uses a 7-tier semantic selector chain (Shadow DOM + same-origin `<iframe>` aware, zero X/Y coordinates), masks sensitive fields and private URL parameters, replays **offline with zero API key**, and runs targeted self-healing only when a selector goes missing (max 2 attempts/step). Launch, rename, or delete workflows straight from the pill's Quick Replay popup.
- **Selectable Reply Card & Error Toast:** Selectable/copyable reply card with Markdown/thought stripping, wrapped error toast with operation-bound **Retry**, and a compact **`Copy Debug`** button when debug conversation recording is enabled and a turn fails.

### 4-Tier Perception, Scoped Files & Sheets Automation
- **Tier 0 — Scoped Deterministic Operations (`Tier0OperationsService`):**
  - **`downloads_files`** restricted strictly to the current user's `Downloads` folder (no traversal `..`, no root escapes, no symlinks/reparse points, no silent overwrite):
    - `list` — lists entries in `Downloads` or a relative subfolder.
    - `mkdir` — creates a folder using `path` (or `destination` alias); empty input returns `MISSING_PATH` (never misleading `OUTSIDE_DOWNLOADS`).
    - `move` — moves a file and **auto-creates missing relative parent subfolders** strictly inside `Downloads` (returns `FILE_NOT_FOUND` / `DESTINATION_EXISTS` cleanly without overwriting).
    - `organize` — **single-call batch move** using `extensions`, `pattern`, or `files` into `destination` (top-level only, **single confirmation modal** in `Balanced`/`Strict`, skips collisions, returns `movedCount`/`moved`, `skippedCount`/`skipped`, `createdFolders`, `existingFolders`, `failedItems`, and `summary`).
  - Vetted app shortcuts, read-only Git (`--no-pager`, fixed argument arrays), and hard-gated literal PowerShell queries.
- **Tier 1 — Fast Browser DOM Bridge (`SaySkip Browser Bridge`):**
  - Open Shadow DOM & same-origin `<iframe>` traversal, `inViewport`/`offscreen` tagging, YouTube scoped description expansion, and **same-URL live element ref preservation** (`pruneElementRefs`, max `600`) so repeated or auto-refresh snapshots never wipe valid unchanged DOM IDs.
  - Direct **`dom_navigate`** rule (and fast-fail hints on `BROWSER_ALREADY_OPEN`, blank-tab `paste_text`, and URLs passed to `type_text`), ordinary pre-dispatch disconnect fallback to fresh UIA (`delivery: "not_sent"`), and strict halt on post-send mutating disconnects (`delivery: "failed_uncertain"`).
- **Tier 2 — Desktop UIA, On-Device OCR & Win32 Input:**
  - `agent-desktop.exe mcp` (`<= 1.8 s` timeout, slim `r`/`t`/`n`/`d`/`c`/`a` nodes, allowlisted Electron `--force-renderer-accessibility`).
  - Built-in `Windows.Media.Ocr` (`desktop_ocr`, `desktop_click_text`, zero extra download/NuGet).
  - DPI-aware Win32 `SendInput`, `WM_INPUT` raw-input **user takeover** interrupt, focus-first app reuse (`InstalledAppIndex`), and Windows integrity / UIPI preflight (`TargetVerificationCoordinator`, optional unpackaged Admin restart).
- **Tier 3 — Vision Adapter & Deterministic Sheets Skill:**
  - `VisionAdapter` fuses UIA + OCR Set-of-Mark badges (`IoU > 0.55`, max `60`), enforces frame TTL expiry (`EVIDENCE_STALE`), per-monitor DPI scaling with negative origins, wrong-window checks (`WINDOW_CHANGED`), and `WDA_EXCLUDEFROMCAPTURE` refusal (`CAPTURE_EXCLUSION_REQUIRED`).
  - `SheetsFormattingSkill` enforces the single-TSV 4-step Google Sheets workflow (`window_control("focus", "chrome")` → `"Name Box"` → OS `press_hotkey("return")` → single `paste_text(plainText=true)`), `alt+slash` formatting without re-paste, and honest grid / Formula Bar read-back verification (`matched`, `PartialSample`, `Unreadable`, `Mismatch`).
- **Truthfulness & Loop Safety:**
  - `TurnOutcomeTracker` distinguishes data writes from navigation/focus and tracks `downloads_files` + compound download/paste tasks honestly.
  - `TruthfulnessReplyGuard` catches unverified completion claims and skips read-only inspection tools (`dom_snapshot`, `snapshot_window`, etc.) when citing unverified actions.
  - `LoopGuard` permits up to `6` repeatable edit/navigation keys on both `press_hotkey` and `dom_press_key` (e.g., `Backspace` to clear a date field), records blocked calls, and ensures aborted turns log `[FAIL]` (never `[OK]`).
  - Truthful stall/timeout codes (`OUTPUT_STALLED`, `TURN_TIMEOUT`, `SESSION_CLOSED`, `STREAM_ENDED`) prevent stale earlier tool errors from masking a later stall, with a single safe post-`list` continuation nudge when `downloads_files` still has pending moves.

---

## What's New (Recent Updates)

- **Downloads `downloads_files`, Stall Recovery & Invoice Form Policy (`faf0eae`, `842/842` tests):** `mkdir` `destination` alias + `MISSING_PATH`, `move` auto-created relative parent folders, single-call batch `organize`, helpful `SCOPE_REQUIRED` JSON-example hints, truthful `OUTPUT_STALLED`/`TURN_TIMEOUT` error codes + 1× post-`list` continuation, and non-payment `"Invoice"` typing exemption in `SafetyPolicyEngine`.
- **Live IRCTC & Browser Reliability Fixes (`faf0eae`):** Same-URL `pruneElementRefs()` (max `600`) stops `INVALID_REF` cascades across repeated snapshots; direct `BROWSER NAVIGATION RULE` + `type_text` URL fast-path; `TruthfulnessReplyGuard.BuildActionHint` skips inspection-only tools; `LoopGuard` allows repeatable `dom_press_key` keys and logs aborted turns as `[FAIL]`.
- **Opt-In Redacted Debug Conversation Recorder (`c77fe59`, `823/823` tests):** Local `.md` + `.jsonl` AI-ready session logs under `%LOCALAPPDATA%\sayskip\debug-logs\` (`RecordDebugConversations = false` default, `50` sessions / `25 MB` auto-rotation), outcome filename tags, **Copy Last Debug Log**, **Open Logs Folder**, **Clear All Logs**, and Error Toast **Copy Debug**.
- **Live Controls & Audio Polish (`f848724`, `811/811` tests):** Opt-in `Autonomous` double-confirmation strictly for deletion and PC power actions, Right Ctrl recovery, per-session external audio ducking, Windows SAPI removal, and default-off `EnableVoiceReplies`.
- **Live Subtitles & Voice Input Gate (`49d6962` / `43f9854`, `773/773` tests):** `VoiceInputGate` (Push-to-Talk & Hands-Free), model-specific VAD guards, and click-through capture-excluded `LiveSubtitleWindow`.
- **Tier 3 Vision & Sheets Skill (`e330bff` / `0b340c8`, `734/734` tests):** `VisionAdapter` with mark fusion/expiry/capture-exclusion enforcement and deterministic `SheetsFormattingSkill`.
- **4-Tier Router, Tier 0 Ops & Chrome Fallback (`8761476` / `06e0706` / `73b5ca2`, `709/709` tests):** Ordered `0 → 1 → 2 → 3` capability selection, scoped Tier 0 operations, and recoverable pre-dispatch Chrome disconnect fallback to UIA.
- **Modular Core Refactor (`3b337df`, `666/666` tests):** Extracted 7 focused modules (`OutcomeVerifier`, `AgentStateMachine`, `IntentAndTierRouter`, `VoiceAndAudioManager`, `ContextProvider`, `TargetVerificationCoordinator`, `ActionExecutor`) behind `AgentSessionOrchestrator`.
- **Key-Free Local Ollama & 1-Click Chrome Pairing (`1208678` / `bf3c14c`):** Loopback Ollama `/v1/models` discovery + text/tool actions with zero API keys, and approved `POST /pair` Chrome extension pairing with persistent DPAPI credentials and reset.
- **3-Mode Safety Migration & UIPI Preflight (`601a74b` / `93eeec2`):** Migrated `Strict` / `Balanced` / `Autonomous`, added Windows token integrity checks (fixed `ERROR_BAD_LENGTH` token-elevation buffer bug), and enforced desktop/DOM label verification before clicks.

---

## Architecture

```text
+-----------------------------------------------------------------------------+
|                    ScreenPilot.Desktop (WPF, .NET 10 LTS)                   |
|  +------------------+  +---------------------+  +------------------------+  |
|  | FloatingPill &   |  | OverlayWindow,      |  | Settings, Onboarding,  |  |
|  | WakeHandle /     |  | AiCursorOverlay &   |  | Confirm Modal,         |  |
|  | QuickReplay /    |  | LiveSubtitleWindow  |  | Dark TrayMenuWindow,   |  |
|  | Dark Tray Menu   |  | (WDA toggleable)    |  | About / Legal Notices  |  |
|  +--------+---------+  +----------+----------+  +-----------+------------+  |
|           +-----------------------+-------------------------+               |
|                                   | MVVM ViewModels + Win32 Services        |
|    +-----------------+------------+-------------+------------------+        |
|    |                 |                          |                  |        |
| [DoubleEscHook /  [WinMmAudio* + Ducking]  [DesktopInput /     [WindowsOcr /|
|  WakeHotkey /      (16k in / 24k out,       RawInput /          AppLauncher/|
|  ForegroundWatch]   VoiceInputGate)         DWM / Integrity]    Clipboard]  |
+----+-----------------+--------------------------+------------------+--------+
     |                 |                          |                  |
     v                 v                          v                  v
+-----------------------------------------------------------------------------+
|                     ScreenPilot.Core (.NET 10 LTS, UI-free)                 |
|  +---------------------------------+  +------------------+  +------------+  |
|  | AgentSessionOrchestrator        |  | SafetyPolicy     |  | DPAPI,     |  |
|  | - AgentStateMachine / LoopGuard |  | Engine           |  | Settings,  |  |
|  | - IntentAndTierRouter (0→1→2→3) |  | (Strict /        |  | Redactor,  |  |
|  | - Tier0OperationsService        |  |  Balanced /      |  | AuditLog,  |  |
|  | - ActionExecutor                |  |  Autonomous +    |  | Session &  |  |
|  | - ContextProvider               |  |  double-confirm  |  | Debug      |  |
|  | - TargetVerificationCoordinator |  |  Delete/Power)   |  | Recorders, |  |
|  | - OutcomeVerifier / ReplyGuard  |  +--------+---------+  | Workflows  |  |
|  | - VisionAdapter / SheetsSkill   |           |            +------------+  |
|  | - VoiceAndAudioManager          |           |                            |
|  +----+----------------+-----------+           |                            |
|       |                |                       |                            |
|       v                v                       v                            |
|  [IAiClient]     [IBrowserBridge]        [IDesktopAutomationBridge]         |
|  - Gemini Live   - Local WS / POST /pair - McpStdioAutomationBridge         |
|  - OpenAI REST     127.0.0.1:47831         (agent-desktop.exe mcp)          |
|  - Groq REST       (tab+doc bound,                                          |
|  - Custom REST      MV3 extension)                                          |
|  - Local Ollama                                                             |
+-------+----------------+-----------------------+----------------------------+
        | WSS/HTTPS/HTTP | ws://127.0.0.1:47831  | stdio JSON-RPC / CLI
        v                v                       v
 [AI Provider API]  [SaySkip Browser Bridge] [third_party/agent-desktop v1.4.1]
                    (MV3, Chrome/Edge 120+)  (Apache-2.0 Rust UIA core)
                                                        |
                                                        v
                                             [Target Windows Apps]
```

Key architectural choices:
- **Transport Locked for v1.0:** `stdio MCP` (`agent-desktop.exe mcp`) provides process isolation, `include_bounds: true` with `@<snapshot_id>:eN` refs, and instant hard-kill cancellation on `Esc×2`. (`--headed` CLI handles `press` and window operations without `--force`.)
- **Dynamic Tool Routing:** `SelectRelevantTools` sends context-relevant tools per turn (browser DOM vs desktop/UIA, cross-app when needed, vision tools only when `SupportsVision = true`).
- **Single-Source Key UX:** **Settings → AI & Models** is the sole place to enter, save, test, or clear API keys; **Readiness Check** (`OnboardingWindow`) is read-only.

---

## Repository Layout

```text
/
├── AGENTS.md                        # Project agent guide
├── README.md                        # This file
├── ScreenPilot.sln                  # .NET 10 LTS solution
├── THIRD_PARTY_NOTICES.txt          # Apache-2.0 + full shipped Rust/NuGet notices
├── .agents/
│   ├── rules/                       # license-security, csharp-ui, rust-ffi, structured-engineering
│   └── skills/                      # Project engineering & release-verify skills
├── docs/
│   ├── PRD.md                       # v1.0 scope & v1.1/v1.2 roadmap
│   ├── ARCHITECTURE.md              # Diagram, 4 tiers, extraction map, DPI/UIPI
│   ├── API_SPEC.md                  # Internal contracts & vision boundary
│   ├── DATABASE_ERD.md              # Local storage schemas
│   ├── DESIGN.md                    # Dark-glass design tokens & UI specs
│   ├── STORE_CHECKLIST.md           # Microsoft Store MSIX submission checklist
│   ├── AGENT_HANDOFF.md             # Full handoff & verification guide
│   ├── TASKS.md                     # Phased engineering checklist
│   └── MEMORY.md                    # Live state, test counts & decisions
├── extensions/
│   └── screenpilot-browser/         # SaySkip Browser Bridge MV3 v1.0.0 (Chrome 120+)
├── packaging/
│   ├── inno/ScreenPilot.iss         # Inno Setup 6 per-user installer (SaySkip-Setup-1.0.0.exe)
│   └── msix/
│       ├── Package.appxmanifest     # Microsoft Store MSIX manifest template
│       └── Assets/                  # 44 generated SaySkip MSIX PNG assets
├── scripts/
│   ├── fetch-upstream.ps1           # Clones pinned vercel-labs/agent-desktop v1.4.1
│   ├── generate-brand-assets.ps1    # Generates 2 ICOs, 4 MV3 PNGs & 44 MSIX PNGs
│   ├── build-setup.ps1              # Publishes win-x64 & builds SaySkip-Setup-1.0.0.exe
│   └── build-msix.ps1               # Stages, validates & packages MSIX
├── src/
│   ├── ScreenPilot.Core/            # UI-free .NET 10 library (73 .cs files)
│   └── ScreenPilot.Desktop/         # WPF .NET 10 Windows SDK app (38 .cs files)
├── tests/
│   ├── browser-recovery.test.cjs    # Node.js MV3 DOM/worker recovery tests (14/14)
│   └── ScreenPilot.Core.Tests/      # xUnit unit test suite (54 .cs files, 842/842)
└── third_party/
    └── agent-desktop/               # Gitignored upstream v1.4.1 (unmodified)
```

---

## AI Providers

Cloud BYOK providers support **universal 3-slot DPAPI backup key rotation** (`#1`, `#2`, `#3` — 12 slots total): on HTTP `429` / `RESOURCE_EXHAUSTED` before any desktop action runs, the active key cools down for `60 s` and SaySkip retries once with the next available slot (logging metadata-only `key_rotated` events).

| Provider | Transport / Endpoint | Default Model (editable) | Live Voice / STT | Vision Capture | Key Required |
|---|---|---|---|---|---|
| **Gemini Live API** *(default)* | `BidiGenerateContent` WebSocket (`x-goog-api-key` header, `responseModalities: ["AUDIO"]`, sliding-window compression) | `models/gemini-live-1` *(auto-migrates legacy preview; supports `models/gemini-4-live`)* | Yes (`16 kHz` in / `24 kHz` out) | Yes | Yes (BYOK DPAPI) |
| **OpenAI (ChatGPT API)** | `https://api.openai.com/v1` (`/chat/completions`, Bearer) | `gpt-6.2-sol` | No (text + tools) | Yes | Yes (BYOK DPAPI) |
| **Groq** | `https://api.groq.com/openai/v1` (`/chat/completions`, Bearer) | `openai/gpt-oss-120b` | No (text + tools) | No | Yes (BYOK DPAPI) |
| **GitHub Models / Custom REST** | `https://models.github.ai/inference` *(editable HTTPS URL)* | `openai/gpt-4.1` | No (text + tools) | No | Yes (BYOK DPAPI) |
| **Local Ollama** *(implemented)* | `http://127.0.0.1:11434/v1` *(HTTPS required + warning for remote hosts)* | `gemma4:e2b` *(selectable from installed models)* | No (text + tools; no STT) | No | **No (key-free)** |

> Note: Standalone GitHub Models API was retired on July 30, 2026; point the Custom REST slot at Microsoft Foundry or any OpenAI-compatible `/chat/completions` HTTPS endpoint. For offline use, run Ollama strictly on loopback (`127.0.0.1`).

---

## Automation Tool Catalog

All **36 tools** are defined in [AssistantToolCatalog.cs](src/ScreenPilot.Core/Ai/AssistantToolCatalog.cs) and dispatched by `AgentSessionOrchestrator` / `ActionExecutor`:

| Category | Count | Tools |
|---|---|---|
| **Scoped Tier 0 Files (`Downloads` only)** | 1 | `downloads_files` (`list`, `mkdir`, `move`, `organize`) |
| **App, Window & UIA** | 9 | `launch_app`, `snapshot_window`, `click_element`, `type_text`, `paste_text`, `set_focus`, `press_hotkey`, `window_control`, `batch_actions` |
| **Browser DOM (`SaySkip Browser Bridge`)** | 14 | `dom_snapshot`, `get_form_state`, `get_page_metadata`, `list_open_tabs`, `dom_click`, `dom_type`, `dom_fill_batch`, `dom_navigate`, `dom_scroll`, `dom_download`, `dom_hover`, `dom_select`, `dom_wait`, `dom_press_key` |
| **Precision Desktop Input, OCR & SoM** | 10 | `desktop_ocr`, `desktop_click_at`, `desktop_hover_at`, `desktop_drag`, `desktop_scroll`, `desktop_wait`, `desktop_action_batch`, `desktop_click_text`, `desktop_click_mark`, `type_at_mark` |
| **On-Demand Vision Fallback** *(`SupportsVision` only)* | 2 | `capture_annotated_view`, `capture_desktop_view` |

Snapshot & DOM safeguards:
- UIA snapshots omit field `Value`s and emit slim `d` (placeholder/description) and `c` (parent/dialog context), capped at `120` prioritized interactive controls.
- Browser DOM snapshots traverse open Shadow DOM roots and same-origin `<iframe>`s, prioritize dialogs/Name Box/autocomplete options, tag `inViewport`/`offscreen`, label Google Sheets `"Name Box"` (`t-name-box`), emit `isSensitive`, mask password/sensitive values, and preserve unchanged live element IDs across repeated same-URL snapshots (max `600`).
- Element refs are strictly separated: `@<snapshot_id>:eN` for UIA tools and numeric IDs (`1`, `2`, ...) for `dom_*` tools.

---

## Shortcuts & Controls

| Action | Default Binding | Notes |
|---|---|---|
| **Global Emergency Kill-Switch** | **`Esc×2`** *(within `450 ms`)* | Highest priority; ignores synthetic `LLKHF_INJECTED` events. Cancels LLM turns, audio, browser batches, workflows, and hides overlays immediately. |
| **Push-to-Talk Voice** | Hold **`RightCtrl`** *(`200 ms`)* or Mic button | Configurable (`RightCtrl` / `LeftCtrl` / custom) in **Settings → General**. Auto-repeat and chords (`Ctrl+C/V/T`) are ignored. |
| **Record / Stop Workflow** | **`Ctrl+Alt+R`** | Configurable in **Settings → General** (avoids Chrome `Ctrl+Shift+R` hard reload). |
| **Wake & Focus Pill** | **`Ctrl+Shift+Space`** | Configurable (`WakePillHotkey`). Brings the pill out of idle fade / tray cleanly. |
| **Dismiss Popup / Flyout** | Single **`Esc`** | Closes command drawer, overflow, Quick Replay, or Access Notice cleanly. |
| **Command History** | **`Up` / `Down`** in Command Drawer | Cycles last 10 submitted prompts in memory only. |
| **Run Saved Workflow / Reset** | **`/<name>`**, **`/new`**, **`/clear`** | Type in Command Drawer (zero-LLM replay for workflows). |
| **Hide Pill / Quit App** | Pill **`×`** → Tray · Tray **Exit** | `×` hides to the dark tray menu; **Exit** cleanly unhooks global hooks and disposes services. |

---

## Security, Safety Modes & Privacy

- **Three Safety Modes** (**Settings → General**):
  - **`Strict`** *(default)*: Requires approval before every change or command.
  - **`Balanced`**: Permits routine UI actions, window control, and read-only CLI immediately; prompts before local file writes/moves, sensitive operations, and all hard-gated risks. Legacy `Root` / `TestingUnrestricted` preferences migrate safely to **`Balanced`** until explicitly changed.
  - **`Autonomous`**: Permits routine, local-file, and single-step actions immediately (with explicit opt-in notice), while **permanent deletion and PC power actions always require double confirmation**, and terminal/payment/booking/sensitive protections remain enforced.
- **Payment, Form & Booking Safety:** `PayPattern` covers checkout, purchase, UPI, Net Banking, Razorpay, Paytm, PhonePe, NEFT, RTGS, IMPS, wallet, `Book Now`, and `Confirm Booking`. Plain typing into non-payment form metadata fields (e.g., `"Invoice Month"` / `"Invoice Number"` / `"Invoice Date"` on Google Forms) no longer causes false-positive `Pay` modals, while real payment buttons (`Pay Now`, `Checkout`) and all actions inside payment/checkout/banking windows remain hard-gated as `Pay`.
- **API Key Protection:** Stored exclusively via Windows **DPAPI** (`ProtectedData`, `DataProtectionScope.CurrentUser`) with atomic writes and `CryptographicOperations.ZeroMemory` buffer clearing. Keys travel only in HTTP/WebSocket headers (`x-goog-api-key` or `Authorization: Bearer`), never in URLs or logs.
- **Browser Bridge Hardening:** Loopback-only (`127.0.0.1`), `Origin` checks, `POST /pair` explicit desktop approval with throttling and 24 s deadline, constant-time `FixedTimeEquals` pairing token auth, tab + document binding, live cancellation, and `http://`/`https://`-only navigation/downloads.
- **Redaction & Zero Telemetry:** `LogRedactor` scrubs API keys, Bearer tokens, JSON secret fields (`password`, `otp`, `pin`, `cvv`, `card`, `token`, etc.), 13–19 digit card numbers (preserving 13-digit Unix ms timestamps), and boundary-safe PIN/OTP values. Zero analytics SDKs, zero crash beacons, and zero background network calls beyond user-initiated API requests.

---

## Local Data Storage

All local state resides under `%LOCALAPPDATA%\sayskip\` (with a safe, one-time, non-destructive migration copy from legacy `%LOCALAPPDATA%\ScreenPilot\` preserving legacy DPAPI entropy):

| File / Folder | Contents |
|---|---|
| `settings.json` | Non-secret preferences (provider, models, base URLs, `SafetyMode`, `ResponseLanguageMode`, `ListeningMode`, `WakePrefix`, `ShowLiveSubtitles`, `SubtitleFadeOutMs`, `EnableVoiceReplies`, `StartMinimized`, `HasDismissedRightCtrlGuide`, `FadeAndClickThroughWhenIdle`, `ExcludePillFromCapture`, `ShowAiCursorEffects`, `RestoreCursorAfterAiClicks`, `EnableElectronAccessibilityFlag`, `RecordDebugConversations`, `DebugLogMaxSessions`, `DebugLogMaxTotalBytes`, hotkeys, `PinnedPillButtons`, `PillPosition`, `AuditLogEnabled`, `EnableSessionTraces`). |
| `secrets.bin` | Windows DPAPI (`CurrentUser`) encrypted store holding up to 12 API key slots (4 cloud providers × 3) and the persistent `browser-bridge-token`. |
| `logs/audit.jsonl` | Optional redacted SHA-256 hash-chained local activity & latency log (`snapshot_ms`, `llm_ms`, `action_ms`, `node_count`, `payload_bytes`). |
| `traces/` | Optional local offline `.html` + `.txt` session timelines (max 15 sessions; omits free-form prompts, replies, and raw payloads). |
| `debug-logs/` | Opt-in redacted AI-ready `.md` + `.jsonl` troubleshooting bundles (default **OFF**; max `50` sessions / `25 MB` oldest-first auto-rotation). |
| `workflows/*.json` | Recorded semantic browser workflows (zero X/Y coordinates; sensitive fields and private URL parameters masked). |

---

## Debug Conversation Recording & Export

When you want to diagnose a failing turn without screenshots or re-typing errors:

1. Open **Settings → General → Diagnostics** and toggle **Record debug conversations** *(default **OFF** for privacy and Store compliance)*.
2. Each turn writes a compact, paste-friendly Markdown log plus `.jsonl` sidecar under `%LOCALAPPDATA%\sayskip\debug-logs\`, named with an outcome badge:
   `yyyy-MM-dd_HH-mm-ss_[TAG]_sayskip.md` (`OK`, `FAIL`, `UNVERIFIED`, `TIMEOUT`, `UIPI`, `CANCELLED`).
3. Includes environment metadata (IST timestamp, version, OS, DPI, safety mode, provider/model, flags, bridge status), user input (`Text` or final `"Heard:"` transcript), redacted foreground context, routing/tier decisions, chronological tool-call timeline with redacted args/results, safety/PTT/`Esc×2`/takeover events, raw-vs-rewritten reply diff, and concise errors.
4. **Never persists raw audio bytes, screenshot image bytes, or OCR text.** Every string passes through `LogRedactor`, and all disk I/O runs asynchronously off `_turnLock` / `_audioLock`.
5. Use **Copy Last Debug Log**, **Open Logs Folder**, **Clear All Logs**, or the Error Toast **`Copy Debug`** button. Auto-rotates oldest files first at **50 sessions** / **25 MB**.

---

## Getting Started

### Prerequisites

- **OS:** Windows 10 (19041 / 2004+) or Windows 11 (`x64`)
- **.NET SDK:** `.NET 10` LTS (`10.0.x`)
- **For rebuilding `agent-desktop.exe` from source:** Rust `>= 1.89.0`, Visual Studio C++ Build Tools 2022, and optionally `cargo-deny`
- **Optional:** Node.js (for `node --check` & `node --test tests/browser-recovery.test.cjs`), Inno Setup `6.x` (local installer), and Windows SDK `makeappx.exe` (MSIX packaging)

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

### 3. Build, Run & Test

```powershell
# Restore & build (.NET 10 LTS)
dotnet restore ScreenPilot.sln
dotnet build ScreenPilot.sln -c Debug
dotnet build ScreenPilot.sln -c Release -m:1

# Run full .NET unit tests (842/842 passing at faf0eae)
dotnet test ScreenPilot.sln --no-build -c Release -m:1

# Run Chrome/Edge MV3 extension checks & recovery tests (14/14 passing)
node --check extensions/screenpilot-browser/background.js
node --check extensions/screenpilot-browser/content.js
node --check extensions/screenpilot-browser/popup.js
node --test tests/browser-recovery.test.cjs

# Launch the desktop app
dotnet run --project src/ScreenPilot.Desktop -c Release
```

### 4. First-Run Setup

1. Open **Settings → AI & Models** and save + test your API key (Gemini Live recommended for voice + text + vision), or choose **Local Ollama** (no key required).
2. Return to **Settings → General → Readiness Check → Run Setup Check** to verify your key/provider, `agent-desktop.exe`, `Esc×2` hook, and audio devices.

---

## Chrome / Edge Browser Extension

See [extensions/screenpilot-browser/README.md](extensions/screenpilot-browser/README.md) (`SaySkip Browser Bridge` `v1.0.0`, `minimum_chrome_version: "120"`):

1. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
2. Click **Load unpacked** and select `extensions/screenpilot-browser`.
3. Open the **SaySkip Browser Bridge** extension popup and click **Connect to SaySkip**.
4. Verify the extension ID on the desktop pairing prompt and click **Allow** (manual pairing-token copy remains available under **Settings → General** as a fallback, alongside **Disconnect / Reset Pairing**).
5. After pairing, the token stays in trusted `chrome.storage.local` and `chrome.alarms` + backoff (up to `30 s`) auto-reconnects across restarts.

> Note: After updating `content.js` or `background.js`, click **Reload** on the extension card and refresh open target tabs.

---

## Packaging & Distribution

### Brand Assets

All icons and PNGs are generated deterministically from vector geometry (zero external downloads/NuGet):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/generate-brand-assets.ps1
```

Outputs `2` Windows `.ico` files, `4` MV3 extension PNGs, and `44` MSIX PNG assets under `packaging/msix/Assets/`.

### Option A — Per-User Windows Installer (Inno Setup 6)

```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-setup.ps1
```

Publishes self-contained `Release win-x64` (`.NET 10` runtime bundled, `*.pdb` excluded) and compiles `artifacts/installer/SaySkip-Setup-1.0.0.exe` via [packaging/inno/ScreenPilot.iss](packaging/inno/ScreenPilot.iss) (per-user install to `%LOCALAPPDATA%\Programs\SaySkip`, no admin prompt, preserves `AppId` for clean upgrades, bundles `THIRD_PARTY_NOTICES.txt` and `app.ico`).

> **Note:** Rebuild `SaySkip-Setup-1.0.0.exe` after pulling `faf0eae` so the installer includes the latest fixes. Generated installers are currently **unsigned** (no `signtool` configured), and Inno Setup `6.7.3` prints `Non-commercial use only` — review signing and commercial licensing before public distribution.

### Option B — Microsoft Store MSIX (`v1.0` Target)

See [docs/STORE_CHECKLIST.md](docs/STORE_CHECKLIST.md) for `rescap:runFullTrust` justification, certification notes, and submission checklist. All `44/44` MSIX PNGs are validated; **2 Partner Center placeholders remain open** in [packaging/msix/Package.appxmanifest](packaging/msix/Package.appxmanifest) (`TODO_PARTNER_CENTER_PACKAGE_IDENTITY_NAME`, `TODO_PARTNER_CENTER_PUBLISHER_ID`).

```powershell
# Dry-run stage check (before Partner Center IDs are filled in)
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1 -AllowPlaceholders

# Store upload package (after real Partner Center identity values are set)
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1
```

---

## UIPI & Windows Limitations

- Standard non-admin builds (including Microsoft Store MSIX with `rescap:runFullTrust`) run at **Medium Integrity** (`uiAccess="false"`).
- Under Windows **UIPI** (User Interface Privilege Isolation), a non-admin process cannot inspect, click, drag, type into, or intercept `Esc×2` / global hotkeys while an **elevated (Run as Administrator)** window or UAC prompt holds focus.
- SaySkip surfaces a styled access notice (`Dismiss` / `×` / `Esc`) and offers optional unpackaged Admin restart when non-elevated; it never attempts privilege bypasses. Elevated UIA support (`uiAccess="true"`) is deferred to a future direct code-signed `.msi` installer (`v1.2+`).

---

## Licensing & Third-Party Notices

- **SaySkip Desktop & Core (`src/`):** Proprietary, closed-source commercial software (`VirtualLabs`).
- **Automation Core (`third_party/agent-desktop`):** Official [`vercel-labs/agent-desktop`](https://github.com/vercel-labs/agent-desktop) **`v1.4.1`** under **Apache License 2.0** (commit `e00ed7ab4b53e5dbbe2a01600783b33ca97fbd29`, unmodified).
- **Runtime NuGet Dependency:** Only `System.Security.Cryptography.ProtectedData 11.0.1` (**MIT**, Microsoft Corporation).
- **Transitive Rust Audit:** Verified via `cargo deny --manifest-path third_party/agent-desktop/Cargo.toml check licenses` (`licenses ok`; permissive licenses only, unused `MPL-2.0` allowance warning only).
- **Full Notices:** Bundled beside the executable as [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and viewable under **Settings → About / Legal Notices**.
- **Banned Dependencies (Hard Policy):** No `GPL`, `AGPL`, `SSPL`, `FSL-1.1-MIT`, `PolyForm Shield`, `CC-BY-NC`, `OmAI`, non-English Moonshine weights, `espeak-ng`/`piper`, `thefuzz`/`fuzzywuzzy`, `posthog`, `microsoft/OmniParser`, or `anntnzrb/agent-desktop`.

---

## Roadmap

- **v1.0 (Near-Complete — `faf0eae`):** Rebrand & brand assets, dark-glass WPF pill (`38×38` minimized emblem, Right Ctrl guide, idle fade + wake handle, capture-exclusion toggle, dark tray menu), 4-tier hybrid routing (`Tier 0` scoped `Downloads` `list`/`mkdir`/`move`/`organize` + shortcuts + Git + gated PowerShell, `Tier 1` Chrome/Edge MV3 bridge with 1-click pairing & live ref preservation, `Tier 2` UIA + `Windows.Media.Ocr` + `WM_INPUT` takeover, `Tier 3` `VisionAdapter` + `SheetsFormattingSkill`), 36-tool catalog, Gemini Live (`AUDIO`) + OpenAI/Groq/Custom REST (12-slot DPAPI rotation) + key-free local Ollama, `VoiceInputGate` + `LiveSubtitleWindow` + audio ducking, 3-mode safety policy (`Strict` / `Balanced` / `Autonomous` with double-confirm on delete/power), offline-first workflow recorder/replay/self-healing, opt-in redacted `DebugConversationRecorder`, and per-user `SaySkip-Setup-1.0.0.exe`.
  - *Remaining before Microsoft Store submission:* Final manual live walkthrough (`5.1` & `5.2`), replacing the 2 Partner Center identity placeholders in `Package.appxmanifest`, signed MSIX lifecycle/WACK validation (`5.4`), and installer code signing / commercial license review.
- **v1.1:** Optional permissively licensed offline voice packs and expanded local Ollama capabilities.
- **v1.2+:** Direct code-signed **`.msi`** installer (`Program Files`, `uiAccess="true"`) for elevated/Administrator UIA automation.
