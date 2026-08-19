<html>
<head>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap');
  body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    line-height: 1.7;
    color: #1a1a2e;
    max-width: 960px;
    margin: 0 auto;
    padding: 2rem 1.5rem;
    background: #fafbfc;
  }
  h1 { font-weight: 700; color: #0d1117; border-bottom: 3px solid #50fa7b; padding-bottom: 0.4em; }
  h2 { font-weight: 600; color: #16213e; margin-top: 2.5rem; border-bottom: 1px solid #e1e4e8; padding-bottom: 0.3em; }
  h3 { font-weight: 500; color: #1a1a2e; }
  code { font-family: 'JetBrains Mono', 'Fira Code', monospace; font-size: 0.9em; background: #f0f0f5; padding: 0.15em 0.4em; border-radius: 4px; }
  pre { background: #282a36; color: #f8f8f2; padding: 1.2em; border-radius: 8px; overflow-x: auto; line-height: 1.5; }
  pre code { background: none; padding: 0; color: inherit; }
  table { border-collapse: collapse; width: 100%; margin: 1em 0; }
  th { background: #282a36; color: #f8f8f2; padding: 0.75em 1em; text-align: left; font-weight: 500; }
  td { padding: 0.6em 1em; border-bottom: 1px solid #e1e4e8; }
  tr:hover td { background: #f6f8fa; }
  blockquote { border-left: 4px solid #50fa7b; margin: 1.5em 0; padding: 0.5em 1.2em; background: #f0fff4; color: #1a4731; }
  .badge { display: inline-block; padding: 0.2em 0.7em; border-radius: 12px; font-size: 0.8em; font-weight: 500; margin-right: 0.3em; }
  .badge-green { background: #dcfce7; color: #166534; }
  .badge-blue { background: #dbeafe; color: #1e40af; }
  .badge-purple { background: #f3e8ff; color: #6b21a8; }
  .badge-orange { background: #ffedd5; color: #9a3412; }
  hr { border: none; border-top: 1px solid #e1e4e8; margin: 2rem 0; }
</style>
</head>
</html>

# Toad Architecture

**A unified terminal interface for AI coding agents**

<span class="badge badge-green">Python 3.14</span>
<span class="badge badge-blue">Textual TUI</span>
<span class="badge badge-purple">Agent Client Protocol</span>
<span class="badge badge-orange">108 modules &middot; 21 500 LOC</span>

---

## 1. What Is Toad?

Toad is a rich terminal application that acts as a **universal front-end for AI coding agents**. Rather than each agent shipping its own CLI, Toad provides a single, polished interface where users can:

- Launch and manage **17 pre-configured agents** (Claude Code, Gemini CLI, GitHub Copilot, OpenHands, Kiro, Amp, and more)
- Edit prompts in a **Markdown-aware text editor** with slash commands, fuzzy file search, and history
- View agent output as **streaming Markdown** with syntax-highlighted code, diffs, and plans
- Run commands in an **integrated terminal** that agents can also control
- Grant or deny agent **tool-call permissions** through an interactive dialog
- Manage **concurrent sessions** across multiple agents and projects

Toad is authored by [Will McGugan](https://willmcgugan.github.io/) (creator of Rich and Textual) and built on the [Textual](https://textual.textualize.io/) TUI framework.

---

## 2. Architecture Style: Not MVC

> Toad does **not** follow Model-View-Controller. It follows the **Textual reactive and event-driven architecture**, which is closely inspired by **The Elm Architecture** (TEA).

The core loop is:

```
User action  ──▶  Message bubbles up  ──▶  Handler mutates state  ──▶  Reactive watchers re-render
```

Three communication mechanisms work in concert:

| Mechanism | Direction | Purpose |
|-----------|-----------|---------|
| **Messages** | Upward (child → parent) | Events bubble through the widget tree. Handlers are bound with `@on(MessageType)`. |
| **Reactive properties** | Downward (state → view) | `reactive()` and `var()` attributes trigger `watch_*` callbacks and automatic recomposition when their value changes. |
| **Signals** | Lateral (any → any) | `Signal` objects provide pub/sub for cross-cutting concerns like settings changes and session updates. |

```mermaid
graph TB
    subgraph "Widget Tree (Upward Messages)"
        Prompt["Prompt widget"] -->|UserInputSubmitted| Conv["Conversation"]
        Conv -->|WorkStarted| Main["MainScreen"]
        Main -->|SessionUpdate| App["ToadApp"]
    end

    subgraph "Reactive State (Downward Binding)” 
        App -->|"data_bind(column, scrollbar)"| Main
        Main -->|"reactive props"| Conv
    end

    subgraph "Signals (Lateral Pub/Sub)"
        App -.->|settings_changed_signal| Conv
        App -.->|session_update_signal| Tabs["SessionTabs"]
    end
```

---

## 3. Module Map

The source lives under `src/toad/` and organises into these major areas:

### 3.1 Application Core

| Module | Lines | Role |
|--------|------:|------|
| `app.py` | 858 | **ToadApp** — the root `textual.App` subclass. Owns screen routing, settings persistence, session tracking, version checking, clipboard, notifications, and telemetry. |
| `messages.py` | 132 | Core message types shared across the whole app: `UserInputSubmitted`, `WorkStarted/Finished`, `SessionNavigate/Switch/New/Close`, `Flash`, `LaunchAgent`, etc. |
| `protocol.py` | 29 | Structural typing protocols (`BlockProtocol`, `MenuProtocol`, `ExpandProtocol`) that widgets implement for cursor navigation, context menus, and expand/collapse. |

### 3.2 Screens (Full-Page Views)

Each screen is a `textual.Screen` subclass with its own TCSS stylesheet:

| Screen | File | Purpose |
|--------|------|---------|
| **MainScreen** | `screens/main.py` | The conversation view — hosts `Conversation`, `SideBar`, `ProjectDirectoryTree`, footer, and session tabs. |
| **StoreScreen** | `screens/store.py` | The "agent app store" — browse, install, and update agents. |
| **SettingsScreen** | `screens/settings.py` | JSON-schema-driven settings editor. |
| **SessionsScreen** | `screens/sessions.py` | Browse and resume past sessions from the database. |
| **PermissionsScreen** | `screens/permissions.py` | Modal that appears when an agent requests permission for a tool call. |
| Modals | `screens/*_modal.py` | Action confirmation, agent picker, session resume, command editing. |

### 3.3 Widgets (38 Components)

The UI is composed from **38 widget modules** under `widgets/`. Key components:

| Widget | Lines | Responsibility |
|--------|------:|----------------|
| `conversation.py` | 1 906 | **The heart of the app.** Manages the full prompt → agent → response lifecycle. Owns the `Agent` instance, the `Shell`, the `History`, and renders all agent output into child widgets. |
| `prompt.py` | — | Markdown-aware input with slash commands, file autocompletion, and history navigation. |
| `terminal.py` | — | Full ANSI terminal emulator widget (uses `ansi/` module). |
| `terminal_tool.py` | — | Wraps agent-controlled terminal sessions with lifecycle tracking. |
| `diff_view.py` | — | Renders file diffs with syntax highlighting. |
| `agent_response.py` | — | Streaming Markdown rendering for agent output. |
| `agent_thought.py` | — | Collapsible "thinking" blocks for agent reasoning. |
| `tool_call.py` | — | Displays individual tool calls with arguments and results. |
| `path_search.py` | — | Fuzzy file picker over the project tree. |
| `plan.py` | — | Renders agent plans as interactive checklists. |
| `side_bar.py` | — | Project directory tree and navigation. |
| `session_tabs.py` | — | Tab bar for switching between concurrent sessions. |
| `welcome.py` | — | Landing screen with agent info and quick-start hints. |
| `shell_terminal.py` | — | The user-facing integrated shell (wraps `Shell` + `Terminal`). |

### 3.4 Agent Client Protocol (`acp/`)

The `acp/` package implements the [Agent Client Protocol](https://agentclientprotocol.com/) — a standardised way for host applications to communicate with AI agents:

| Module | Role |
|--------|------|
| `agent.py` (806 lines) | **`Agent`** class (extends `AgentBase`). Manages the subprocess lifecycle, JSON-RPC transport, and translates wire-protocol updates into Textual messages. |
| `protocol.py` (432 lines) | All ACP TypedDict types: `ToolCall`, `ToolCallUpdate`, `PermissionOption`, `ContentBlock`, `SessionUpdate`, `InitializeResponse`, etc. |
| `messages.py` (145 lines) | Textual `Message` subclasses for agent events: `Update`, `Thinking`, `ToolCall`, `ToolCallUpdate`, `RequestPermission`, `Plan`, `CreateTerminal`, `SetModes`, etc. |
| `api.py` | RPC endpoint definitions for `session/prompt`, `session/cancel`, `session/newSession`, `session/loadSession`, `initialize`, etc. |
| `prompt.py` | Builds ACP `ContentBlock` payloads from user input. |

### 3.5 Agent Abstraction

| Module | Role |
|--------|------|
| `agent.py` (root) | **`AgentBase`** — the abstract base class. Defines the interface: `send_prompt()`, `cancel()`, `set_mode()`, `stop()`, `get_info()`. |
| `agents.py` | Agent discovery: reads TOML files from `data/agents/`, resolves platform-specific commands, provides the agent catalogue to the Store screen. |
| `agent_schema.py` | TypedDict schema for the TOML agent configuration (identity, name, run_command, actions, help text, etc.). |
| `data/agents/*.toml` | **17 agent definitions** — one per supported AI agent. Each defines the launch command, install actions, metadata, and help text. |

### 3.6 ANSI Terminal Emulation (`ansi/`)

A full terminal emulation stack for rendering command output:

| Module | Purpose |
|--------|---------|
| `_ansi.py` | Core ANSI escape sequence processor and virtual screen buffer. |
| `_stream_parser.py` | State-machine parser for escape sequence streams. |
| `_sgr_styles.py` | SGR (Select Graphic Rendition) style mapping. |
| `_ansi_colors.py` | 256-colour and true-colour palette support. |
| `_control_codes.py` | Control character definitions (BS, TAB, CR, LF, ESC, etc.). |
| `_keys.py` | Key sequence encoding/decoding. |

### 3.7 Data & Persistence

| Module | Role |
|--------|------|
| `db.py` | SQLite database (via `aiosqlite`) for session history. Stores agent identity, session ID, title, prompt count, timestamps, and JSON metadata for resumption. |
| `settings.py` | Settings engine: schema-validated, nested key-value store with type coercion, change detection, and a callback system (`on_set_callback`). |
| `settings_schema.py` | The full settings schema defining every UI, agent, notification, and sidebar option. |
| `paths.py` | XDG-compliant path resolution for config, state, cache, and log directories. |
| `atomic.py` | Atomic file writes (write-to-temp then rename) for safe settings persistence. |

### 3.8 Shell Integration

| Module | Role |
|--------|------|
| `shell.py` | Manages a pseudo-terminal (PTY) for the integrated shell. Handles spawning, I/O, resizing, and working-directory tracking. |
| `shell_read.py` | Low-level PTY read loop. |
| `directory_watcher.py` | Watches the project directory for filesystem changes and emits `DirectoryChanged` messages. |

### 3.9 Communication Infrastructure

| Module | Lines | Role |
|--------|------:|------|
| `jsonrpc.py` | 578 | Full **JSON-RPC 2.0** implementation: `Server` (expose methods, dispatch requests), `Request` (build and send calls), error codes, parameter validation via `typeguard`, and bidirectional async streaming. |

### 3.10 Utilities

| Module | Purpose |
|--------|---------|
| `fuzzy.py` / `fuzzy_index.py` | Fuzzy string matching for the file picker and command palette. |
| `history.py` | Prompt history with file-backed persistence. |
| `danger.py` | Heuristic analysis of tool-call commands for danger/safety classification. |
| `format_path.py` | Smart path formatting (abbreviate home, truncate long paths). |
| `slash_command.py` | Slash-command parsing and execution (e.g. `/help`, `/clear`). |
| `menus.py` | Context menu item definitions. |
| `answer.py` | Enum for permission dialog outcomes (allow, deny, allow-always). |
| `version.py` | Remote version checking for update notifications. |
| `session_tracker.py` | In-memory session bookkeeping (ordering, cursor navigation, state). |

---

## 4. How Updates Flow

### 4.1 The Prompt-to-Response Cycle

```mermaid
sequenceDiagram
    participant U as User
    participant P as Prompt Widget
    participant C as Conversation
    participant A as Agent (subprocess)
    participant W as Response Widgets

    U->>P: Types prompt + presses Enter
    P->>C: UserInputSubmitted (message bubbles up)
    C->>C: post WorkStarted
    C->>A: agent.send_prompt(text) via JSON-RPC

    loop Streaming response
        A->>C: session/update RPC (agent_message_chunk)
        C->>W: Mount/update AgentResponse widget
        A->>C: session/update RPC (tool_call)
        C->>W: Mount ToolCall widget
        A->>C: session/update RPC (tool_call_update)
        C->>W: Update ToolCall with result
    end

    opt Permission required
        A->>C: request_permission RPC
        C->>C: Show PermissionsScreen (modal)
        C->>A: Return Answer (allow/deny)
    end

    A->>C: SessionPromptResponse (stop_reason)
    C->>C: post WorkFinished
    C->>P: Re-focus prompt for next input
```

### 4.2 Agent Wire Protocol

Agents run as **child processes** and communicate over **stdin/stdout** using newline-delimited JSON-RPC 2.0:

```mermaid
sequenceDiagram
    participant T as Toad (Client)
    participant A as Agent (Server)

    T->>A: initialize {protocolVersion, clientCapabilities}
    A-->>T: {protocolVersion, agentCapabilities, authMethods}

    T->>A: session/newSession {projectPath}
    A-->>T: {sessionId, modes}

    T->>A: session/prompt {sessionId, content[]}
    Note over A: Agent streams updates...
    A->>T: session/update (agent_message_chunk)
    A->>T: session/update (tool_call)
    A->>T: request_permission {options, toolCall}
    T-->>A: {outcome: "selected", optionId}
    A->>T: session/update (tool_call_update)
    A-->>T: session/prompt response {stopReason: "end_turn"}

    T->>A: session/cancel
    T->>A: shutdown
```

The RPC is **bidirectional**: Toad calls agent methods (`session/prompt`, `session/cancel`), and the agent calls back into Toad (`request_permission`, `terminal_create`, `terminal_output`, `terminal_waitForExit`).

### 4.3 Settings Propagation

```
User edits setting
    │
    ▼
Settings.set(key, value)
    │
    ├──▶ on_set_callback → ToadApp.setting_updated()
    │       │
    │       ├──▶ Update reactive property (e.g. self.column = value)
    │       │       └──▶ watch_* callback fires → re-renders affected widgets
    │       │
    │       └──▶ settings_changed_signal.publish((key, value))
    │               └──▶ Any subscriber receives the update
    │
    └──▶ Settings.changed flag set → save_settings() writes to disk
```

---

## 5. Key Abstractions & Patterns

### 5.1 Message-Driven Composition

Widgets communicate exclusively through typed messages. Handlers are declared with the `@on` decorator:

```python
@on(messages.UserInputSubmitted)
async def on_user_input(self, event: messages.UserInputSubmitted) -> None:
    await self.agent.send_prompt(event.body)
```

Messages **bubble upward** through the DOM tree. Any ancestor can handle or stop propagation.

### 5.2 Reactive State & Watchers

State is declared with `reactive()` (triggers recompose) or `var()` (no recompose):

```python
class ToadApp(App):
    column: reactive[bool] = reactive(False)
    terminal_title: var[str] = var("Toad")

    def watch_column(self, column: bool) -> None:
        # Automatically called when self.column changes
        ...
```

Parent-to-child binding uses `data_bind()`:

```python
MainScreen(project_path, agent_data).data_bind(
    column=ToadApp.column,
    column_width=ToadApp.column_width,
)
```

### 5.3 Structural Typing Protocols

Widgets declare capabilities through runtime-checkable protocols rather than inheritance:

```python
@runtime_checkable
class BlockProtocol(Protocol):
    def block_cursor_up(self) -> Widget | None: ...
    def block_cursor_down(self) -> Widget | None: ...
    def get_cursor_block(self) -> Widget | None: ...

@runtime_checkable
class ExpandProtocol(Protocol):
    def can_expand(self) -> bool: ...
    def expand_block(self) -> None: ...
```

The `Conversation` widget checks `isinstance(widget, BlockProtocol)` at runtime to determine how to interact with child response blocks.

### 5.4 Background Work

The `@work` decorator offloads tasks to asyncio or threads without blocking the UI:

```python
@work(exit_on_error=False)
async def capture_event(self, event_name: str, **properties) -> None:
    async with httpx.AsyncClient() as client:
        await client.post(url, json=body)

@work(thread=True, exit_on_error=False)
def system_notify(self, message: str) -> None:
    # Runs in a thread — safe for blocking I/O
    notification.send()
```

### 5.5 JSON-RPC 2.0 Server

The `jsonrpc` module provides a decorator-based RPC framework:

```python
class Agent(AgentBase):
    def __init__(self, ...):
        self.server = jsonrpc.Server()
        self.server.expose_instance(self)  # Auto-discovers @expose methods

    @jsonrpc.expose("session/update")
    def rpc_session_update(self, sessionId: str, update: protocol.SessionUpdate):
        match update:
            case {"sessionUpdate": "agent_message_chunk", "content": {"text": text}}:
                self.post_message(messages.Update("text", text))
            case {"sessionUpdate": "tool_call", "toolCallId": tool_call_id}:
                self.post_message(messages.ToolCall(update))
```

Parameters are validated at runtime using `typeguard.check_type()`.

---

## 6. Agent Configuration

Each agent is defined in a TOML file under `data/agents/`. Example (`claude.com.toml`):

```toml
identity = "claude.com"
name = "Claude Code"
short_name = "claude"
url = "https://www.claude.com/product/claude-code"
protocol = "acp"
author_name = "Anthropic"
type = "coding"
description = "Unleash Claude's raw power directly in your terminal."
run_command."*" = "claude-code-acp"

[actions."*".install]
command = "curl -fsSL https://claude.ai/install.sh | bash && npm install -g @zed-industries/claude-code-acp"
description = "Install Claude Code + ACP adapter"
```

Key features of the agent system:
- **Platform-specific commands**: `run_command` can vary per OS (`"*"` = all, `"macos"`, `"linux"`, `"windows"`)
- **Install/update actions**: Each agent can define shell commands for one-click installation
- **ACP adapters**: Some agents require a separate adapter to speak the Agent Client Protocol
- **17 agents ship by default**: Claude, Gemini, Copilot, OpenHands, Kiro, Amp, OpenAI Codex, Hugging Face, Docker, Mistral Vibe, and more

---

## 7. Dependency Architecture

| Layer | Key Dependencies |
|-------|-----------------|
| **UI Framework** | `textual` (TUI rendering, widget system, CSS, events, reactivity) |
| **CLI** | `click` (command-line argument parsing) |
| **Database** | `aiosqlite` (async SQLite for session persistence) |
| **HTTP** | `httpx` (async HTTP for version checking and telemetry) |
| **Syntax** | `tree-sitter`, `tree-sitter-languages` (code parsing for syntax highlighting) |
| **Markdown** | Built into Textual's `Markdown` widget |
| **Notifications** | `notifypy` (cross-platform OS notifications) |
| **Type checking** | `typeguard` (runtime parameter validation in JSON-RPC) |
| **Clipboard** | `pyperclip` (optional, with OSC 52 fallback) |

---

## 8. Styling & Theming

Toad uses **Textual CSS (TCSS)** — a CSS-like language purpose-built for terminal UIs:

- **7 TCSS files** define layout, colours, and responsive behaviour
- A **Dracula terminal theme** is hardcoded for ANSI rendering
- Responsive breakpoints: `HORIZONTAL_BREAKPOINTS = [(0, "-narrow"), (100, "-wide")]`
- Settings-driven classes toggle features dynamically:

```python
def setting_updated(self, key: str, value: object) -> None:
    if key == "ui.compact-input":
        self.set_class(bool(value), "-compact-input")
    elif key == "sidebar.hide":
        self.set_class(bool(value), "-hide-sidebar")
```

---

## 9. Project Statistics

| Metric | Value |
|--------|-------|
| Python source files | 108 |
| TCSS stylesheets | 7 |
| Total Python LOC | ~21 500 |
| Widget modules | 38 |
| Screen modules | 6 + 3 modals |
| Pre-configured agents | 17 |
| Largest module | `conversation.py` (1 906 lines) |
| Largest package | `ansi/` (7 files, terminal emulation) |

---

## 10. Frequently Asked Questions

**Q: How does Toad differ from just using an agent's own CLI?**
Toad provides a unified, feature-rich interface — streaming markdown, permission management, integrated shell, session persistence, concurrent sessions, and a consistent UX — regardless of which agent you're talking to.

**Q: How are concurrent sessions managed?**
`SessionTracker` maintains an ordered list of active sessions. Each session is a Textual "mode" (a separate screen stack). The `SessionTabs` widget lets users switch between them. Sessions are backed by SQLite for persistence and resumption.

**Q: How does the permission system work?**
When an agent wants to run a tool (e.g. execute a shell command, write a file), it sends a `request_permission` JSON-RPC call. Toad pauses the prompt loop, displays a `PermissionsScreen` modal with the options, and returns the user's choice as an `Answer`. The `danger.py` module heuristically classifies commands by risk level.

**Q: Can I add a new agent?**
Yes — create a TOML file in `data/agents/` following the schema in `agent_schema.py`. Define the agent's identity, launch command, install actions, and metadata. If the agent doesn't natively speak ACP, you'll also need an ACP adapter.

**Q: How is the codebase tested?**
The project includes a `tests/` directory using `pytest`. Textual provides a `pilot` testing framework for simulating user interaction with widgets in headless mode.

---

<div style="text-align: center; color: #6b7280; margin-top: 3rem; font-size: 0.9em;">

*Generated for Toad v0.6.3 &mdash; February 2026*

</div>
