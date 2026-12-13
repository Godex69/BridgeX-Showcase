# BridgeX — System Architecture Overview

This document outlines the internal architecture, transport design, and security boundaries of **BridgeX (`v0.1.3`)**.

---

## 1. High-Level Architecture

```text
Remote / Local AI Clients (Gemini, Claude, ChatGPT, Custom IDP)
        │  HTTPS (OAuth 2.1 PKCE / Bearer Token)
        ▼
Tunnel Layer (Private VM Caddy + OpenSSH -R  |  Tailscale Funnel  |  Localhost)
        │  Streamable HTTP / SSE (/mcp + /health + /.well-known/*)
        ▼
VS Code Extension Host (BridgeX v0.1.3)
 ├── McpHttpServer          Session pool, TTFB keepalive, OAuth 2.1, dual-lane throttling
 ├── TunnelManager          Automated OpenSSH reverse tunnel & Tailscale lifecycle + watchdog
 ├── ShadowGitStore         Isolated checkpointing & workspace undo/redo history
 ├── StuckMonitor           Live in-flight diagnostics, slow-tool alerts & execution logs
 ├── React Sidebar Webview  Live AI narration stream, diff review, tool toggles, QR pairing
 └── 31 Registered MCP Tools
      ├── Workspace & Atomic Editing (9 tools)
      ├── Terminal, Background Jobs & Parallel Swarm (10 tools)
      ├── Native CDP Browser Preview & Visual QA (4 tools)
      └── Codebase Memory & Blast-Radius Graph (8 tools)
```

---

## 2. Request & Transport Lifecycle

1. **Ingress & Anti-Buffering:** Requests arrive either locally on `127.0.0.1:3848` or remotely through a private VM running **Caddy v2** (`flush_interval -1`) over an **OpenSSH reverse tunnel** (`-R 127.0.0.1:3848:127.0.0.1:3848`).
2. **Authentication Layer:** Every `/mcp` request passes constant-time Bearer token validation against either the extension's encrypted SecretStorage master token or an issued OAuth 2.1 PKCE access token.
3. **Session & Streaming Layer:**
   - Supports MCP Streamable HTTP (`POST /mcp`, `GET /mcp` SSE, `DELETE /mcp`) with automatic session re-hydration and spec-compliant `404` / `405` handling.
   - Arms an early `1.5s` TTFB `: keepalive` heartbeat on slow tool calls so cloud reverse proxies never drop long-running builds or audits.
   - Isolates fast read/edit operations from heavy analysis scans via dual-lane concurrency semaphores and adaptive water-filling payload budgets.
4. **Execution & Observation:** Every tool invocation streams live status into the VS Code React sidebar and records latency/error telemetry in the built-in Bug Monitor.

---

## 3. Security & Safety Boundaries

| Threat Vector | BridgeX Defense |
| :--- | :--- |
| **Unauthorized Remote Access** | OAuth 2.1 (PKCE S256 + RFC 7591 DCR + VS Code interactive approval) and constant-time Bearer token verification with one-click token rotation. |
| **Path Traversal & Symlink Escape** | Every file read, search, create, and patch is jailed strictly inside the active VS Code workspace root after symlink resolution. |
| **Regex Denial of Service (ReDoS)** | Static pattern guard rejects catastrophic backtracking regexes before workspace search execution. |
| **Browser SSRF** | Native CDP browser tools enforce a strict `localhost` / `127.0.0.1` URL whitelist across both navigation and scraping actions. |
| **Unwanted AI Edits / Commands** | Human-in-the-Loop (HITL) approval mode with fail-closed timeouts, per-tool enable/disable toggles, and isolated **Shadow-Git** undo/redo checkpoints. |
| **Runaway Processes & Memory Leaks** | Hard execution deadlines, `RollingBuffer` output caps, sanitized child environments (stripping secrets), and full detached process-group teardown. |

---

## 4. MCP Tool Inventory (31 Tools)

- **Workspace & Atomic Editing (9):** `list_workspace_files`, `read_file_range`, `read_files_batch`, `get_lsp_diagnostics`, `propose_or_apply_patch`, `jcode_search`, `jcode_create_file`, `create_files_batch`, `bridgex_narrate`
- **Terminal & Parallel Swarm (10):** `get_tablegraph_progress`, `dispatch_jcode_task`, `start_background_task`, `get_task_status`, `cancel_task`, `list_background_tasks`, `start_parallel_agents`, `get_parallel_status`, `wait_for_agents`, `cancel_parallel_job`
- **Native CDP Browser QA (4):** `preview_localhost_ui`, `ui_browser_action`, `run_parallel_ui_checks`, `stop_localhost_preview`
- **Codebase Memory Graph (8):** `cbm_index_workspace`, `cbm_get_architecture`, `cbm_search_graph`, `cbm_trace_blast_radius`, `cbm_detect_changes`, `cbm_code_inspect`, `cbm_find_dead_code`, `cbm_advanced_tool`
