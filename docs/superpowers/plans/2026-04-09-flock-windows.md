# Flock Windows Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Windows version of Flock -- a terminal multiplexer for Claude Code -- using Rust + Tauri v2 with xterm.js terminals.

**Architecture:** Tauri v2 app with a Rust backend handling ConPTY process spawning and Claude stream-JSON parsing, communicating over Tauri IPC to a TypeScript/xterm.js frontend that renders terminal panes in a CSS Grid layout.

**Tech Stack:** Rust, Tauri v2, TypeScript, xterm.js, ConPTY (windows-rs), tokio

---

## File Structure

```
flock-windows/
├── Cargo.toml
├── tauri.conf.json
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   ├── capabilities/
│   │   └── default.json
│   ├── src/
│   │   ├── main.rs              -- Tauri entry point, command registration
│   │   ├── pty.rs               -- ConPTY spawning and I/O
│   │   ├── pane.rs              -- Pane state management
│   │   ├── stream_json.rs       -- Claude stream-JSON parser
│   │   ├── claude_state.rs      -- Agent state detection from output
│   │   └── tray.rs              -- System tray setup
│   └── build.rs
├── src/
│   ├── index.html               -- Single page shell
│   ├── main.ts                  -- App bootstrap, Tauri IPC binding
│   ├── pane-manager.ts          -- Pane creation, focus, layout calc
│   ├── terminal-pane.ts         -- xterm.js wrapper per pane
│   ├── grid-layout.ts           -- CSS Grid layout algorithm
│   ├── tab-bar.ts               -- Tab bar component
│   ├── status-bar.ts            -- Status bar component
│   ├── theme.ts                 -- Color/spacing tokens
│   └── styles.css               -- Global styles
├── package.json
└── tsconfig.json
```

---

### Task 1: Scaffold Tauri v2 project

**Files:**
- Create: `flock-windows/Cargo.toml`
- Create: `flock-windows/src-tauri/Cargo.toml`
- Create: `flock-windows/src-tauri/tauri.conf.json`
- Create: `flock-windows/src-tauri/capabilities/default.json`
- Create: `flock-windows/src-tauri/src/main.rs`
- Create: `flock-windows/src/index.html`
- Create: `flock-windows/src/main.ts`
- Create: `flock-windows/src/styles.css`
- Create: `flock-windows/package.json`
- Create: `flock-windows/tsconfig.json`

- [ ] **Step 1: Create the repo directory**

```bash
mkdir -p ~/Projects/flock-windows
cd ~/Projects/flock-windows
git init
```

- [ ] **Step 2: Install Tauri CLI and scaffold**

```bash
cd ~/Projects/flock-windows
npm init -y
npm install -D @tauri-apps/cli@^2
npx tauri init
```

When prompted:
- App name: `Flock`
- Window title: `Flock`
- Frontend dev URL: `http://localhost:1420`
- Frontend dist: `../src`

- [ ] **Step 3: Add Rust dependencies to src-tauri/Cargo.toml**

Add these dependencies under `[dependencies]`:

```toml
[dependencies]
tauri = { version = "2", features = ["tray-icon"] }
tauri-plugin-global-shortcut = "2"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["full"] }
windows = { version = "0.58", features = [
    "Win32_System_Console",
    "Win32_Foundation",
    "Win32_Security",
    "Win32_System_Threading",
    "Win32_Storage_FileSystem",
    "Win32_System_Pipes",
] }
```

- [ ] **Step 4: Add frontend dependencies**

```bash
cd ~/Projects/flock-windows
npm install xterm @xterm/addon-fit
npm install -D typescript
```

- [ ] **Step 5: Write the minimal Tauri entry point**

Write `src-tauri/src/main.rs`:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

- [ ] **Step 6: Write minimal frontend**

Write `src/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Flock</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div id="tab-bar"></div>
  <div id="pane-grid"></div>
  <div id="status-bar"></div>
  <script type="module" src="main.ts"></script>
</body>
</html>
```

Write `src/styles.css`:

```css
* { margin: 0; padding: 0; box-sizing: border-box; }

html, body {
  height: 100%;
  overflow: hidden;
  font-family: system-ui, -apple-system, sans-serif;
  background: #f5f5f5;
  color: #1a1a1a;
}

#tab-bar {
  height: 36px;
  display: flex;
  align-items: center;
  background: #e8e8e8;
  border-bottom: 1px solid #d0d0d0;
  padding: 0 8px;
  gap: 4px;
  -webkit-app-region: drag;
}

#pane-grid {
  flex: 1;
  display: grid;
  gap: 4px;
  padding: 4px;
  height: calc(100vh - 36px - 28px);
}

#status-bar {
  height: 28px;
  display: flex;
  align-items: center;
  background: #e8e8e8;
  border-top: 1px solid #d0d0d0;
  padding: 0 12px;
  font-size: 12px;
  color: #666;
}

body {
  display: flex;
  flex-direction: column;
  height: 100vh;
}
```

Write `src/main.ts`:

```typescript
console.log("Flock Windows starting");
```

- [ ] **Step 7: Configure Tauri window**

Update `src-tauri/tauri.conf.json` to set window properties:

```json
{
  "$schema": "https://raw.githubusercontent.com/nicedoc/schemas/main/tauri-conf2.schema.json",
  "productName": "Flock",
  "version": "0.1.0",
  "identifier": "com.baahaus.flock",
  "build": {
    "frontendDist": "../src"
  },
  "app": {
    "windows": [
      {
        "title": "Flock",
        "width": 1200,
        "height": 800,
        "minWidth": 600,
        "minHeight": 400,
        "decorations": true
      }
    ],
    "security": {
      "csp": null
    }
  },
  "bundle": {
    "active": true,
    "targets": ["msi", "nsis"],
    "icon": ["icons/icon.ico"]
  }
}
```

- [ ] **Step 8: Verify it builds**

```bash
cd ~/Projects/flock-windows
npx tauri build --debug 2>&1 | tail -5
```

Expected: Build succeeds and produces a debug binary.

- [ ] **Step 9: Commit**

```bash
cd ~/Projects/flock-windows
git add -A
git commit -m "scaffold: Tauri v2 project with Rust backend and xterm.js frontend"
```

---

### Task 2: ConPTY process spawning

**Files:**
- Create: `src-tauri/src/pty.rs`
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Write a test for PTY spawning**

Create `src-tauri/src/pty.rs` with a test that spawns a process and reads output:

```rust
use std::io::{Read, Write};
use std::os::windows::io::FromRawHandle;
use std::ptr;
use windows::Win32::Foundation::{CloseHandle, HANDLE, BOOL};
use windows::Win32::System::Console::{
    CreatePseudoConsole, ResizePseudoConsole, ClosePseudoConsole,
    HPCON, COORD,
};
use windows::Win32::System::Pipes::CreatePipe;
use windows::Win32::System::Threading::{
    InitializeProcThreadAttributeList, UpdateProcThreadAttribute,
    CreateProcessW, PROCESS_INFORMATION, STARTUPINFOEXW,
    EXTENDED_STARTUPINFO_PRESENT, DeleteProcThreadAttributeList,
    TerminateProcess, WaitForSingleObject,
};
use windows::Win32::Security::SECURITY_ATTRIBUTES;

pub struct Pty {
    pub hpc: HPCON,
    pub input: std::fs::File,   // write here to send input to process
    pub output: std::fs::File,  // read here to get process output
    pub process: PROCESS_INFORMATION,
    pub cols: u16,
    pub rows: u16,
}

impl Pty {
    pub fn spawn(command: &str, args: &[&str], cols: u16, rows: u16) -> Result<Self, String> {
        unsafe {
            // Create pipes for PTY I/O
            let mut pty_input_read = HANDLE::default();
            let mut pty_input_write = HANDLE::default();
            let mut pty_output_read = HANDLE::default();
            let mut pty_output_write = HANDLE::default();

            CreatePipe(&mut pty_input_read, &mut pty_input_write, None, 0)
                .map_err(|e| format!("CreatePipe input: {e}"))?;
            CreatePipe(&mut pty_output_read, &mut pty_output_write, None, 0)
                .map_err(|e| format!("CreatePipe output: {e}"))?;

            // Create pseudo console
            let size = COORD { X: cols as i16, Y: rows as i16 };
            let hpc = CreatePseudoConsole(size, pty_input_read, pty_output_write, 0)
                .map_err(|e| format!("CreatePseudoConsole: {e}"))?;

            // Close the handles that the PTY now owns
            let _ = CloseHandle(pty_input_read);
            let _ = CloseHandle(pty_output_write);

            // Set up startup info with pseudo console
            let mut attr_size: usize = 0;
            let _ = InitializeProcThreadAttributeList(
                None, 1, 0, &mut attr_size,
            );

            let mut attr_list_buf = vec![0u8; attr_size];
            let attr_list = attr_list_buf.as_mut_ptr() as *mut _;

            InitializeProcThreadAttributeList(
                Some(attr_list), 1, 0, &mut attr_size,
            ).map_err(|e| format!("InitializeProcThreadAttributeList: {e}"))?;

            // PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE = 0x00020016
            UpdateProcThreadAttribute(
                attr_list,
                0,
                0x00020016, // PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE
                Some(hpc.0 as *const std::ffi::c_void),
                std::mem::size_of::<HPCON>(),
                None,
                None,
            ).map_err(|e| format!("UpdateProcThreadAttribute: {e}"))?;

            let mut si = STARTUPINFOEXW::default();
            si.StartupInfo.cb = std::mem::size_of::<STARTUPINFOEXW>() as u32;
            si.lpAttributeList = attr_list;

            let mut pi = PROCESS_INFORMATION::default();

            // Build command line
            let cmd_line = if args.is_empty() {
                command.to_string()
            } else {
                format!("{} {}", command, args.join(" "))
            };
            let mut cmd_wide: Vec<u16> = cmd_line.encode_utf16().chain(std::iter::once(0)).collect();

            CreateProcessW(
                None,
                windows::core::PWSTR(cmd_wide.as_mut_ptr()),
                None,
                None,
                false,
                EXTENDED_STARTUPINFO_PRESENT,
                None,
                None,
                &si.StartupInfo,
                &mut pi,
            ).map_err(|e| format!("CreateProcessW: {e}"))?;

            DeleteProcThreadAttributeList(attr_list);

            let input = std::fs::File::from_raw_handle(pty_input_write.0 as *mut _);
            let output = std::fs::File::from_raw_handle(pty_output_read.0 as *mut _);

            Ok(Pty { hpc, input, output, process: pi, cols, rows })
        }
    }

    pub fn resize(&self, cols: u16, rows: u16) -> Result<(), String> {
        unsafe {
            let size = COORD { X: cols as i16, Y: rows as i16 };
            ResizePseudoConsole(self.hpc, size)
                .map_err(|e| format!("ResizePseudoConsole: {e}"))
        }
    }

    pub fn write_input(&mut self, data: &[u8]) -> Result<(), String> {
        self.input.write_all(data).map_err(|e| format!("write: {e}"))
    }

    pub fn kill(&mut self) {
        unsafe {
            let _ = TerminateProcess(self.process.hProcess, 1);
            let _ = CloseHandle(self.process.hProcess);
            let _ = CloseHandle(self.process.hThread);
            ClosePseudoConsole(self.hpc);
        }
    }
}

impl Drop for Pty {
    fn drop(&mut self) {
        self.kill();
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_spawn_cmd() {
        let pty = Pty::spawn("cmd.exe", &["/c", "echo", "hello"], 80, 24);
        assert!(pty.is_ok(), "Failed to spawn: {:?}", pty.err());
        let mut pty = pty.unwrap();

        let mut buf = [0u8; 1024];
        let n = pty.output.read(&mut buf).unwrap();
        let output = String::from_utf8_lossy(&buf[..n]);
        assert!(output.contains("hello"), "Expected 'hello' in output, got: {output}");
    }
}
```

- [ ] **Step 2: Run the test**

```bash
cd ~/Projects/flock-windows/src-tauri
cargo test test_spawn_cmd -- --nocapture
```

Expected: PASS -- spawns cmd.exe, reads "hello" from output.

- [ ] **Step 3: Register the module in main.rs**

Update `src-tauri/src/main.rs`:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod pty;

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

- [ ] **Step 4: Commit**

```bash
cd ~/Projects/flock-windows
git add src-tauri/src/pty.rs src-tauri/src/main.rs
git commit -m "feat: ConPTY process spawning with read/write/resize/kill"
```

---

### Task 3: Stream JSON parser

**Files:**
- Create: `src-tauri/src/stream_json.rs`
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Write tests for the parser**

Create `src-tauri/src/stream_json.rs`:

```rust
use serde_json::Value;

#[derive(Debug, Clone, PartialEq)]
pub enum StreamEvent {
    Init { session_id: String, model: String },
    Thinking(String),
    Text(String),
    ToolUse { name: String, input: String },
    ToolResult(String),
    Result { is_error: bool, text: Option<String>, cost_usd: Option<f64> },
}

pub struct StreamJsonParser {
    buffer: String,
    max_buffer: usize,
}

impl StreamJsonParser {
    pub fn new() -> Self {
        StreamJsonParser {
            buffer: String::new(),
            max_buffer: 10 * 1024 * 1024, // 10 MB
        }
    }

    pub fn feed(&mut self, data: &str) -> Vec<StreamEvent> {
        self.buffer.push_str(data);

        if self.buffer.len() > self.max_buffer {
            self.buffer.clear();
            return vec![];
        }

        let mut events = vec![];
        while let Some(newline_pos) = self.buffer.find('\n') {
            let line: String = self.buffer.drain(..=newline_pos).collect();
            let line = line.trim();
            if line.is_empty() {
                continue;
            }
            if let Ok(json) = serde_json::from_str::<Value>(line) {
                if let Some(event) = Self::parse_event(&json) {
                    events.push(event);
                }
            }
        }
        events
    }

    fn parse_event(json: &Value) -> Option<StreamEvent> {
        let event_type = json.get("type")?.as_str()?;

        match event_type {
            "system" => {
                let subtype = json.get("subtype")?.as_str()?;
                if subtype == "init" {
                    let session_id = json.get("session_id")?.as_str()?.to_string();
                    let model = json.get("model").and_then(|m| m.as_str())
                        .unwrap_or("unknown").to_string();
                    return Some(StreamEvent::Init { session_id, model });
                }
                None
            }
            "assistant" => {
                let content = json.get("message")?.get("content")?.as_array()?;
                let mut events = vec![];
                for block in content {
                    let block_type = block.get("type")?.as_str()?;
                    match block_type {
                        "text" => {
                            let text = block.get("text")?.as_str()?.to_string();
                            events.push(StreamEvent::Text(text));
                        }
                        "thinking" => {
                            let text = block.get("thinking")?.as_str()?.to_string();
                            events.push(StreamEvent::Thinking(text));
                        }
                        "tool_use" => {
                            let name = block.get("name")?.as_str()?.to_string();
                            let input = block.get("input")
                                .map(|v| v.to_string())
                                .unwrap_or_default();
                            events.push(StreamEvent::ToolUse { name, input });
                        }
                        "tool_result" => {
                            let content_str = block.get("content")
                                .and_then(|c| c.as_str())
                                .unwrap_or("")
                                .to_string();
                            events.push(StreamEvent::ToolResult(content_str));
                        }
                        _ => {}
                    }
                }
                // Return first event only -- feed() collects them all
                events.into_iter().next()
            }
            "result" => {
                let is_error = json.get("is_error").and_then(|v| v.as_bool()).unwrap_or(false);
                let text = json.get("result").and_then(|v| v.as_str()).map(String::from);
                let cost_usd = json.get("cost_usd").and_then(|v| v.as_f64());
                Some(StreamEvent::Result { is_error, text, cost_usd })
            }
            _ => None,
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_init() {
        let mut parser = StreamJsonParser::new();
        let events = parser.feed(
            r#"{"type":"system","subtype":"init","session_id":"abc123","model":"claude-sonnet-4-20250514"}"#.to_owned().as_str()
        );
        // No newline yet, should buffer
        assert!(events.is_empty());

        // Now feed newline
        let events = parser.feed("\n");
        assert_eq!(events.len(), 1);
        match &events[0] {
            StreamEvent::Init { session_id, model } => {
                assert_eq!(session_id, "abc123");
                assert_eq!(model, "claude-sonnet-4-20250514");
            }
            other => panic!("Expected Init, got {other:?}"),
        }
    }

    #[test]
    fn test_parse_text() {
        let mut parser = StreamJsonParser::new();
        let line = r#"{"type":"assistant","message":{"content":[{"type":"text","text":"Hello world"}]}}"#;
        let events = parser.feed(&format!("{line}\n"));
        assert_eq!(events.len(), 1);
        assert_eq!(events[0], StreamEvent::Text("Hello world".into()));
    }

    #[test]
    fn test_parse_tool_use() {
        let mut parser = StreamJsonParser::new();
        let line = r#"{"type":"assistant","message":{"content":[{"type":"tool_use","name":"Bash","input":{"command":"ls"}}]}}"#;
        let events = parser.feed(&format!("{line}\n"));
        assert_eq!(events.len(), 1);
        match &events[0] {
            StreamEvent::ToolUse { name, input } => {
                assert_eq!(name, "Bash");
                assert!(input.contains("ls"));
            }
            other => panic!("Expected ToolUse, got {other:?}"),
        }
    }

    #[test]
    fn test_parse_result() {
        let mut parser = StreamJsonParser::new();
        let line = r#"{"type":"result","is_error":false,"result":"Done","cost_usd":0.05}"#;
        let events = parser.feed(&format!("{line}\n"));
        assert_eq!(events.len(), 1);
        match &events[0] {
            StreamEvent::Result { is_error, text, cost_usd } => {
                assert!(!is_error);
                assert_eq!(text.as_deref(), Some("Done"));
                assert_eq!(*cost_usd, Some(0.05));
            }
            other => panic!("Expected Result, got {other:?}"),
        }
    }

    #[test]
    fn test_multiple_lines() {
        let mut parser = StreamJsonParser::new();
        let data = concat!(
            r#"{"type":"system","subtype":"init","session_id":"s1","model":"opus"}"#, "\n",
            r#"{"type":"assistant","message":{"content":[{"type":"text","text":"hi"}]}}"#, "\n",
        );
        let events = parser.feed(data);
        assert_eq!(events.len(), 2);
    }

    #[test]
    fn test_buffer_overflow_resets() {
        let mut parser = StreamJsonParser {
            buffer: String::new(),
            max_buffer: 100,
        };
        let events = parser.feed(&"x".repeat(200));
        assert!(events.is_empty());
        assert!(parser.buffer.is_empty());
    }
}
```

- [ ] **Step 2: Run tests**

```bash
cd ~/Projects/flock-windows/src-tauri
cargo test stream_json -- --nocapture
```

Expected: All 5 tests pass.

- [ ] **Step 3: Register module in main.rs**

Add `mod stream_json;` to `src-tauri/src/main.rs`:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod pty;
mod stream_json;

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

- [ ] **Step 4: Commit**

```bash
cd ~/Projects/flock-windows
git add src-tauri/src/stream_json.rs src-tauri/src/main.rs
git commit -m "feat: stream-JSON parser for Claude CLI output"
```

---

### Task 4: Claude state detection

**Files:**
- Create: `src-tauri/src/claude_state.rs`
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Write state detection with tests**

Create `src-tauri/src/claude_state.rs`:

```rust
use std::time::{Duration, Instant};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum AgentState {
    Idle,
    Thinking,
    Reading,
    Running,
    Writing,
    Error,
    Waiting,
}

impl AgentState {
    fn priority(self) -> u8 {
        match self {
            AgentState::Idle => 0,
            AgentState::Thinking => 1,
            AgentState::Reading => 2,
            AgentState::Running => 3,
            AgentState::Writing => 4,
            AgentState::Error => 5,
            AgentState::Waiting => 6,
        }
    }

    pub fn label(self) -> &'static str {
        match self {
            AgentState::Idle => "Idle",
            AgentState::Thinking => "Thinking",
            AgentState::Reading => "Reading",
            AgentState::Running => "Running",
            AgentState::Writing => "Writing",
            AgentState::Error => "Error",
            AgentState::Waiting => "Waiting for input",
        }
    }
}

/// ANSI escape regex pattern for stripping
const ANSI_PATTERN: &str = r"\x1B(?:\[[0-9;?]*[A-Za-z]|\][^\x07]*\x07|\([A-Z]|[>=<])";

pub struct ClaudeStateDetector {
    current_state: AgentState,
    last_activity: Instant,
    idle_timeout: Duration,
    ansi_regex: regex::Regex,
}

impl ClaudeStateDetector {
    pub fn new() -> Self {
        ClaudeStateDetector {
            current_state: AgentState::Idle,
            last_activity: Instant::now(),
            idle_timeout: Duration::from_secs(4),
            ansi_regex: regex::Regex::new(ANSI_PATTERN).unwrap(),
        }
    }

    pub fn state(&self) -> AgentState {
        if self.current_state != AgentState::Idle
            && self.last_activity.elapsed() > self.idle_timeout
        {
            return AgentState::Idle;
        }
        self.current_state
    }

    pub fn feed(&mut self, raw: &str) -> AgentState {
        let text = self.ansi_regex.replace_all(raw, "");
        let detected = Self::detect_state(&text);

        if detected != AgentState::Idle {
            self.last_activity = Instant::now();
        }

        // Only upgrade state by priority, or accept idle
        if detected.priority() >= self.current_state.priority() || detected == AgentState::Idle {
            self.current_state = detected;
        }

        self.state()
    }

    fn detect_state(text: &str) -> AgentState {
        // Priority order: waiting > error > writing > running > reading > thinking > idle

        // Waiting
        if text.contains("wants to")
            || text.contains("Permission")
            || text.contains("(y/n)")
            || text.contains("Yes, allow")
            || text.contains("No, deny")
            || text.contains("Do you want")
        {
            return AgentState::Waiting;
        }

        // Error
        if text.contains("Error:")
            || text.contains("error:")
            || text.contains("FAILED")
            || text.contains("API error")
            || text.contains("hit your limit")
            || text.contains("Rate limit")
        {
            return AgentState::Error;
        }

        // Writing
        if text.contains("Write(")
            || text.contains("Edit(")
            || text.contains("write_file")
            || text.contains("edit_file")
            || text.contains("create_file")
            || text.contains("Writing")
            || text.contains("Wrote ")
        {
            return AgentState::Writing;
        }

        // Running
        if text.contains("Bash(")
            || text.contains("running for")
            || text.contains("Executing")
        {
            return AgentState::Running;
        }

        // Reading
        if text.contains("Reading")
            || text.contains("Searching")
            || text.contains("Searched")
            || text.contains("Queried")
            || text.contains("Grep(")
            || text.contains("Read(")
            || text.contains("glob(")
            || text.contains("finder(")
        {
            return AgentState::Reading;
        }

        // Thinking -- check for braille spinners (U+2800..U+28FF) or keywords
        let has_braille = text.chars().any(|c| ('\u{2800}'..='\u{28FF}').contains(&c));
        if has_braille
            || text.contains("Thinking")
            || text.contains("Reasoning")
            || text.contains("Thought for")
            || text.contains("Resolving")
        {
            return AgentState::Thinking;
        }

        AgentState::Idle
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_detect_thinking() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("Thinking..."), AgentState::Thinking);
    }

    #[test]
    fn test_detect_writing() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("Edit(src/main.rs)"), AgentState::Writing);
    }

    #[test]
    fn test_detect_running() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("Bash(ls -la)"), AgentState::Running);
    }

    #[test]
    fn test_detect_reading() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("Read(Cargo.toml)"), AgentState::Reading);
    }

    #[test]
    fn test_detect_waiting() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("Claude wants to run Bash"), AgentState::Waiting);
    }

    #[test]
    fn test_detect_error() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("Error: something broke"), AgentState::Error);
    }

    #[test]
    fn test_strips_ansi() {
        let mut d = ClaudeStateDetector::new();
        // ANSI colored "Thinking"
        assert_eq!(d.feed("\x1B[32mThinking\x1B[0m"), AgentState::Thinking);
    }

    #[test]
    fn test_braille_spinner() {
        let mut d = ClaudeStateDetector::new();
        assert_eq!(d.feed("\u{2840}\u{2844}"), AgentState::Thinking);
    }

    #[test]
    fn test_priority_upgrade() {
        let mut d = ClaudeStateDetector::new();
        d.feed("Reading file");
        assert_eq!(d.state(), AgentState::Reading);
        d.feed("Edit(file.rs)");
        assert_eq!(d.state(), AgentState::Writing);
    }
}
```

- [ ] **Step 2: Add regex dependency**

Add to `src-tauri/Cargo.toml` under `[dependencies]`:

```toml
regex = "1"
```

- [ ] **Step 3: Run tests**

```bash
cd ~/Projects/flock-windows/src-tauri
cargo test claude_state -- --nocapture
```

Expected: All 9 tests pass.

- [ ] **Step 4: Register module and commit**

Add `mod claude_state;` to `src-tauri/src/main.rs`:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod pty;
mod stream_json;
mod claude_state;

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

```bash
cd ~/Projects/flock-windows
git add src-tauri/src/claude_state.rs src-tauri/src/main.rs src-tauri/Cargo.toml
git commit -m "feat: Claude agent state detection with ANSI stripping"
```

---

### Task 5: Pane manager (Rust backend)

**Files:**
- Create: `src-tauri/src/pane.rs`
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Write pane state management**

Create `src-tauri/src/pane.rs`:

```rust
use crate::claude_state::{AgentState, ClaudeStateDetector};
use crate::pty::Pty;
use crate::stream_json::StreamJsonParser;
use serde::Serialize;
use std::collections::HashMap;
use std::sync::{Arc, Mutex};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize)]
#[serde(rename_all = "lowercase")]
pub enum PaneType {
    Claude,
    Shell,
}

#[derive(Debug, Clone, Serialize)]
pub struct PaneInfo {
    pub id: u32,
    pub pane_type: PaneType,
    pub state: String,
}

struct PaneInner {
    id: u32,
    pane_type: PaneType,
    pty: Pty,
    state_detector: ClaudeStateDetector,
    json_parser: StreamJsonParser,
}

pub struct PaneManager {
    panes: HashMap<u32, PaneInner>,
    next_id: u32,
    active_pane: Option<u32>,
}

impl PaneManager {
    pub fn new() -> Self {
        PaneManager {
            panes: HashMap::new(),
            next_id: 1,
            active_pane: None,
        }
    }

    pub fn create_pane(&mut self, pane_type: PaneType, cols: u16, rows: u16) -> Result<u32, String> {
        let (cmd, args): (&str, Vec<&str>) = match pane_type {
            PaneType::Claude => {
                // Find claude in PATH
                ("claude", vec!["--output-format", "stream-json", "--verbose"])
            }
            PaneType::Shell => {
                // Use default shell or cmd.exe
                let shell = std::env::var("COMSPEC").unwrap_or_else(|_| "cmd.exe".to_string());
                // Leak the string so we get a &str with the right lifetime
                // This is fine -- panes live for the app lifetime
                let shell: &str = Box::leak(shell.into_boxed_str());
                (shell, vec![])
            }
        };

        let pty = Pty::spawn(cmd, &args, cols, rows)?;
        let id = self.next_id;
        self.next_id += 1;

        self.panes.insert(id, PaneInner {
            id,
            pane_type,
            pty,
            state_detector: ClaudeStateDetector::new(),
            json_parser: StreamJsonParser::new(),
        });

        if self.active_pane.is_none() {
            self.active_pane = Some(id);
        }

        Ok(id)
    }

    pub fn close_pane(&mut self, id: u32) -> Result<(), String> {
        self.panes.remove(&id).ok_or_else(|| format!("Pane {id} not found"))?;
        if self.active_pane == Some(id) {
            self.active_pane = self.panes.keys().next().copied();
        }
        Ok(())
    }

    pub fn write_to_pane(&mut self, id: u32, data: &[u8]) -> Result<(), String> {
        let pane = self.panes.get_mut(&id).ok_or_else(|| format!("Pane {id} not found"))?;
        pane.pty.write_input(data)
    }

    pub fn resize_pane(&mut self, id: u32, cols: u16, rows: u16) -> Result<(), String> {
        let pane = self.panes.get_mut(&id).ok_or_else(|| format!("Pane {id} not found"))?;
        pane.pty.resize(cols, rows)
    }

    pub fn list_panes(&self) -> Vec<PaneInfo> {
        self.panes.values().map(|p| PaneInfo {
            id: p.id,
            pane_type: p.pane_type,
            state: p.state_detector.state().label().to_string(),
        }).collect()
    }

    pub fn pane_count(&self) -> usize {
        self.panes.len()
    }

    pub fn active_pane(&self) -> Option<u32> {
        self.active_pane
    }

    pub fn set_active_pane(&mut self, id: u32) -> Result<(), String> {
        if !self.panes.contains_key(&id) {
            return Err(format!("Pane {id} not found"));
        }
        self.active_pane = Some(id);
        Ok(())
    }
}

pub type SharedPaneManager = Arc<Mutex<PaneManager>>;

pub fn new_shared() -> SharedPaneManager {
    Arc::new(Mutex::new(PaneManager::new()))
}
```

- [ ] **Step 2: Register module**

Update `src-tauri/src/main.rs`:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod pty;
mod stream_json;
mod claude_state;
mod pane;

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

- [ ] **Step 3: Verify it compiles**

```bash
cd ~/Projects/flock-windows/src-tauri
cargo check
```

Expected: No errors.

- [ ] **Step 4: Commit**

```bash
cd ~/Projects/flock-windows
git add src-tauri/src/pane.rs src-tauri/src/main.rs
git commit -m "feat: pane manager with create/close/resize/list"
```

---

### Task 6: Tauri IPC commands

**Files:**
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Wire up Tauri commands**

Replace `src-tauri/src/main.rs` with:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod pty;
mod stream_json;
mod claude_state;
mod pane;

use pane::{PaneInfo, PaneType, SharedPaneManager};
use tauri::{AppHandle, Manager, State};
use std::io::Read;

#[tauri::command]
fn create_pane(
    pane_type: String,
    cols: u16,
    rows: u16,
    state: State<'_, SharedPaneManager>,
    app: AppHandle,
) -> Result<u32, String> {
    let pt = match pane_type.as_str() {
        "claude" => PaneType::Claude,
        "shell" => PaneType::Shell,
        _ => return Err(format!("Unknown pane type: {pane_type}")),
    };

    let id = state.lock().unwrap().create_pane(pt, cols, rows)?;

    // Spawn a thread to read PTY output and emit events
    let manager = state.inner().clone();
    let app_handle = app.clone();
    std::thread::spawn(move || {
        let mut buf = [0u8; 4096];
        loop {
            let data = {
                let mut mgr = manager.lock().unwrap();
                let pane = match mgr.panes.get_mut(&id) {
                    Some(p) => p,
                    None => break, // pane was closed
                };
                match pane.pty.output.read(&mut buf) {
                    Ok(0) => break,
                    Ok(n) => {
                        let bytes = buf[..n].to_vec();
                        // Feed state detector for Claude panes
                        if pane.pane_type == PaneType::Claude {
                            let text = String::from_utf8_lossy(&bytes);
                            let new_state = pane.state_detector.feed(&text);
                            let _ = app_handle.emit("pane-state-changed", serde_json::json!({
                                "id": id,
                                "state": new_state.label(),
                            }));
                        }
                        bytes
                    }
                    Err(_) => break,
                }
            };
            let _ = app_handle.emit("pane-output", serde_json::json!({
                "id": id,
                "data": data,
            }));
        }
    });

    Ok(id)
}

#[tauri::command]
fn close_pane(id: u32, state: State<'_, SharedPaneManager>) -> Result<(), String> {
    state.lock().unwrap().close_pane(id)
}

#[tauri::command]
fn write_to_pane(id: u32, data: Vec<u8>, state: State<'_, SharedPaneManager>) -> Result<(), String> {
    state.lock().unwrap().write_to_pane(id, &data)
}

#[tauri::command]
fn resize_pane(id: u32, cols: u16, rows: u16, state: State<'_, SharedPaneManager>) -> Result<(), String> {
    state.lock().unwrap().resize_pane(id, cols, rows)
}

#[tauri::command]
fn list_panes(state: State<'_, SharedPaneManager>) -> Vec<PaneInfo> {
    state.lock().unwrap().list_panes()
}

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .manage(pane::new_shared())
        .invoke_handler(tauri::generate_handler![
            create_pane,
            close_pane,
            write_to_pane,
            resize_pane,
            list_panes,
        ])
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

- [ ] **Step 2: Make pane fields accessible to main.rs**

The `PaneInner.panes` HashMap and inner fields need to be accessible. Update `src-tauri/src/pane.rs` -- change `panes` visibility:

```rust
pub struct PaneManager {
    pub panes: HashMap<u32, PaneInner>,
    // ... rest stays same
}

pub struct PaneInner {
    pub id: u32,
    pub pane_type: PaneType,
    pub pty: Pty,
    pub state_detector: ClaudeStateDetector,
    pub json_parser: StreamJsonParser,
}
```

- [ ] **Step 3: Verify it compiles**

```bash
cd ~/Projects/flock-windows/src-tauri
cargo check
```

Expected: No errors.

- [ ] **Step 4: Commit**

```bash
cd ~/Projects/flock-windows
git add src-tauri/src/main.rs src-tauri/src/pane.rs
git commit -m "feat: Tauri IPC commands for pane CRUD and PTY streaming"
```

---

### Task 7: Frontend -- xterm.js terminal pane

**Files:**
- Create: `src/terminal-pane.ts`
- Create: `src/theme.ts`
- Modify: `src/main.ts`

- [ ] **Step 1: Write the theme tokens**

Create `src/theme.ts`:

```typescript
export const theme = {
  bg: "#f5f5f5",
  fg: "#1a1a1a",
  tabBar: "#e8e8e8",
  border: "#d0d0d0",
  borderActive: "#0066cc",
  statusBar: "#e8e8e8",
  paneGap: 4,
  panePadding: 4,
  tabHeight: 36,
  statusHeight: 28,
  terminal: {
    background: "#ffffff",
    foreground: "#1a1a1a",
    cursor: "#1a1a1a",
    cursorAccent: "#ffffff",
    selectionBackground: "#b3d9ff",
    black: "#000000",
    red: "#c91b00",
    green: "#00c200",
    yellow: "#c7c400",
    blue: "#0225c7",
    magenta: "#c930c7",
    cyan: "#00c5c7",
    white: "#c7c7c7",
    brightBlack: "#686868",
    brightRed: "#ff6e67",
    brightGreen: "#5ffa68",
    brightYellow: "#fffc67",
    brightBlue: "#6871ff",
    brightMagenta: "#ff77ff",
    brightCyan: "#60fdff",
    brightWhite: "#ffffff",
  },
};
```

- [ ] **Step 2: Write the terminal pane wrapper**

Create `src/terminal-pane.ts`:

```typescript
import { Terminal } from "xterm";
import { FitAddon } from "@xterm/addon-fit";
import { theme } from "./theme";

const { invoke, event } = (window as any).__TAURI__;

export class TerminalPane {
  readonly id: number;
  readonly type: "claude" | "shell";
  readonly terminal: Terminal;
  readonly fitAddon: FitAddon;
  readonly container: HTMLElement;
  private unlisten: (() => void) | null = null;

  constructor(id: number, type: "claude" | "shell") {
    this.id = id;
    this.type = type;

    this.container = document.createElement("div");
    this.container.className = "pane";
    this.container.dataset.paneId = String(id);
    this.container.addEventListener("click", () => this.focus());

    const titleBar = document.createElement("div");
    titleBar.className = "pane-title";
    titleBar.textContent = type === "claude" ? `Claude #${id}` : `Shell #${id}`;
    this.container.appendChild(titleBar);

    const termContainer = document.createElement("div");
    termContainer.className = "pane-terminal";
    this.container.appendChild(termContainer);

    this.fitAddon = new FitAddon();
    this.terminal = new Terminal({
      fontFamily: "'Cascadia Code', 'Consolas', 'Courier New', monospace",
      fontSize: 13,
      lineHeight: 1.2,
      theme: theme.terminal,
      cursorBlink: true,
      scrollback: 10000,
      allowProposedApi: true,
    });

    this.terminal.loadAddon(this.fitAddon);
    this.terminal.open(termContainer);

    // Send user input to backend
    this.terminal.onData((data: string) => {
      const bytes = Array.from(new TextEncoder().encode(data));
      invoke("write_to_pane", { id: this.id, data: bytes });
    });

    // Listen for output from backend
    this.listenForOutput();
  }

  private async listenForOutput() {
    this.unlisten = await event.listen("pane-output", (e: any) => {
      if (e.payload.id === this.id) {
        const bytes = new Uint8Array(e.payload.data);
        this.terminal.write(bytes);
      }
    });
  }

  fit() {
    this.fitAddon.fit();
    const dims = this.fitAddon.proposeDimensions();
    if (dims) {
      invoke("resize_pane", { id: this.id, cols: dims.cols, rows: dims.rows });
    }
  }

  focus() {
    this.terminal.focus();
    this.container.classList.add("pane-active");
  }

  blur() {
    this.container.classList.remove("pane-active");
  }

  destroy() {
    if (this.unlisten) this.unlisten();
    this.terminal.dispose();
    this.container.remove();
    invoke("close_pane", { id: this.id });
  }
}
```

- [ ] **Step 3: Add pane styles to styles.css**

Append to `src/styles.css`:

```css
.pane {
  display: flex;
  flex-direction: column;
  background: #ffffff;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  overflow: hidden;
  min-width: 0;
  min-height: 0;
}

.pane-active {
  border-color: #0066cc;
}

.pane-title {
  height: 24px;
  display: flex;
  align-items: center;
  padding: 0 8px;
  background: #f0f0f0;
  border-bottom: 1px solid #e0e0e0;
  font-size: 11px;
  font-weight: 600;
  color: #666;
  user-select: none;
}

.pane-terminal {
  flex: 1;
  min-height: 0;
}

.pane-terminal .xterm {
  height: 100%;
  padding: 4px;
}
```

- [ ] **Step 4: Commit**

```bash
cd ~/Projects/flock-windows
git add src/terminal-pane.ts src/theme.ts src/styles.css
git commit -m "feat: xterm.js terminal pane with Tauri IPC bridging"
```

---

### Task 8: Frontend -- grid layout and pane manager

**Files:**
- Create: `src/grid-layout.ts`
- Create: `src/pane-manager.ts`

- [ ] **Step 1: Write the grid layout calculator**

Create `src/grid-layout.ts`:

```typescript
/**
 * Returns CSS grid-template-columns and grid-template-rows
 * plus grid-area assignments for each pane, matching macOS Flock layout:
 *   1 pane: 1x1
 *   2 panes: 2 columns
 *   3 panes: left full-height, right stacked
 *   4 panes: 2x2
 *   5-6: 3x2
 *   7+: 3x3
 */
export interface GridSpec {
  columns: string;
  rows: string;
  areas: string[]; // CSS grid-area value per pane index
}

export function calculateGrid(count: number): GridSpec {
  if (count === 0) {
    return { columns: "1fr", rows: "1fr", areas: [] };
  }

  if (count === 1) {
    return {
      columns: "1fr",
      rows: "1fr",
      areas: ["1 / 1 / 2 / 2"],
    };
  }

  if (count === 2) {
    return {
      columns: "1fr 1fr",
      rows: "1fr",
      areas: ["1 / 1 / 2 / 2", "1 / 2 / 2 / 3"],
    };
  }

  if (count === 3) {
    return {
      columns: "1fr 1fr",
      rows: "1fr 1fr",
      areas: [
        "1 / 1 / 3 / 2", // left, spans both rows
        "1 / 2 / 2 / 3", // top-right
        "2 / 2 / 3 / 3", // bottom-right
      ],
    };
  }

  if (count === 4) {
    return {
      columns: "1fr 1fr",
      rows: "1fr 1fr",
      areas: [
        "1 / 1 / 2 / 2",
        "1 / 2 / 2 / 3",
        "2 / 1 / 3 / 2",
        "2 / 2 / 3 / 3",
      ],
    };
  }

  // 5-6: 3 columns, 2 rows
  if (count <= 6) {
    const cols = "1fr 1fr 1fr";
    const rows = "1fr 1fr";
    const areas: string[] = [];
    for (let i = 0; i < count; i++) {
      const row = Math.floor(i / 3) + 1;
      const col = (i % 3) + 1;
      areas.push(`${row} / ${col} / ${row + 1} / ${col + 1}`);
    }
    return { columns: cols, rows, areas };
  }

  // 7+: 3x3
  const cols = "1fr 1fr 1fr";
  const rows = "1fr 1fr 1fr";
  const areas: string[] = [];
  for (let i = 0; i < Math.min(count, 9); i++) {
    const row = Math.floor(i / 3) + 1;
    const col = (i % 3) + 1;
    areas.push(`${row} / ${col} / ${row + 1} / ${col + 1}`);
  }
  return { columns: cols, rows, areas };
}
```

- [ ] **Step 2: Write the frontend pane manager**

Create `src/pane-manager.ts`:

```typescript
import { TerminalPane } from "./terminal-pane";
import { calculateGrid } from "./grid-layout";

const { invoke, event } = (window as any).__TAURI__;

export class PaneManager {
  private panes: Map<number, TerminalPane> = new Map();
  private activePaneId: number | null = null;
  private grid: HTMLElement;
  private statusBar: HTMLElement;
  private resizeObserver: ResizeObserver;

  constructor() {
    this.grid = document.getElementById("pane-grid")!;
    this.statusBar = document.getElementById("status-bar")!;

    this.resizeObserver = new ResizeObserver(() => this.relayout());
    this.resizeObserver.observe(this.grid);

    // Listen for state changes
    event.listen("pane-state-changed", (e: any) => {
      this.updateStatus(e.payload.id, e.payload.state);
    });

    // Keyboard shortcuts
    document.addEventListener("keydown", (e: KeyboardEvent) => this.handleKey(e));
  }

  async createPane(type: "claude" | "shell") {
    const cols = 80;
    const rows = 24;
    const id: number = await invoke("create_pane", { paneType: type, cols, rows });

    const pane = new TerminalPane(id, type);
    this.panes.set(id, pane);
    this.grid.appendChild(pane.container);
    this.setActive(id);
    this.relayout();

    // Fit after layout settles
    requestAnimationFrame(() => pane.fit());
  }

  closePane(id: number) {
    const pane = this.panes.get(id);
    if (!pane) return;
    pane.destroy();
    this.panes.delete(id);

    if (this.activePaneId === id) {
      const first = this.panes.keys().next().value;
      this.activePaneId = first ?? null;
      if (first !== undefined) this.setActive(first);
    }
    this.relayout();
  }

  closeActivePane() {
    if (this.activePaneId !== null) {
      this.closePane(this.activePaneId);
    }
  }

  setActive(id: number) {
    if (this.activePaneId !== null) {
      this.panes.get(this.activePaneId)?.blur();
    }
    this.activePaneId = id;
    this.panes.get(id)?.focus();
  }

  cyclePanes(direction: 1 | -1) {
    const ids = [...this.panes.keys()];
    if (ids.length < 2) return;
    const idx = ids.indexOf(this.activePaneId!);
    const next = (idx + direction + ids.length) % ids.length;
    this.setActive(ids[next]);
  }

  private relayout() {
    const count = this.panes.size;
    const spec = calculateGrid(count);

    this.grid.style.gridTemplateColumns = spec.columns;
    this.grid.style.gridTemplateRows = spec.rows;

    let i = 0;
    for (const pane of this.panes.values()) {
      if (i < spec.areas.length) {
        pane.container.style.gridArea = spec.areas[i];
      }
      i++;
    }

    // Fit all terminals after grid reflow
    requestAnimationFrame(() => {
      for (const pane of this.panes.values()) {
        pane.fit();
      }
    });
  }

  private updateStatus(paneId: number, state: string) {
    if (paneId === this.activePaneId) {
      this.statusBar.textContent = `Pane #${paneId}: ${state}`;
    }
  }

  private handleKey(e: KeyboardEvent) {
    // Ctrl+T: new Claude pane
    if (e.ctrlKey && !e.shiftKey && e.key === "t") {
      e.preventDefault();
      this.createPane("claude");
      return;
    }
    // Ctrl+Shift+T: new Shell pane
    if (e.ctrlKey && e.shiftKey && e.key === "T") {
      e.preventDefault();
      this.createPane("shell");
      return;
    }
    // Ctrl+W: close active pane
    if (e.ctrlKey && e.key === "w") {
      e.preventDefault();
      this.closeActivePane();
      return;
    }
    // Ctrl+Tab: cycle forward
    if (e.ctrlKey && e.key === "Tab") {
      e.preventDefault();
      this.cyclePanes(e.shiftKey ? -1 : 1);
      return;
    }
    // Ctrl+1-9: jump to pane
    if (e.ctrlKey && e.key >= "1" && e.key <= "9") {
      e.preventDefault();
      const ids = [...this.panes.keys()];
      const idx = parseInt(e.key) - 1;
      if (idx < ids.length) this.setActive(ids[idx]);
      return;
    }
  }
}
```

- [ ] **Step 3: Bootstrap in main.ts**

Replace `src/main.ts`:

```typescript
import { PaneManager } from "./pane-manager";

// Import xterm CSS
import "xterm/css/xterm.css";

const manager = new PaneManager();

// Create initial Claude pane on startup
manager.createPane("claude");
```

Note: xterm CSS import requires a bundler. If Tauri's default setup doesn't handle CSS imports, add a `<link>` tag in index.html instead:

```html
<link rel="stylesheet" href="../node_modules/xterm/css/xterm.css" />
```

- [ ] **Step 4: Commit**

```bash
cd ~/Projects/flock-windows
git add src/grid-layout.ts src/pane-manager.ts src/main.ts
git commit -m "feat: grid layout algorithm and frontend pane manager"
```

---

### Task 9: Tab bar and status bar components

**Files:**
- Create: `src/tab-bar.ts`
- Create: `src/status-bar.ts`
- Modify: `src/pane-manager.ts`

- [ ] **Step 1: Write the tab bar**

Create `src/tab-bar.ts`:

```typescript
export class TabBar {
  private container: HTMLElement;
  private onSelect: (id: number) => void;
  private onClose: (id: number) => void;
  private onNewClaude: () => void;
  private onNewShell: () => void;

  constructor(opts: {
    onSelect: (id: number) => void;
    onClose: (id: number) => void;
    onNewClaude: () => void;
    onNewShell: () => void;
  }) {
    this.container = document.getElementById("tab-bar")!;
    this.onSelect = opts.onSelect;
    this.onClose = opts.onClose;
    this.onNewClaude = opts.onNewClaude;
    this.onNewShell = opts.onNewShell;
  }

  update(panes: { id: number; type: string }[], activeId: number | null) {
    this.container.innerHTML = "";

    for (const pane of panes) {
      const tab = document.createElement("button");
      tab.className = "tab" + (pane.id === activeId ? " tab-active" : "");
      tab.style.cssText = "-webkit-app-region: no-drag";

      const label = document.createElement("span");
      label.textContent = pane.type === "claude" ? `Claude #${pane.id}` : `Shell #${pane.id}`;
      tab.appendChild(label);

      const close = document.createElement("span");
      close.className = "tab-close";
      close.textContent = "x";
      close.addEventListener("click", (e) => {
        e.stopPropagation();
        this.onClose(pane.id);
      });
      tab.appendChild(close);

      tab.addEventListener("click", () => this.onSelect(pane.id));
      this.container.appendChild(tab);
    }

    // Add buttons
    const addClaude = document.createElement("button");
    addClaude.className = "tab-add";
    addClaude.style.cssText = "-webkit-app-region: no-drag";
    addClaude.textContent = "+ Claude";
    addClaude.addEventListener("click", () => this.onNewClaude());
    this.container.appendChild(addClaude);

    const addShell = document.createElement("button");
    addShell.className = "tab-add";
    addShell.style.cssText = "-webkit-app-region: no-drag";
    addShell.textContent = "+ Shell";
    addShell.addEventListener("click", () => this.onNewShell());
    this.container.appendChild(addShell);
  }
}
```

- [ ] **Step 2: Write the status bar**

Create `src/status-bar.ts`:

```typescript
export class StatusBar {
  private container: HTMLElement;

  constructor() {
    this.container = document.getElementById("status-bar")!;
    this.container.textContent = "Ready";
  }

  update(text: string) {
    this.container.textContent = text;
  }
}
```

- [ ] **Step 3: Add tab styles to styles.css**

Append to `src/styles.css`:

```css
.tab {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border: 1px solid transparent;
  border-radius: 4px;
  background: transparent;
  color: #666;
  font-size: 12px;
  cursor: pointer;
  user-select: none;
}

.tab:hover {
  background: #d8d8d8;
}

.tab-active {
  background: #ffffff;
  border-color: #d0d0d0;
  color: #1a1a1a;
  font-weight: 600;
}

.tab-close {
  font-size: 10px;
  padding: 0 2px;
  border-radius: 2px;
  opacity: 0.4;
}

.tab-close:hover {
  opacity: 1;
  background: #c0c0c0;
}

.tab-add {
  padding: 4px 8px;
  border: 1px dashed #c0c0c0;
  border-radius: 4px;
  background: transparent;
  color: #888;
  font-size: 11px;
  cursor: pointer;
}

.tab-add:hover {
  background: #d8d8d8;
  color: #444;
}
```

- [ ] **Step 4: Integrate tab bar into pane manager**

Update `src/pane-manager.ts` -- add tab bar integration. Add these imports and changes:

At the top, add:
```typescript
import { TabBar } from "./tab-bar";
import { StatusBar } from "./status-bar";
```

Add to the constructor, after the resize observer:
```typescript
    this.tabBar = new TabBar({
      onSelect: (id) => this.setActive(id),
      onClose: (id) => this.closePane(id),
      onNewClaude: () => this.createPane("claude"),
      onNewShell: () => this.createPane("shell"),
    });
    this.statusBarComponent = new StatusBar();
```

Add fields:
```typescript
  private tabBar: TabBar;
  private statusBarComponent: StatusBar;
```

Add a method to refresh tab bar state, called at end of `createPane`, `closePane`, and `setActive`:
```typescript
  private refreshTabBar() {
    const paneList = [...this.panes.entries()].map(([id, p]) => ({
      id,
      type: p.type,
    }));
    this.tabBar.update(paneList, this.activePaneId);
  }
```

Update `updateStatus` to use the component:
```typescript
  private updateStatus(paneId: number, state: string) {
    if (paneId === this.activePaneId) {
      this.statusBarComponent.update(`Pane #${paneId}: ${state}`);
    }
  }
```

- [ ] **Step 5: Commit**

```bash
cd ~/Projects/flock-windows
git add src/tab-bar.ts src/status-bar.ts src/styles.css src/pane-manager.ts
git commit -m "feat: tab bar and status bar components"
```

---

### Task 10: System tray and global hotkey

**Files:**
- Create: `src-tauri/src/tray.rs`
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Write system tray setup**

Create `src-tauri/src/tray.rs`:

```rust
use tauri::{
    AppHandle, Manager,
    menu::{Menu, MenuItem},
    tray::{TrayIcon, TrayIconBuilder},
};

pub fn setup_tray(app: &AppHandle) -> Result<TrayIcon, Box<dyn std::error::Error>> {
    let show = MenuItem::with_id(app, "show", "Show Flock", true, None::<&str>)?;
    let new_claude = MenuItem::with_id(app, "new_claude", "New Claude Pane", true, None::<&str>)?;
    let new_shell = MenuItem::with_id(app, "new_shell", "New Shell Pane", true, None::<&str>)?;
    let quit = MenuItem::with_id(app, "quit", "Quit", true, None::<&str>)?;

    let menu = Menu::with_items(app, &[&show, &new_claude, &new_shell, &quit])?;

    let tray = TrayIconBuilder::new()
        .tooltip("Flock")
        .menu(&menu)
        .on_menu_event(move |app, event| {
            match event.id().as_ref() {
                "show" => {
                    if let Some(window) = app.get_webview_window("main") {
                        let _ = window.show();
                        let _ = window.set_focus();
                    }
                }
                "new_claude" => {
                    let _ = app.emit("tray-new-pane", "claude");
                }
                "new_shell" => {
                    let _ = app.emit("tray-new-pane", "shell");
                }
                "quit" => {
                    app.exit(0);
                }
                _ => {}
            }
        })
        .build(app)?;

    Ok(tray)
}
```

- [ ] **Step 2: Wire tray and global hotkey into main.rs**

Add to `src-tauri/src/main.rs`, after `mod pane;`:

```rust
mod tray;
```

Update the `main()` function to add tray and global shortcut setup:

```rust
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .manage(pane::new_shared())
        .invoke_handler(tauri::generate_handler![
            create_pane,
            close_pane,
            write_to_pane,
            resize_pane,
            list_panes,
        ])
        .setup(|app| {
            // System tray
            let _ = tray::setup_tray(app.handle());

            // Global hotkey: Ctrl+`
            use tauri_plugin_global_shortcut::GlobalShortcutExt;
            let handle = app.handle().clone();
            app.global_shortcut().on_shortcut("ctrl+`", move |_app, _shortcut, _event| {
                if let Some(window) = handle.get_webview_window("main") {
                    if window.is_visible().unwrap_or(false) {
                        let _ = window.hide();
                    } else {
                        let _ = window.show();
                        let _ = window.set_focus();
                    }
                }
            })?;

            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running flock");
}
```

- [ ] **Step 3: Listen for tray events on frontend**

Add to `src/pane-manager.ts` constructor:

```typescript
    event.listen("tray-new-pane", (e: any) => {
      this.createPane(e.payload as "claude" | "shell");
    });
```

- [ ] **Step 4: Verify it compiles**

```bash
cd ~/Projects/flock-windows/src-tauri
cargo check
```

Expected: No errors.

- [ ] **Step 5: Commit**

```bash
cd ~/Projects/flock-windows
git add src-tauri/src/tray.rs src-tauri/src/main.rs src/pane-manager.ts
git commit -m "feat: system tray and Ctrl+backtick global hotkey"
```

---

### Task 11: Build and test end-to-end

**Files:**
- Modify: `src/index.html` (if CSS import fix needed)
- Create: `src-tauri/capabilities/default.json`

- [ ] **Step 1: Set Tauri capabilities**

Create `src-tauri/capabilities/default.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/nicedoc/schemas/main/tauri-conf2-capability.schema.json",
  "identifier": "default",
  "description": "Default capabilities",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "global-shortcut:allow-register",
    "global-shortcut:allow-unregister"
  ]
}
```

- [ ] **Step 2: Build release**

```bash
cd ~/Projects/flock-windows
npx tauri build 2>&1 | tail -20
```

Expected: Produces `.msi` and/or `.exe` in `src-tauri/target/release/bundle/`.

- [ ] **Step 3: Run and test manually**

```bash
cd ~/Projects/flock-windows
npx tauri dev
```

Test:
- Window opens with one Claude pane
- Claude CLI launches and accepts prompts
- Ctrl+T opens new Claude pane, grid adjusts
- Ctrl+Shift+T opens shell pane
- Ctrl+W closes active pane
- Ctrl+` hides/shows window
- Tab bar shows all panes, clicking switches focus
- System tray icon present with menu

- [ ] **Step 4: Commit any fixes**

```bash
cd ~/Projects/flock-windows
git add -A
git commit -m "fix: build and integration fixes from end-to-end testing"
```

- [ ] **Step 5: Create GitHub repo and push**

```bash
cd ~/Projects/flock-windows
gh repo create Divagation/flock-windows --public --description "Flock for Windows - Claude Code terminal multiplexer" --source .
git push -u origin main
```
