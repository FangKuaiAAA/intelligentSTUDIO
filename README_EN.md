<p align="center">
  <img src="assets/icons/intelligentSTUDIO.png" width="128" alt="intelligentSTUDIO">
</p>

<h1 align="center">intelligentSTUDIO</h1>

<p align="center">Smart Studio · A better Apple Intelligence on Windows</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4" alt="Platform">
  <img src="https://img.shields.io/badge/Electron-31-47848F" alt="Electron">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB" alt="Python">
  <img src="https://img.shields.io/badge/.NET-8-512BD4" alt=".NET">
  <img src="https://img.shields.io/badge/license-GPLv3-blue" alt="License">
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README_EN.md">English</a>
</p>

A system-level AI assistant for Windows. It deeply integrates conversation, visual understanding, writing, image, and notification capabilities into the Windows ecosystem, delivering a local interaction experience close to native system features.

The core assistant is named **Dony** — a real-time, on-demand Agent that can carry out system-level tasks. It supports Fast Mode and Task Mode, and prioritizes completing tasks through direct operations such as the Windows API, Shell, and MCP rather than indirect GUI clicks.

<p align="center">Hold on — here's a GIF demo</p>

<p align="center">
  <img src="assets/desktop-demo.gif" width="100%" alt="intelligentSTUDIO desktop demo">
</p>

Video demo & introduction: [Spent half a year fully recreating 9+ Apple Intelligence features on Windows — a marquee Agent that operates the computer! intelligentSTUDIO official release introduction!] https://www.bilibili.com/video/BV12h4h6iECi/?share_source=copy_web&vd_source=1c5cd0bad2bd2f12b9362d68b7cb8977

Please like, coin, and follow (Bilibili "三连") — thank you!

## Features

| | Feature | Description |
| :---: | --- | --- |
| <img src="assets/icons/Dony.png" width="28"> | **Dony system-level assistant** | `Alt+Space` wakes the typing mode and `Alt+D` wakes the voice mode (notification-center menu); the wake animation is a rainbow marquee similar to Apple Intelligence. Tools are invoked via Function Calling to perform file read/write, app start/stop, system toggles (Bluetooth / WiFi / volume / brightness / hotspot / power saving, etc.), clipboard, window management, scheduled tasks, alarms & timers, and more. It supports long-term memory (via long-press) and can directly click, swipe, and drag on-screen content. |
| <img src="assets/icons/视觉智能.png" width="28"> | **Smart Vision** | `Alt+V` or the notification-center menu selects a screen region to understand content, translate, extract text, recognize objects, or search for objects. |
| <img src="assets/icons/书写辅助.png" width="28"> | **Writing Assistant** | Select text, move the mouse to the beginning of the text, click the label, then choose Proofread, Rewrite, Adjust tone, or Summarize as a table; `double-press Ctrl` directly opens the rewrite panel. |
| <img src="assets/icons/intelligentSTUDIO.png" width="28"> | **Notification Intelligence** | Multiple notifications from the same app are merged into a single summary; in Smart Do Not Disturb mode, only important notifications pop up alerts. |
| <img src="assets/icons/照片智能编辑器.png" width="28"> | **Photo Editor** | Crop, filter, erase, expand, and reconstruct. |
| <img src="assets/icons/图乐园.png" width="28"> | **Image Studio** | Select elements and combine prompts with styles to generate images. |
| | **Edge extension** | Use Smart Vision inside the browser, and use Dony to organize tabs, favorites, and bookmarks. |
| | **Office add-in** | Use Writing Assistant and Image Studio inside Word, Excel, and PowerPoint, with automatic context-based illustration generation. |
| | **First-run onboarding** | The welcome and setup flow on first launch after installation, which then proceeds to STUDIO Settings. |

## Dony

Dony is the core assistant of intelligentSTUDIO: `Alt+Space` wakes the typing mode, and `Alt+D` wakes the voice mode (notification-center menu).

### Two Execution Modes

Both modes are **ReAct** (think and act as you go): each step follows "judge → act → observe the result → decide the next step", and the plan is revised as the actual situation evolves. The difference lies in **available tools, request quotas, and budget**.

| Mode | Trigger | Strategy | Request limit |
| --- | --- | --- | --- |
| **Fast Mode** | Default | ReAct, prioritizing direct tools (Windows API / Shell / MCP); falls back to UIA only when those are unavailable | **5** (`FAST_MAX_REQUESTS`); once the limit is reached, only `show_card` is allowed to present the result before wrapping up |
| **Task Mode** | Invoked via `enter_task_mode` when the request is judged complex | Also ReAct; `update_plan` only serves as a **preliminary step list** — it does not require figuring everything out at once, and can be updated repeatedly during execution | **40** safety limit (`TASK_MAX_REQUESTS`) |

The mode is decided by the first model request; if more steps are discovered during execution, it can switch at any time.

### Tool Restrictions by Mode

**Task Mode is a superset of Fast Mode**: every tool available in Fast Mode is also available in Task Mode. Task Mode adds two kinds of incremental capabilities:

- **GUI operations**: `gui_click`, `shot_click`, `gui_drag`, `shot_drag`, `gui_scroll` (click, drag, and scroll via screen/screenshot coordinates)
- **Task planning**: `update_plan` (Fast Mode has no such action)

Tools are scoped by `Tool.modes`; tools unavailable in the current mode are **not visible** to it:

| Scope | Tools |
| --- | --- |
| **Fast Mode** | All tools except those listed under "Fast Mode only" below (system / files / network / `uia_click` / `uia_list_controls` / `screenshot_understand` / `edge_browser`, etc.) |
| **Task Mode** | All Fast Mode tools **+** `gui_click`, `shot_click`, `gui_drag`, `shot_drag`, `gui_scroll`, `update_plan` |
| **Fast Mode only** | `enter_task_mode` (it is itself the entry point for switching modes, so it is naturally no longer needed once in Task Mode) |

> **About plan**: Task Mode **has** `update_plan`, but it is a ReAct-style "preliminary step list" — it only writes down the steps determinable at this moment and updates them when the direction changes during execution; it does not require thinking everything through first and then following it rigidly. Fast Mode **does not have** `update_plan` (single-step requests don't need planning).

Fast Mode also has hard request-count limits; exceeding them raises an error and requires switching to Task Mode:

| Limit | Value | Behavior on exceeding |
| --- | --- | --- |
| Screenshot understanding | **1** per message (`FAST_MAX_SCREENSHOT`) | Error: "Fast Mode allows at most 1 screenshot per message; for multiple understandings, call enter_task_mode" |
| UIA control operations | **2** per message (`FAST_MAX_UIA`) | Error: "Fast Mode allows at most 2 control operations; please use direct tools or call enter_task_mode" |
| Model requests | **5** (`FAST_MAX_REQUESTS`) | Forced wrap-up, keeping only `show_card` |

Therefore **coordinate/screenshot-based clicking, dragging, and scrolling can only run in Task Mode**; in Fast Mode, if a request involves clicking, the model is asked to call `enter_task_mode` first.

### Tool Capabilities (Function Calling)

**System-level direct operations (prioritized, fastest)**

| Category | Tools |
| --- | --- |
| System status | `get_system_status` (CPU / memory / disk / GPU) |
| Wireless & toggles | `set_radio` (Bluetooth / WiFi / hotspot), `set_system_toggle` |
| Volume / brightness / power | `set_volume`, `set_brightness`, `set_power_mode` |
| Apps | `list_apps`, `open_app`, `close_app` |
| Files | `list_directory`, `read_file`, `write_file`, `delete_files` (requires confirmation), `search_files` |
| Windows / clipboard | `manage_window`, `clipboard` |
| Scheduled tasks / startup items | `create_scheduled_task`, `delete_scheduled_task`, `manage_startup` |
| Alarms / timers | `set_alarm`, `set_timer` |
| Devices | `eject_device` |
| Shell / keyboard | `run_shell`, `press_keys`, `type_text` |
| Network | `web_search`, `web_fetch`, `open_website` |
| Browser | `edge_browser` (tab / favorites organization) |

**Interface awareness & operations**

| Capability | Tools |
| --- | --- |
| Read controls | `uia_list_controls` (Windows UIA) |
| Click controls | `uia_click` |
| Screenshot understanding | `screenshot_understand` (the screenshot is passed directly to the main model as an image) |
| Image-based click / drag | `shot_click`, `shot_drag` (coordinates are auto-converted according to screenshot scaling) |
| Screen-coordinate click / drag / scroll | `gui_click`, `gui_drag`, `gui_scroll` |

> Click-type operations and repeated screenshots are available **only in Task Mode**; mentioning "click" in Fast Mode automatically prompts a mode switch.

### Windows UIA Control Operations

Dony directly calls Windows **UI Automation (UIA)** and reads the system's **semantic control tree** rather than screen pixels.

Most mainstream desktop Agents (including the various GUI Agent projects) almost all take the "screenshot → visual localization → coordinate click" route — very few treat the UIA control tree as the **primary execution path**. The difference is not just about speed:

| | UIA control operations | Screenshot + coordinate click |
| --- | --- | --- |
| Localization basis | Control tree (name / type / AutomationId) | Image pixels |
| Execution method | `InvokePattern` semantic trigger | Move cursor + simulate press/release |
| Needs coordinates | **No** | Yes, and affected by DPI & scaling |
| When occluded | Unaffected (can click in the background) | Clicks the occluder |
| Cursor | Never moves | Seizes the user's mouse |
| Applicable UI | Native controls (Win32 / WinUI3 / WPF / Qt…) | Any UI |

**The three tools**

| Tool | Purpose |
| --- | --- |
| `uia_list_controls` | Enumerate actionable controls within a window: name, type, and the control center's `@(x,y)` |
| `uia_click` | Locate a control by name / type / AutomationId, preferring direct activation via `InvokePattern`; falls back to a real mouse only when the control does not support Invoke |
| `gui_click` | Used only when an `@(x,y)` is obtained but direct Invoke is impossible (screen pixel coordinates) |

**Operation priority** (already written into the system prompt; the model executes accordingly)

1. **First `uia_click` to activate directly** — no mouse movement, no coordinates needed; the most stable and fastest
2. Only an `@(x,y)` is available → use `gui_click` to click that coordinate
3. The window has no control tree → `screenshot_understand` + `shot_click`

**Why keep step 3**: Chromium / Electron self-drawn UIs (music players, WeChat, VS Code, etc.) do not expose a control tree by default — UIA only sees an empty container covering the whole window. Dony **probes first** and only falls back to screenshots after confirming there are no usable controls, so it never idles repeatedly on UIA.

**Localization & safety**

- Control search is restricted to the **target window subtree**, so it won't accidentally match same-named buttons in other windows
- `InvokePattern` is a semantic-level trigger (equivalent to "pressing this button"), independent of whether the window is in the foreground and unaffected by occlusion
- When the coordinates don't match the spatial layout of the most recent screenshot (treating image coordinates as screen coordinates), it refuses directly and gives a corrective path rather than clicking blindly
- When the target position is blocked by another window, it refuses to click, avoiding "one click that brings another window to the front"

**Extended capabilities**

- **MCP**: invokes user-configured MCP servers (Settings → MCP)
- **Skill**: `load_skill` loads skill packs (Settings → Skills)
- **Memory**: `remember` / `forget` long-term memory
- **Cards**: `show_card` displays result cards (see below)

### Card System

Every result of Dony's operations is presented as a **card** — **each card is the operated item itself**: a file, a toggle, a device, a piece of weather information. What the user sees is not an "operation log" but the object itself.

| Card element | Meaning |
| --- | --- |
| Title | Item name ("WiFi", "report.docx", "Timer") |
| Subtitle | Status or value ("On", "5:00", "32°C") |
| Icon | A line icon of the corresponding type (24×24; see the "Icons" section below) |
| Main image (optional) | Website screenshot, weather image, etc. |
| Gradient background | Generated by `theme`; same-type cards look visually consistent |
| Controls (optional) | `switch` toggle / `slider` / `segments` three-segment selector |

Design points:

1. **Card = object**: a card is not a text record like "WiFi turned on"; it is the "WiFi" card itself (with its toggle). A card's disappearance = the object's state ends.
2. **Two-way feedback**: toggle, drag the slider, select a segment → send to the backend → the backend reads back the system's real value → if the system didn't accept it, the control automatically flips back, avoiding the "it didn't take effect" illusion.
3. **Same rhythm as the text**: cards follow the body text and share the same fly-in sequence (flying in from below with a uniform step); the last card landing = the result box expands to its final height with no second jump.
4. **Controls assigned by type**: boolean states use toggles (WiFi / Bluetooth / DND), continuous values use sliders (volume / brightness), fixed levels use a three-segment selector (power mode: Power Saver / Balanced / High Performance).
5. **Special cards**:
   - Weather card: icon + itemized details (rain probability, wind, humidity)
   - Website card: website screenshot on the left; clicking opens it in the default browser and dismisses Dony
   - Timer / alarm: the subtitle ticks in real time
6. **Icon spec**: 24×24 canvas, stroke 1.7, rounded line caps, `currentColor`; geometry redrawn on an SF Symbols skeleton to ensure consistent visual weight within a row.

## Notification Intelligence & Smart Do Not Disturb

Notification Intelligence is driven by local small models, **does not use keywords or rules**, and runs fully offline.

### Components

| Component | Model / mechanism | Description |
| --- | --- | --- |
| Importance determination | **bge-small-zh-v1.5** (INT8 ONNX, ~24 MB) | Sentence vector + nearest-example kNN, 5–8 ms per item, no torch dependency |
| Summary generation | **Qwen2.5-0.5B-Instruct** (INT4 ONNX) | Merges into a ≤30-character Chinese summary, supports incremental rewriting |
| Focus mode detection | WNF / FocusSessionManager / SHQueryUserNotificationState | Read-only system state with a three-level fallback |
| Notification listening | `winsdk` UserNotificationListener | Reads the Windows notification center |

Category vectors are computed offline from the example set by `scripts/build_notification_classifier.py` and written to `models/bge-small-zh-v1.5/classifier.json`; no keyword matching is performed at runtime.

### Summary logic

1. Notifications from the same app (AUMID) are grouped together
2. Sliding window + 5-second deduplication
3. When the threshold is reached (default 3 notifications) → debounce wait → Qwen generates a one-sentence summary
4. When a new notification arrives, the summary is **incrementally rewritten** on top of the old one
5. A Toast pops up "App · notification summary"

### Smart Do Not Disturb logic

1. Poll the system focus mode (DND toggle / focus session / quiet hours)
2. When focus is active, only notifications judged **important** by the `classifier` pop up + play a sound
3. Non-important notifications silently enter the summary queue
4. Normal behavior resumes after focus is turned off

## Photo Editor

The Photo Editor is a standalone WinUI3 app (`photo-app`) providing four core capabilities:

### Erase

Click an object in the picture to automatically recognize its outline and erase it. **Outline recognition relies on SAM (Segment Anything Model)**: the encoder extracts image features and the decoder outputs a precise mask from the click prompt.

Erased content can be generated in two ways:

- **Built-in model**: the local Moebius inpainting model directly fills in the erased region (available offline)
- **API interface**: calls the configured image-editing model (OpenAI-compatible API) to generate the fill content

### Expand

Extends the canvas outward from the original image, with the generative model filling in the newly added region, used to adjust composition or complete the edges.

### Reconstruct

Generates a 3D point-cloud image from a **single photo** (SHARP model, Node + onnxruntime-node + WebGPU inference):

1. Reconstruct a single image into a Gaussian point cloud
2. The user chooses a new viewing angle
3. The generative model fills in the vacant areas after the viewpoint change, recomposing the photo

## Running Notes

> **The main process is the core**: Dony, Smart Vision, Writing Assistant, Notification Intelligence, the Photo Editor inference service (8772), etc., all rely on the main process `intelligentSTUDIO.exe` to launch local services. **If the main process is terminated, some functions of these standalone apps will malfunction** (e.g., the Photo Editor reports the service is unavailable, or the Office add-in can't reach 8771).
>
> **Launching "STUDIO Settings" automatically restarts the main process** (the settings page checks port 8767 and silently starts it if not running); you can also start/restart it manually in "STUDIO Settings → General → Main Process".

## Interface Preview

<p align="center">
  <img src="assets/onboarding/dony.png" width="270" alt="Dony chat">
  <img src="assets/onboarding/notifications.png" width="270" alt="Notification Intelligence">
  <img src="assets/onboarding/playground.png" width="270" alt="Image Studio">
</p>

## System Requirements

### Installed version (recommended, no Node / Python / .NET needed)

The installer bundles all runtimes; end users **do not need** to install Node.js, Python, or .NET:

- Electron runtime (desktop shell)
- Python runtime and all dependencies (packaged as `intelligentstudio-backend.exe` via PyInstaller `--onedir`)
- .NET runtime (WinUI3 sub-apps are `SelfContained=true`)

Therefore you only need:

- Windows 10 21H2 or later, or Windows 11.
- A GPU supporting DirectX 12 (some visual features depend on it).
- WebView2 Runtime (preinstalled on Windows 11; install it on Windows 10 if missing).
- About 4 GB of disk space (including local models).

### Running from source (developers)

Requires the following toolchain:

- Node.js 18+
- Python 3.10+ (3.12 recommended)
- .NET 8 SDK (to build the WinUI3 sub-apps; `dotnet build` auto-restores dependencies)

## Tech Stack

### Desktop shell & frontend

- **Electron 31**: main process, global hotkeys, tray, multi-window (overlay / tray menu / alarm)
- **React + Vite + TypeScript**: overlay UI (wake animation, visual panel, conversation results)
- **WebView2**: 3D scene rendering for the Photo Editor

### Backend

- **Python 3.12 + FastAPI + uvicorn**: 8 local services
- **PyInstaller (`--onedir`)**: packaged as `intelligentstudio-backend.exe`, dispatched via `--service <name>`
- Ports: 8766 voice / 8767 Agent / 8768 visual bridge / 8769 App API / 8770 notifications / 8771 Office bridge / 8772 photo inference

### WinUI3 sub-apps

- **C# / .NET 8 + Windows App SDK** (`SelfContained=true`, independent of the target machine's .NET runtime)
- Includes: Settings, Dony chat, Image Studio, Photo Editor, onboarding

### Local AI inference

| Capability | Solution |
| --- | --- |
| Speech recognition | sherpa-onnx (Zipformer, Chinese-English bilingual, streaming) |
| Speech synthesis | edge-tts (Microsoft online TTS, no local model) |
| Notification summary / classification | ONNX Runtime (Qwen2.5-0.5B INT4 + bge-small-zh-v1.5) |
| Image segmentation / inpainting | ONNX Runtime (SAM / Moebius) |
| 3D reconstruction | Node + onnxruntime-node + WebGPU (SHARP) |

### System integration

- **pywin32** (`win32gui` / `win32clipboard` / `win32api`): window operations and clipboard
- **uiautomation + comtypes**: global selection listening, text write-back
- **winsdk**: Windows notification listening and Do Not Disturb

### Packaging & distribution

- **electron-builder**: model-free installer (NSIS single exe)
- **Inno Setup 6**: installer including models (`DiskSpanning` volume splitting, exceeding the 4 GB single-file limit)
- **tar (bsdtar)**: model package (ZIP64, supports over 2 GB)

## Directory Structure

```
electron/         Electron main process & preload scripts
src/              Frontend UI (React + Vite + TypeScript)
backend/          Python backend (FastAPI services, Dony Agent, vision / voice / notification / image / Office bridges)
settings-app/     STUDIO Settings (WinUI3, models / MCP / notifications / general)
dony-app/         Dony chat (history, WinUI3)
playground-app/   Image Studio (WinUI3)
photo-app/        Photo Editor (WinUI3)
onboarding-app/   First-run onboarding (WinUI3)
extension/        Microsoft Edge extension (Smart Vision + tab / favorites organization)
office/           Office add-ins (Word / Excel / PowerPoint)
scripts/          Installation, build, and helper scripts
models/           Local models (voice / vision)
assets/           Icons and media assets
```

## Quick Start

### Installed version users

> **The source code on GitHub does not include model files** (exceeding the repository size limit); models are only provided in **Releases**. Releases provide a complete installer including models (4 split volume files).

1. Download all 4 files from **Releases**: `intelligentstudio-full-1.1.0.exe` and `-1/-2/-3.bin`.
2. Put them in the **same directory**, then double-click `intelligentstudio-full-1.1.0.exe` to install.
3. After installation, launch `intelligentSTUDIO.exe`; the first launch enters the setup wizard.
4. Follow the wizard to fill in the model configuration and complete onboarding.

### Running from source (developers)

1. Install dependencies:

   ```bat
   npm install
   pip install -r backend\requirements.txt
   ```

   Using a virtual environment is recommended:

   ```bat
   python -m venv .venv
   .venv\Scripts\python.exe -m pip install -r backend\requirements.txt
   ```

2. One-click launch:

   ```bat
   start.bat
   ```

   This script cleans up old processes, releases ports, and launches the Agent (8767), Dony App API (8769), and Electron frontend (5173) in order.

   You can also use the interactive launch script `start.ps1` to enter the model API address, model name, and API key before starting.

3. Hotkeys:

   | Action | Hotkey |
   | --- | --- |
   | Dony typing mode | `Alt+Space` |
   | Dony voice mode | `Alt+D` |
   | Smart Vision | `Alt+V` |
   | Writing Assistant | `double-press Ctrl` after selecting text |

## Sub-apps (WinUI3, source state)

> The installed version already bundles prebuilt sub-apps (`SelfContained`); no `dotnet build` needed. The following only applies to running from source.

Each sub-app is a self-contained, unpackaged WinUI3 app that automatically runs `dotnet build` on first launch:

```bat
run-settings-app.bat        STUDIO Settings
run-dony-app.bat            Dony chat
run-playground-app.bat      Image Studio
run-photo-editor.bat        Photo Editor
run-onboarding.bat          First-run onboarding (add --step N to start from page N)
```

## Configuration

- `.appx_config.json` (repo root): model API address, API key, model names (main / vision / image / edit models), MCP services, Writing Assistant & Notification Intelligence toggles, etc.
- `%APPDATA%\Dony\settings.json`: Dony voice (TTS) and other runtime settings.
- Backend service ports:

  | Port | Service |
  | --- | --- |
  | 5173 | Vite frontend |
  | 8766 | Voice service |
  | 8767 | Dony Agent |
  | 8768 | Smart Vision bridge |
  | 8769 | Dony App API (history / voice / files) |
  | 8770 | Notification service |
  | 8771 | Office add-in local bridge |
  | 8772 | Photo Editor inference service |

## Browser Extension & Office Add-ins

- Edge extension: `extension/`, provides a Smart Vision floating panel inside the browser and organizes tabs, favorites, and bookmarks.
- Office add-in: `office/`, provides Writing Assistant and Image Studio for Word, Excel, and PowerPoint.

Both can be installed by clicking in "STUDIO Settings → General", or run directly:

```bat
powershell -ExecutionPolicy Bypass -File scripts\install-edge-extension.ps1
powershell -ExecutionPolicy Bypass -File scripts\install-office-addin.ps1
```

## Icons

### App icons

<p>
  <img src="assets/icons/intelligentSTUDIO.png" width="64" alt="intelligentSTUDIO">
  <img src="assets/icons/Dony.png" width="64" alt="Dony">
  <img src="assets/icons/视觉智能.png" width="64" alt="Smart Vision">
  <img src="assets/icons/书写辅助.png" width="64" alt="Writing Assistant">
  <img src="assets/icons/图乐园.png" width="64" alt="Image Studio">
  <img src="assets/icons/照片智能编辑器.png" width="64" alt="Photo Editor">
</p>

| Icon | Name | Used for |
| :---: | --- | --- |
| <img src="assets/icons/intelligentSTUDIO.png" width="32"> | intelligentSTUDIO | Main app, STUDIO Settings, Notification Intelligence |
| <img src="assets/icons/Dony.png" width="32"> | Dony | Dony chat |
| <img src="assets/icons/视觉智能.png" width="32"> | Smart Vision | Visual selection, Edge extension |
| <img src="assets/icons/书写辅助.png" width="32"> | Writing Assistant | Writing Assistant, Office add-in |
| <img src="assets/icons/图乐园.png" width="32"> | Image Studio | Image Studio |
| <img src="assets/icons/照片智能编辑器.png" width="32"> | Photo Editor | Photo Editor |

### Result card icons

Dony result cards use 24×24 line icons (stroke 1.7, rounded caps, `currentColor`), 28 in total:

| Category | Icons |
| --- | --- |
| Documents | `file` file · `folder` folder · `link` link |
| Communication | `mail` mail · `message` message |
| System | `cpu` CPU · `wifi` WiFi · `bluetooth` Bluetooth · `volume` volume · `sun` brightness · `alarm` alarm · `timer` timer · `calendar` calendar · `rocket` startup · `usb` device · `clipboard` clipboard · `window` window |
| Weather | `cloud-sun` partly cloudy · `cloud` overcast · `rain` rain · `snow` snow · `thunder` thunder · `fog` fog · `wind` wind · `moon` night |
| Others | `sparkle` intelligence · `trash` delete · `keyboard` keyboard · `globe` network |

## License

This project is licensed under the **GNU General Public License v3.0**; see [LICENSE](LICENSE) for the full text.

> Before distributing, please replace the copyright attribution in each source file header and in the distribution notes with the actual author or organization name.

## Developers

- Software developer: **方块AAA** (Bilibili UP: **方x盒**, GitHub: **FangkuaiAAA**), completed by an individual and AI.
- The "Photo Reconstruct" feature in the Photo Editor is modified from GitHub user **henjicc**'s [Photo-Reframing](https://github.com/henjicc/Photo-Reframing) project (Bilibili UP: **痕继痕迹**).

## Disclaimer

intelligentSTUDIO is an independent project and is not affiliated with, associated with, authorized by, endorsed by, or in any way officially connected with Apple Inc. Any Apple product or feature names mentioned in this document are used solely for descriptive reference and remain the trademarks of their respective owners.
