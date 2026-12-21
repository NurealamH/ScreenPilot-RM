# ScreenPilot

A Windows 10/11 desktop AI assistant combining a dark-glass **C# .NET 10 LTS WPF** floating pill and click-through overlay with the Apache-2.0 **`vercel-labs/agent-desktop`** Windows UI Automation core (`v1.4.1`) and an optional zero-dependency **Chrome/Edge Manifest V3** browser bridge.

> **Status:** Active development (internal codename `ScreenPilot` — final commercial brand name TBD before Microsoft Store launch). Current build: `v0.1.0` · `289/289` unit tests passing (`Release`).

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

ScreenPilot lets you speak or type natural-language commands to see, guide, and automate Windows desktop apps and browser pages — **bring your own API key (BYOK)**, encrypted locally with Windows DPAPI, with **zero telemetry**.

Core design principles:
- **Hybrid Speed + Reach:** Routes Chrome/Edge actions through a lightweight loopback Manifest V3 DOM bridge when connected, and automatically falls back to Windows UI Automation (`agent-desktop.exe mcp`) and DPI-aware Win32 `SendInput` for native desktop apps.
- **Explicit Safety Gates:** Hard-gates destructive and sensitive operations (`Delete`, `Pay`, `Send`, `Submit`, `Install`, `Terminal`, password/card/OTP fields) behind a `Confirm` modal defaulting to **Cancel**.
- **Instant Global Kill-Switch:** Pressing **`Esc×2`** (twice within 450 ms) from any standard window cancels active LLM turns, aborts audio capture/playback, kills running automation calls, hides overlays, and pauses the assistant immediately.
- **Local-First & Zero Telemetry:** No analytics SDKs, no crash beacons, no cloud proxy, and no hardcoded keys.

---

## Key Features

### Floating Pill & Dark-Glass UI (`ScreenPilot.Desktop`)
- **Obsidian Dark-Glass Theme (`Themes/DarkFluent.xaml` & `Icons.xaml`):** Custom rounded dark controls (`ComboBox`, slim `6px` `ScrollBar`, rotating `Expander`, `TextBox`/`PasswordBox` with cyan focus rings, `CheckBox`, `ToolTip`) and uniform Lucide-style vector SVG icons. No external UI NuGet packages.
- **State-Driven Animations:** Breathing cyan dot (`Idle` / `Ready`), animated 4-bar voice waveform (`Listening` / `Thinking` / `Acting`), rotating cyan-to-indigo border shimmer (`Thinking` / `Acting`), pulsing red halo while recording workflows, and crimson rim on `Paused`/`Error`.
- **Constant-Width Layout & Dynamic Overflow:** Pill displays concise 1–2 word status labels (`Ready`, `Connecting…`, `Listening…`, `Thinking…`, `Acting…`, `Recording…`, `Confirm`, `Paused`, `Stopped`, `Error`) without width jitter. Secondary actions live in a dynamic **`>`** icon-only overflow flyout that automatically excludes buttons already pinned on the pill.
- **Pin / Unpin Controls:** Choose which optional controls stay pinned on the pill (`mic`, `drawer`, `record`, `overlay`, `snapshot`, `clear_session`, `settings`) in **Settings → General**.
- **System Tray Lifecycle:** Clicking `×` hides the pill to the system tray (using built-in `System.Windows.Forms.NotifyIcon` — no `Hardcodet.NotifyIcon.Wpf`). Double-click the tray icon to restore; **Exit** shuts down cleanly and unhooks global shortcuts.
- **Win11 Chrome:** Settings window applies dark title bar (`DWMWA_USE_IMMERSIVE_DARK_MODE`), rounded corners, and Mica backdrop on Windows 11 (graceful fallback on Windows 10), with a vector-generated window/tray icon (`AppIconFactory`).

### Click-Through Overlay & AI Ghost Cursor
- **Annotation Overlay (`OverlayWindow`):** Full-virtual-screen, Per-Monitor v2 DPI-aware transparent window (`WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_TOOLWINDOW | WS_EX_NOACTIVATE | WS_EX_TOPMOST`, excluded from screen captures via `WDA_EXCLUDEFROMCAPTURE`). Supports negative multi-monitor origins.
- **Desktop Ghost Cursor (`AiCursorOverlayWindow`):** Tiny `80×80` DIP click-through window showing a glowing SVG AI arrow with a soft `36×36` purple/cyan trailing aura and compact click ripple **only** during active desktop pointer actions — collapses automatically (`450 ms`) and never floats over the UI while connecting or thinking. Respects Windows reduced motion (`SystemParameters.ClientAreaAnimation`).
- **Browser Virtual Arrow (`content.js`):** Click-through (`pointer-events: none; z-index: 2147483647`) virtual SVG arrow + `36×36` aura + click ripple inside the webpage DOM, gliding (`160 ms`) to target elements on `dom_click`, `dom_type`, and `dom_fill_batch`, plus a `350 ms` CSS outline/glow pulse.

### Smart Command Drawer
- **Live Target Badge:** Compact dot + app name badge (`Chrome`, `Edge`, `Notepad`, `Desktop`) with zero redundant suffixes.
- **In-Memory Command History:** Press `Up` / `Down` Arrow in the input box to recall the last 10 submitted commands (never persisted to disk).
- **Slash Commands (`/`):** Type `/` to filter and launch saved workflows directly via zero-LLM autopilot replay. `/new` and `/clear` reset rolling conversation memory.
- **Sleek Reply Card & Friendly Error Toast:** Final user-facing assistant replies appear in a compact dark-glass card (internal `thought` parts and raw Markdown markers stripped). Errors map to human-readable 1-line messages (e.g., `"Couldn't find that element on screen."`) with a clickable **Retry** button — never dumped into the pill.

### Voice Push-to-Talk (`winmm.dll`)
- Zero-dependency Windows Multimedia API (`waveIn*` / `waveOut*`) audio pipeline: **`16 kHz` / 16-bit / mono PCM** capture and **`24 kHz` / 16-bit / mono PCM** playback (default).
- Triggered by holding the **Mic** icon button or holding **`RightCtrl`** (`200 ms` hold threshold; `LeftCtrl` shortcuts like `Ctrl+C/V/T` are ignored; auto-repeat and chord combinations are rejected safely).
- Instant `waveOutReset` / `waveInReset` silence and abort on **`Esc×2`**.

### Multi-Step Goal Loop & Universal App Launch
- **Progress-Aware Stuck Detection (`TurnLoopGuard`):** Raised `MaxToolRounds = 25` with state-version tracking so multi-field forms and multi-step flows complete instead of hitting restrictive per-tool hard caps. Blocks only repeated identical failures or zero-progress loops.
- **Action Batching (`batch_actions` & `dom_fill_batch`):** Execute multi-field fills and sequential steps in a single LLM round-trip while checking `SafetyPolicyEngine` on every step.
- **Universal `launch_app` (`InstalledAppIndex`):** Built-in aliases (`notepad`, `calc`, `explorer`, `settings`, `chrome`, `edge`, `vscode`, `paint`, etc.) plus cached scanning of Start Menu `.lnk` shortcuts and `shell:AppsFolder` UWP/Store apps (zero `cmd.exe`/`powershell.exe` wrapper shells). Bypasses the Chrome extension for launched desktop apps and waits up to `3 s` (`Esc×2`-cancellable) for a visible window before returning `{ ok, processName, activeWindowTitle }`.
- **Clipboard-First Auto-Paste:** Non-sensitive desktop `type_text` payloads `> 50` characters save the clipboard on a dedicated STA thread, paste via `Ctrl+V`, wait `50 ms`, and restore the prior clipboard (falling back gracefully to standard typing on error).
- **Dynamic Tool Routing:** Sends only the ~10–11 context-relevant tools per turn (`dom_*` when Chrome/Edge + extension connected; desktop/UIA tools otherwise; vision capture tools only when the active provider has `SupportsVision = true`).
- **Rolling Conversation Memory:** Retains the last 8 turns in memory only, stripping old UIA snapshots to keep prompts slim and latency low.
- **Strict Truthfulness & Post-Action Verification:** Includes `activeWindowTitle` and camelCase `verification` metadata on key actions; system prompt forbids claiming success unless tools explicitly return `ok: true` and focus matches.

### Workflow Recorder, Zero-LLM Autopilot & Self-Healing AI
- Toggle recording with **`Ctrl+Alt+R`** (or the pill's Record button) to capture browser actions using **semantic selectors** (`data-testid`, `aria-label`, `id`, `name`, `role+text`, fallback CSS — zero X/Y coordinates).
- **Automatic PII Masking:** Passwords, OTP/2FA codes, card numbers, and sensitive fields are replaced with `{{password}}` / `{{field_name}}` placeholders at both the extension and C# save boundaries.
- **Zero-LLM Deterministic Replay:** Saved workflows replay directly through the browser extension without calling any AI API.
- **Self-Healing Fallback:** If a selector fails during replay, ScreenPilot pauses, captures a pruned DOM snapshot, invokes the active AI provider solely to resolve that step (max 2 heal attempts/step), optionally saves the healed selector, and resumes fast deterministic replay.

---

## Architecture

```text
+-------------------------------------------------------------------------+
|                 ScreenPilot.Desktop (WPF, .NET 10 LTS)                  |
|  +---------------+  +------------------+  +--------------------------+  |
|  | FloatingPill  |  | OverlayWindow &  |  | Settings, Onboarding,    |  |
|  | (Topmost,     |  | AiCursorOverlay  |  | Confirm Modal, Tray Icon,|  |
|  |  Draggable)   |  | (Click-through)  |  | About / Legal Notices    |  |
|  +-------+-------+  +--------+---------+  +------------+-------------+  |
|          +-------------------+-------------------------+                |
|                              | MVVM ViewModels + Win32 Services         |
|          +-------------------+--------------------+                     |
|          |                   |                    |                     |
|   [DoubleEscHook]     [WinMmAudio*]        [DesktopInput / Vision /     |
|   (WH_KEYBOARD_LL)    (16k in / 24k out)    WindowsAppLauncher]         |
+----------+-------------------+--------------------+---------------------+
           |                   |                    |
           v                   v                    v
+-------------------------------------------------------------------------+
|                  ScreenPilot.Core (.NET 10 LTS, UI-free)                |
|  +-------------------------+  +-------------------+  +---------------+  |
|  | AgentSessionOrchestrator|  | SafetyPolicyEngine|  | DPAPI Store & |  |
|  | (State machine, idleCts,|  | (Strict / Testing |  | Settings /    |  |
|  |  TurnLoopGuard, Memory) |  |  Unrestricted)    |  | Audit / Flows |  |
|  +----+---------------+----+  +---------+---------+  +---------------+  |
|       |               |                 |                               |
|       v               v                 v                               |
|  [IAiClient]    [IBrowserBridge]  [IDesktopAutomationBridge]            |
|  - Gemini Live  - Local WS 127.0.0.1 - McpStdioAutomationBridge         |
|  - OpenAI REST    (MV3 extension)    (agent-desktop.exe mcp)            |
|  - Groq REST                                                            |
|  - Custom REST                                                          |
+-------+------------------+----------------------+-----------------------+
        | WSS/HTTPS (BYOK) | ws://127.0.0.1:47831 | stdio JSON-RPC / CLI
        v                  v                      v
 [AI Provider API]  [Chrome/Edge MV3]   [third_party/agent-desktop v1.4.1]
                    (Pruned DOM &       (Apache-2.0 Rust UIA core)
                     virtual cursor)              |
                                                  v
                                        [Target Windows Apps]
```

Key architectural choices:
- **Transport Locked for v1.0:** `stdio MCP` (`agent-desktop.exe mcp`) provides full process isolation, `include_bounds: true` alongside `@<snapshot_id>:eN` refs, and instant hard-kill cancellation on `Esc×2`. (`--headed` CLI is used for `press` and window operations without `--force`, leaving upstream's blocked-combo safeguard intact.)
- **Idle-Timeout Guard (`idleCts`):** `AgentSessionOrchestrator` passes a linked `CancellationTokenSource` directly into `await foreach (_aiClient.ReceiveEventsAsync(idleCts.Token))` (`10 s` silence after text/audio output, `35 s` pre-output response wait, suspended during tool execution/confirm modals) plus a guaranteed `finally` reset to `Idle`/`Ready`.
- **Single-Source Key UX:** **Settings → AI & Models** is the sole place to enter, save, test, or clear API keys; **Readiness Check** (`OnboardingWindow`) is strictly read-only.

---

## Repository Layout

```text
/
├── AGENTS.md                        # Agent & engineering rules for this repo
├── README.md                        # This file
├── ScreenPilot.sln                  # .NET 10 LTS solution
├── THIRD_PARTY_NOTICES.txt          # Apache-2.0 + full shipped Rust/NuGet notices
├── .agents/rules/                   # license-security, csharp-ui, rust-ffi rules
├── docs/
│   ├── PRD.md                       # v1.0 scope & v1.1/v1.2 roadmap
│   ├── ARCHITECTURE.md              # Detailed module contracts & DPI/UIPI design
│   ├── DESIGN.md                    # Dark-glass design tokens & UI specs
│   ├── STORE_CHECKLIST.md           # Microsoft Store MSIX submission checklist
│   ├── TASKS.md                     # Phased engineering checklist
│   └── MEMORY.md                    # Session state, audit notes & decisions
├── extensions/
│   └── screenpilot-browser/         # Zero-dependency Chrome/Edge MV3 extension
├── packaging/
│   ├── inno/ScreenPilot.iss         # Local test installer script (Inno Setup)
│   └── msix/Package.appxmanifest    # Microsoft Store MSIX manifest template
├── scripts/
│   ├── fetch-upstream.ps1           # Clones pinned vercel-labs/agent-desktop v1.4.1
│   ├── build-setup.ps1              # Publishes win-x64 & builds local Setup .exe
│   └── build-msix.ps1               # Stages & packages MSIX (+ optional signing)
├── src/
│   ├── ScreenPilot.Core/            # UI-free .NET 10 library (AI, safety, bridges,
│   │                                #   DPI, DPAPI, workflows, storage, formatting)
│   └── ScreenPilot.Desktop/         # WPF (.NET 10) app (pill, overlays, settings,
│                                    #   tray, WinMM audio, Win32 input/vision)
├── tests/
│   └── ScreenPilot.Core.Tests/      # xUnit unit tests (289 tests)
└── third_party/
    └── agent-desktop/               # Gitignored upstream v1.4.1 (unmodified)
```

---

## AI Providers

All providers support **universal 3-slot DPAPI backup key rotation** (`#1`, `#2`, `#3`): on HTTP `429` / `RESOURCE_EXHAUSTED` before any desktop action has run, the active key cools down for `60 s` and ScreenPilot retries once with the next available slot (logging metadata-only `key_rotated` events).

| Provider | Default Endpoint / Transport | Default Model (editable) | Live Native Voice | Vision Capture |
|---|---|---|---|---|
| **Gemini Live API** *(default)* | `BidiGenerateContent` WebSocket (`x-goog-api-key` header) | `models/gemini-2.5-flash-native-audio-preview-12-2025` | Yes (`16 kHz` in / `24 kHz` out) | Yes |
| **OpenAI (ChatGPT API)** | `https://api.openai.com/v1` (`/chat/completions`, Bearer) | `gpt-6.2-sol` *(editable)* | No (text + tools) | Yes |
| **Groq** | `https://api.groq.com/openai/v1` (`/chat/completions`, Bearer) | `openai/gpt-oss-120b` *(editable)* | No (text + tools) | No |
| **GitHub Models / Custom REST** | `https://models.github.ai/inference` *(editable HTTPS URL)* | `openai/gpt-4.1` *(editable)* | No (text + tools) | No |
| **Local Ollama** *(v1.1 roadmap)* | Local HTTP | `gemma4:e2b` / `gemma4:e4b` | Planned offline packs | Planned |

> Note: Standalone GitHub Models API was retired on July 30, 2026; keep the Custom REST slot pointed at Microsoft Foundry or any OpenAI-compatible `/chat/completions` HTTPS endpoint.

---

## Automation Tool Catalog

All 26 tools are registered in `AgentSessionOrchestrator` and defined in [AssistantToolCatalog.cs](file:///d:/Code/ScreenPilot/src/ScreenPilot.Core/Ai/AssistantToolCatalog.cs):

| Category | Tools |
|---|---|
| **App & Window / UIA** | `launch_app`, `snapshot_window`, `click_element`, `type_text`, `set_focus`, `press_hotkey`, `window_control`, `batch_actions` |
| **Browser DOM (MV3 Extension)** | `dom_snapshot`, `dom_click`, `dom_type`, `dom_fill_batch`, `dom_navigate`, `dom_scroll`, `dom_download`, `dom_hover`, `dom_select`, `dom_wait`, `dom_press_key` |
| **Precision Desktop Input (`SendInput`)** | `desktop_click_at`, `desktop_hover_at`, `desktop_drag`, `desktop_scroll`, `desktop_wait` |
| **On-Demand Vision Fallback** *(opt-in, `SupportsVision` only)* | `capture_annotated_view` (browser Set-of-Mark JPEG, max `1280px`, `q=0.6`), `capture_desktop_view` (active window JPEG, max `1280px`, `q=0.6`, optional grid + Set-of-Mark markers) |

Snapshot & DOM safeguards:
- UIA snapshots omit field `Value`s and include slim `"c"` parent/dialog context (`<= 40` chars, capped at `120` prioritized interactive controls).
- Browser DOM distillation traverses open Shadow DOM roots and same-origin `<iframe>`s, masks sensitive/password values, and skips hidden elements, CSS, scripts, and SVGs.
- Element refs use snapshot-qualified `@<snapshot_id>:eN` format; bare `@eN` is rejected.

---

## Shortcuts & Controls

| Action | Default Binding | Notes |
|---|---|---|
| **Global Emergency Kill-Switch** | **`Esc×2`** *(within 450 ms)* | Highest priority. Cancels LLM turns, audio, workflows, automation, and hides overlays immediately. |
| **Push-to-Talk Voice** | Hold **`RightCtrl`** *(200 ms)* or hold Mic button | Configurable in **Settings → General**. `LeftCtrl` and chords (`RightCtrl+C/V/T`) are ignored. |
| **Record / Stop Workflow** | **`Ctrl+Alt+R`** | Configurable in **Settings → General** (avoids Chrome `Ctrl+Shift+R` hard reload). |
| **Command History** | **`Up` / `Down`** in Command Drawer | Cycles last 10 submitted prompts in memory only. |
| **Run Saved Workflow / Clear** | **`/<name>`**, **`/new`**, **`/clear`** | Type in Command Drawer. |
| **Hide Pill / Quit App** | Pill **`×`** → Tray · Tray **Exit** | `×` hides to system tray; **Exit** cleanly unhooks global keyboard hook and disposes services. |

---

## Security, Safety Modes & Privacy

- **Safety Modes** (**Settings → General**):
  - **`Strict`** *(default)*: Requires explicit confirmation modal (**Cancel** default focus) for `Download`, `Install`, `Submit`, `Send`, `Delete`, `Pay`, `Terminal`, and `SensitiveField` (passwords, OTP/2FA, card/bank/SSN).
  - **`TestingUnrestricted`**: Opt-in local testing mode (displays an amber warning) allowing `Download` and `Install` without prompts. `Delete`, `Pay`, `Send`, `Submit`, `Terminal`, `SensitiveField`, destructive CLI arg blocking, **`Esc×2`**, secret redaction, and activity logging remain permanently active.
- **API Key Protection:** Stored exclusively via Windows **DPAPI** (`ProtectedData`, `DataProtectionScope.CurrentUser`) with atomic file replacement and `CryptographicOperations.ZeroMemory` buffer clearing. Keys are sent only via headers (`x-goog-api-key` or `Authorization: Bearer`), never in URLs or logs.
- **Browser Bridge Hardening:** Binds strictly to `127.0.0.1` (never `0.0.0.0`), validates `Origin` (`chrome-extension://` / `extension://` only to prevent CSWSH), and verifies the persistent DPAPI pairing token in the first WebSocket frame using constant-time `FixedTimeEquals`. `dom_navigate` and `dom_download` accept `http://` and `https://` only.
- **Redacted Hash-Chained Audit Log:** `LogRedactor` scrubs API keys, Bearer tokens, registered runtime secrets, and password assignments. `audit.jsonl` enforces a strict schema allowlist (no raw typed text, clipboard text, screenshots, base64 images, audio, or UI field values), SHA-256 hash-chaining across restarts, and bounded rotation (`2 MB` × `5` files).
- **Zero Telemetry:** Zero analytics SDKs, zero crash beacons, and zero background network calls beyond user-initiated API requests.

---

## Local Data Storage

All local state resides under `%LOCALAPPDATA%\ScreenPilot\`:

| File / Folder | Contents |
|---|---|
| `settings.json` | Non-secret preferences (active provider, models, base URLs, `safetyMode`, hotkeys, `pinnedPillButtons`, `showAiCursorEffects`, `confirmAllActions`, `auditLogEnabled`, onboarding state, pill position). |
| `secrets.bin` | Windows DPAPI (`CurrentUser`) encrypted store holding up to 12 API key slots (4 providers × 3) and the persistent `browser-bridge-token`. |
| `logs/audit.jsonl` | Optional redacted SHA-256 hash-chained local activity & latency telemetry log (`snapshot_ms`, `llm_ms`, `action_ms`, `node_count`, `payload_bytes`). |
| `workflows/*.json` | Recorded semantic browser workflows (zero X/Y coordinates; sensitive values masked as `{{placeholder}}`). |

---

## Getting Started

### Prerequisites

- **OS:** Windows 10 (1809+) or Windows 11 (`x64`)
- **.NET SDK:** `.NET 10` LTS (`10.0.x`, e.g., `10.0.405`)
- **For rebuilding `agent-desktop.exe` from source:** Rust `>= 1.89.0` (tested on `1.100.1` stable), Visual Studio C++ Build Tools 2022, and optionally `cargo-deny` (`0.22.3`)
- **Optional:** Node.js (for JS syntax validation with `node --check`) and Inno Setup `6.x` / Windows SDK `makeappx.exe` (for packaging)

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

Produces `third_party/agent-desktop/target/release/agent-desktop.exe`, which `ScreenPilot.Desktop.csproj` copies beside the executable automatically (`PreserveNewest`).

### 3. Build, Run & Test (.NET 10 LTS)

```powershell
# Restore & build
dotnet restore ScreenPilot.sln
dotnet build ScreenPilot.sln -c Debug
dotnet build ScreenPilot.sln -c Release

# Run unit tests (289 tests in ScreenPilot.Core.Tests)
dotnet test ScreenPilot.sln -c Release

# Launch the desktop app
dotnet run --project src/ScreenPilot.Desktop -c Release
```

### 4. First-Run Setup

1. Open **Settings → AI & Models** and save + test your API key (Gemini Live recommended for voice + text + vision).
2. Return to **Settings → General → Readiness Check → Run Setup Check** to verify your key, `agent-desktop.exe`, `Esc×2` hook, and microphone/speaker devices.

---

## Chrome / Edge Browser Extension

See [extensions/screenpilot-browser/README.md](file:///d:/Code/ScreenPilot/extensions/screenpilot-browser/README.md) for quick setup:

1. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
2. Click **Load unpacked** and select `extensions/screenpilot-browser`.
3. In **ScreenPilot → Settings → General → Browser Extension Bridge**, click **Copy Pairing Token**.
4. Open the **ScreenPilot Bridge** extension popup, paste the token (default port `47831`), and click **Save & Connect**.
5. After initial pairing, `chrome.alarms` keepalive + `1s → 15s` exponential backoff auto-reconnects automatically across restarts.

> Note: After modifying `extensions/screenpilot-browser/content.js` or `background.js`, click the **Reload** icon on the extension card and refresh open tabs.

---

## Packaging & Distribution

### Option A — Local Test Installer (`ScreenPilot-Setup-0.1.0.exe`)

```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-setup.ps1
```

Publishes self-contained `Release win-x64` and compiles `artifacts/installer/ScreenPilot-Setup-0.1.0.exe` using [ScreenPilot.iss](file:///d:/Code/ScreenPilot/packaging/inno/ScreenPilot.iss) (per-user install to `%LOCALAPPDATA%\Programs\ScreenPilot\`, no admin prompt required, includes `THIRD_PARTY_NOTICES.txt` license page).

> **Important Licensing Caveat:** Inno Setup `6.7.3` prints `Non-commercial use only`. Use `ScreenPilot-Setup-*.exe` for **local testing only** — do not distribute commercially with the free non-commercial Inno Setup build.

### Option B — Microsoft Store MSIX (`v1.0` Target)

See [docs/STORE_CHECKLIST.md](file:///d:/Code/ScreenPilot/docs/STORE_CHECKLIST.md) for Partner Center identity placeholders, `rescap:runFullTrust` justification, required PNG assets, and smoke-test matrix.

```powershell
# Dry-run stage check (before Partner Center IDs & PNG assets are added)
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1 -AllowPlaceholders

# Unsigned Microsoft Store upload package (after placeholders & Assets\*.png are added)
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1

# Optional external sideload test signing (keep .pfx outside git)
$env:SCREENPILOT_PFX_PASSWORD = "<external-password>"
powershell -ExecutionPolicy Bypass -File scripts/build-msix.ps1 -PfxPath "C:\path\outside\repo\dev.pfx"
```

---

## UIPI & Windows Limitations

- Standard non-admin builds (including Microsoft Store MSIX with `rescap:runFullTrust`) run at **Medium Integrity** (`uiAccess="false"`).
- Under Windows **UIPI** (User Interface Privilege Isolation), a non-admin process cannot inspect, click, drag, type into, or intercept `Esc×2` / global hotkeys while an **elevated (Run as Administrator)** window or UAC prompt holds focus.
- ScreenPilot surfaces a clear notice when access is denied and never attempts privilege bypasses. Elevated UIA support (`uiAccess="true"`) is deferred to a future direct code-signed `.msi` installer (`v1.2+`).

---

## Licensing & Third-Party Notices

- **ScreenPilot Desktop & Core (`src/`):** Proprietary, closed-source commercial software.
- **Automation Core (`third_party/agent-desktop`):** Official [`vercel-labs/agent-desktop`](https://github.com/vercel-labs/agent-desktop) **`v1.4.1`** under **Apache License 2.0** (commit `e00ed7ab4b53e5dbbe2a01600783b33ca97fbd29`, unmodified).
- **Runtime NuGet Dependency:** Only `System.Security.Cryptography.ProtectedData 11.0.1` (**MIT**, Microsoft Corporation).
- **Transitive Rust Audit:** Verified via `cargo deny --manifest-path third_party/agent-desktop/Cargo.toml check licenses` (`licenses ok`) — 74 shipped third-party crates + 3 Apache-2.0 workspace crates, all permissively licensed (`Apache-2.0`, `MIT`, `Unicode-3.0`, `Unlicense`, dual permissive).
- **Full Notices:** Bundled beside the executable as [THIRD_PARTY_NOTICES.txt](file:///d:/Code/ScreenPilot/THIRD_PARTY_NOTICES.txt) and viewable inside the app under **Settings → About / Legal Notices**.
- **Banned Dependencies (Hard Policy):** No `GPL`, `AGPL`, `SSPL`, `FSL-1.1-MIT`, `PolyForm Shield`, `CC-BY-NC`, `OmAI`, non-English Moonshine weights, `espeak-ng`/`piper`, `thefuzz`/`fuzzywuzzy`, `posthog`, `microsoft/OmniParser`, or `anntnzrb/agent-desktop`.

---

## Roadmap

- **v1.0 (Current):** Dark-glass WPF floating pill, click-through overlay, `80×80` ghost cursor, `Esc×2` kill-switch, Gemini Live BYOK voice + OpenAI/Groq/Custom REST providers with 3-slot rotation, Chrome/Edge MV3 bridge, workflow recorder/autopilot/self-healing AI, `launch_app`, MSIX packaging, and full license audit. *(Remaining: final brand reservation, PNG assets, Store MSIX smoke-test & submission checklist.)*
- **v1.1:** Local **Ollama** (`gemma4:e2b` / `gemma4:e4b`) offline mode and optional permissively licensed offline voice packs.
- **v1.2+:** Direct code-signed **`.msi`** installer (`Program Files`, `uiAccess="true"`) for elevated/Administrator UIA automation.
