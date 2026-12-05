<div align="right">

[中文](./README.md) | **English**

</div>

<h1 align="center">aidb-locator</h1>

<p align="center">
  <strong>Android UI Inspection & Live Editing without Android Studio — Web Inspector · MCP Server · CLI</strong>
</p>

<p align="center">
  <a href="https://github.com/chdendi/aidb-locator/actions/workflows/ci.yml">
    <img src="https://github.com/chdendi/aidb-locator/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/MCP-Compatible-6E56CF?style=flat" alt="MCP Compatible">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache-2.0">
  </a>
</p>

<p align="center">
  Built on ByteDance's <a href="https://github.com/bytedance/CodeLocator">CodeLocator</a> protocol: inspect and live-edit Android Views in your browser with Figma-style spacing rulers, and give AI coding agents native Android UI primitives over MCP.
</p>

---

![aidb-ui screenshot](docs/img/aidb-ui-screenshot.png)

<!-- 📸 Optional interactive GIF (click-to-inspect → Figma spacing ruler → live edit → undo):
![aidb-ui interactive demo](docs/img/aidb-ui-demo.gif)
-->

## Why aidb-locator?

- **For engineers**: Skip heavy Android Studio Layout Inspector sessions — run `aidb-ui` to inspect View trees, hit-test through transparent overlays, measure distances like Figma, live-edit properties, and undo with one click.
- **For AI agents**: Expose 10 structured MCP tools so Claude Code / Cursor can inspect View hierarchies, simulate taps, apply live property tweaks, capture single-View PNGs, and verify changes directly on device.
- **Clean engineering**: One protocol core (`adb → protocol → models → commands`) drives the Web UI, MCP Server, and CLI, with `shlex.quote`-escaped ADB commands, automatic temp-file cleanup, and QEMU emulator screencap timeout fallback.

---

## Quick Start

### 1. Install (Prerequisites: `adb` on PATH; target debug build integrates the CodeLocator SDK)

```bash
pip install git+https://github.com/chdendi/aidb-locator.git
```

### 2. Three Interfaces

| Interface | Command | Best For |
|-----------|---------|----------|
| **Web UI (Recommended)** | `aidb-ui` | Interactive inspection, Figma spacing measurements, WYSIWYG property edits, standalone HTML snapshot export |
| **MCP Server** | `aidb serve` | Wiring Android UI debugging directly into Claude Code / Cursor |
| **CLI** | `aidb layout` / `aidb edit` | Terminal scripting, automation, and fast lookups |

---

## Web UI Highlights

```bash
aidb-ui                  # Auto-pick a free port and open the browser
aidb-ui --port 8888      # Custom port
aidb-ui --no-browser     # Server only
aidb-ui --host 0.0.0.0   # Share on LAN (prints a security warning)
```

- **Resizable 3-pane layout**: View tree + live screenshot canvas + property editor. Click anywhere on the screenshot to locate the underlying View (skipping transparent overlay containers); hover for red outlines and **Figma-style selected ↔ hover distance measurements**; inspect padding (green) and margin (yellow) overlays with pinch-to-zoom.
- **WYSIWYG live editing & undo**: Edit text, padding, margin, alpha, colors (picker + ARGB hex), text size, visibility, layout params, translation, and scale; auto-refreshes while preserving selection by `mem_addr`.
- **AI-ready export**: One-click **Copy element** (hierarchy chain + Activity/Fragments + attributes in Markdown), **Copy changes** (before → after diff), standalone HTML snapshots, and single-View PNG captures.

---

## MCP Server

Register in Claude Code / Cursor:

```json
{
  "mcpServers": {
    "aidb-locator": {
      "command": "aidb",
      "args": ["serve"]
    }
  }
}
```

**Example Agent loop**:

> Prompt: *"Check the primary CTA button's padding on the current detail screen, temporarily bump horizontal padding to 24dp, and show me a capture of that View."*
>
> Agent invokes: `aidb_grab_layout` → `aidb_edit_view(edit_type="P", value="24,12,24,12")` → `aidb_capture_view` (returns rendered PNG for verification).

| MCP Tool | CLI Equivalent | Capability |
|----------|----------------|------------|
| `aidb_grab_layout` | `aidb layout` | Full View hierarchy + Activity / Fragment / Schemas |
| `aidb_edit_view` | `aidb edit` | Live-edit View properties |
| `aidb_get_touch_view` | `aidb touch` | Locate View at `(x, y)` coordinates |
| `aidb_mock_touch` | `aidb click` | Simulate tap at coordinates |
| `aidb_send_schema` | `aidb schema` | Navigate via deep link schema |
| `aidb_list_files` | `aidb files` | Browse app sandbox files |
| `aidb_operate_file` | `aidb file-op` | Copy, move, or delete app files |
| `aidb_capture_view` | `aidb capture` | Capture a single View as PNG |
| `aidb_get_view_data` | `aidb view-data` | Read View-bound data |
| `aidb_set_view_data` | `aidb view-data --set` | Write View-bound data |

---

## Architecture

```mermaid
flowchart LR
    subgraph Interfaces["Thin Adapters"]
        UI["Web UI<br/>FastAPI + Canvas<br/>(ui/server.py)"]
        MCP["MCP Server<br/>Claude Code / Cursor<br/>(mcp_server.py)"]
        CLI["Click CLI<br/>Terminal & Scripts<br/>(cli.py)"]
    end

    subgraph Core["Protocol & Command Core"]
        CMD["CodeLocator API<br/>10 Capabilities<br/>(commands.py)"]
        PROTO["Protocol Codec<br/>Base64 / Zlib / JSON<br/>(protocol.py + models.py)"]
        ADB["AdbClient<br/>shlex.quote Escaping<br/>+ QEMU Screencap Fallback<br/>(adb.py)"]
    end

    DEV["Android Device / Emulator<br/>CodeLocator SDK (Broadcast)"]

    UI --> CMD
    MCP --> CMD
    CLI --> CMD
    CMD --> PROTO --> ADB --> DEV
```

---

<details>
<summary><strong>CLI Commands & EditType Reference</strong></summary>

```bash
aidb devices                          # List connected devices
aidb layout [--json]                  # View tree + Activity/Fragment info
aidb touch 540 500                    # Find View at coordinates
aidb click 540 500                    # Simulate tap
aidb edit <view_addr> T "Hello"       # Edit View text
aidb edit <view_addr> P "16,8,16,8"   # Edit padding
aidb schema "myapp://home"            # Send deep link
aidb files                            # Browse app files
aidb capture <view_addr> -o shot.png  # Screenshot a single View
aidb view-data <view_addr>            # Get View-bound data
```

| Code | Property | Example |
|------|----------|---------|
| `T` | Text | `aidb edit <addr> T "Hello"` |
| `P` | Padding | `aidb edit <addr> P "16,8,16,8"` |
| `M` | Margin | `aidb edit <addr> M "0,16,0,16"` |
| `A` | Alpha | `aidb edit <addr> A "0.5"` |
| `B` | Background color | `aidb edit <addr> B "#FF0000"` |
| `TC` | Text color | `aidb edit <addr> TC "#333333"` |
| `TS` | Text size | `aidb edit <addr> TS "16"` |
| `VF` | Visibility | `aidb edit <addr> VF "V/I/G"` |
| `LP` | Width / Height | `aidb edit <addr> LP "200,100"` |
| `TXY` | Translation | `aidb edit <addr> TXY "10,20"` |
| `SCXY` | Scale | `aidb edit <addr> SCXY "1.5,1.5"` |

</details>

## Development

```bash
git clone https://github.com/chdendi/aidb-locator.git
cd aidb-locator
pip install -e ".[dev]"

pytest
node --test tests/ui/test_findViewAt.mjs
```

## License

Apache 2.0 — see [LICENSE](./LICENSE).

Independent CLI / MCP / Web UI client for the [CodeLocator](https://github.com/bytedance/CodeLocator) protocol developed by ByteDance.
