# Flock Windows Port - Design Spec

**Date:** 2026-04-09
**Motivation:** User requests on GitHub and Product Hunt
**Approach:** Rust + Tauri v2 (lightweight native wrapper with web UI)
**Scope:** Core multiplexer only (V1)
**Repo:** Divagation/flock-windows

## V1 Scope

What's in:
- Terminal multiplexing (multiple panes, split/tile layout)
- Claude Code integration (spawn claude CLI, parse stream-JSON output)
- Shell sessions alongside Claude panes
- Tab support
- Basic theming (light theme default, match Flock's aesthetic)
- Status bar (active state indicator per pane)
- Global hotkey (Ctrl+` to summon)
- System tray

What's out (future):
- Agent mode / task queue
- Wren compression
- Usage tracking / token costs
- Command palette
- Session restore
- Memory store
- Multiple theme options

## Architecture

```
Tauri Window (native shell)
  ├── Web UI (HTML/CSS/TypeScript)
  │   ├── xterm.js terminal views (one per pane)
  │   ├── Pane grid layout (CSS Grid)
  │   ├── Tab bar
  │   └── Status bar (pane state)
  │
  └── Rust Backend (via Tauri IPC)
      ├── ConPTY process spawning (windows-rs)
      ├── Claude stream-JSON parser
      ├── Pane/session state management
      └── Global hotkey (tauri-plugin-global-shortcut)
```

### Frontend (TypeScript + HTML/CSS)

- **xterm.js** for terminal rendering (same lib VS Code uses)
- **xterm-addon-fit** for auto-sizing terminals to pane dimensions
- CSS Grid for pane layout: 1 pane fills, 2 splits vertical, 3+ tiles
- Thin tab bar at top, status bar at bottom
- Light theme default (per Brandon's preference)

### Backend (Rust)

- **ConPTY** via `windows-rs` crate for pseudo-terminal on Windows
- Each pane gets its own ConPTY + child process (claude or shell)
- **Stream-JSON parser:** line-delimited JSON from `claude --output-format stream-json`
- Detect pane state from Claude output: thinking, writing, tool-use, waiting, error
- Bidirectional byte streaming over Tauri IPC (backend PTY <-> frontend xterm.js)
- State held in-memory with serde structs

### IPC Protocol

Frontend <-> Backend communication via Tauri commands:

- `create_pane(type: "claude" | "shell")` -> pane_id
- `close_pane(pane_id)`
- `resize_pane(pane_id, cols, rows)`
- `write_to_pane(pane_id, data: bytes)` -- user input
- `pane_output` event -- PTY output streamed to frontend
- `pane_state_changed` event -- claude state updates

### Key Dependencies

**Rust:**
- `tauri` v2
- `tauri-plugin-global-shortcut`
- `windows-rs` (ConPTY APIs)
- `serde` / `serde_json`
- `tokio` (async runtime)

**Frontend:**
- `xterm.js` + `xterm-addon-fit`
- TypeScript
- Vanilla CSS (no framework)

## Pane Layout

Follows macOS Flock's grid logic:
- 1 pane: fills window
- 2 panes: vertical split (side by side)
- 3 panes: one left, two stacked right
- 4 panes: 2x2 grid
- 5+ panes: auto-grid

## Keyboard Shortcuts

- `Ctrl+`` -- global summon (system-wide)
- `Ctrl+T` -- new Claude pane
- `Ctrl+Shift+T` -- new shell pane
- `Ctrl+W` -- close active pane
- `Ctrl+Tab` / `Ctrl+Shift+Tab` -- cycle panes
- `Ctrl+1-9` -- jump to pane by index

## Distribution

- Single `.msi` or `.exe` installer
- Tauri bundles via `tauri build`
- GitHub Releases (same pattern as macOS Flock)
- No code signing initially (can add later with Windows cert)
