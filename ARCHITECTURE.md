# BridgeX — System Architecture & Security Design

This document details the internal architecture, transport lifecycle, concurrency controls, security boundaries, and complete 42-tool MCP inventory of **BridgeX**.

---

## 1. High-Level Component Architecture

```mermaid
flowchart TB
    Clients["Remote & Local AI Clients<br/>(Gemini · Claude · ChatGPT · Custom IDP)"]
    Relay["Ingress & Tunnel Layer<br/>Private VM (Caddy v2 + OpenSSH -R) · Tailscale Funnel · Localhost (127.0.0.1:3848)"]

    subgraph Host["VS Code Extension Host (BridgeX)"]
        HTTP["McpHttpServer<br/>Streamable HTTP/SSE · OAuth 2.1 · Dual-Lane Semaphores"]
        Tunnel["TunnelManager<br/>OpenSSH -R · Tailscale · Interface Fingerprint & Sleep-Wake Watchdog"]
        Shadow["ShadowGitStore<br/>Isolated Checkpoints & One-Click Undo/Redo"]
        Diag["StuckMonitor & ErrorClassifier<br/>In-Flight Telemetry · Secret Redaction · Fingerprint Grouping"]
        Webview["CSP-Hardened React 18 Sidebar<br/>Narration Stream · Diff Approvals · n8n Preview/Setup Cards · Token Controls"]

        subgraph Registry["42 Registered MCP Tools (32 Core + 10 Opt-In n8n)"]
            W["Workspace & Edits (9)"]
            S["Terminal & Parallel Swarm (10)"]
            B["Native CDP Browser QA (4)"]
            G["Codebase Memory Graph (8)"]
            D["Self-Diagnostics (1)"]
            N["Inbuilt n8n Engine (10, Opt-In)"]
        end
    end

    Clients -->|"HTTPS · OAuth 2.1 PKCE / Bearer"| Relay
    Relay -->|"Streamable HTTP / SSE"| HTTP
    HTTP --> Registry
    HTTP --> Diag
    Registry --> Shadow
    Diag --> Webview
    Tunnel -.->|"Auto-Reconnect & /health Probes"| Relay
```

---

## 2. Request, Streaming & Recovery Lifecycle

```mermaid
sequenceDiagram
    participant C as AI Client
    participant R as Relay (Caddy / Localhost)
    participant M as McpHttpServer
    participant V as VS Code Sidebar & Engine

    C->>R: POST /mcp (Authorization: Bearer / OAuth 2.1)
    R->>M: Forward Streamable HTTP Request (flush_interval -1)
    M->>M: Constant-Time Token Check + Dual-Lane Slot Acquisition
    opt Long-Running Tool (> 1.5s)
        M-->>C: SSE ": keepalive" frame (prevents proxy TTFB timeout)
    end
    M->>V: Execute Tool (HITL Approval / Shadow-Git Checkpoint / Live Narration)
    V-->>M: Structured Result (Water-Filled Budget + Redacted Telemetry)
    M-->>C: JSON-RPC / SSE Response
```

1. **Ingress & Anti-Buffering:** Requests enter locally on `127.0.0.1:3848` or remotely through a user-owned VM running **Caddy v2** (`flush_interval -1`) over an **OpenSSH reverse tunnel** (`-R 127.0.0.1:3848:127.0.0.1:3848`). `TunnelManager` tracks OS network-interface fingerprints and timer drift to detect Wi-Fi switches and laptop sleep/wake cycles, probing with `Connection: close` and triggering immediate reconnection.
2. **Authentication Layer:** Every `/mcp` request passes constant-time Bearer validation against either the extension's encrypted VS Code `SecretStorage` master token or an issued OAuth 2.1 PKCE access token (with concurrent refresh-token rotation grace windows).
3. **Session & Payload Layer:**
   - Implements MCP Streamable HTTP (`POST /mcp`, `GET /mcp` SSE, `DELETE /mcp`) with session re-hydration, batched JSON-RPC `initialize` detection, and spec-compliant `404` / `405` handling.
   - Arms an early `1.5s` TTFB `: keepalive` heartbeat on slow tool calls so cloud proxies never terminate builds, test suites, or multi-file audits.
   - Separates fast interactive reads/edits from heavy analysis scans via dual-lane concurrency semaphores and adaptive water-filling payload budgets.
4. **Execution & Observability:** Tool invocations stream live status (and interactive n8n workflow preview or Step-0 credential setup cards) into the React sidebar, classify failures through a centralized secret-redacting error classifier, and expose unified health snapshots through `get_bridgex_diagnostics`.

---

## 3. Security & Safety Boundaries

| Threat Vector | BridgeX Defense |
| :--- | :--- |
| **Unauthorized Remote Access** | OAuth 2.1 (PKCE S256, RFC 7591 Dynamic Client Registration, interactive VS Code approval) and constant-time Bearer verification with masked copy controls and one-click token rotation. |
| **Path Traversal & Symlink Escape** | Every file read, search, create, and patch is strictly jailed inside the active VS Code workspace root after symlink resolution. |
| **Regex Denial of Service (ReDoS)** | Static pattern validator rejects catastrophic backtracking expressions before workspace search execution. |
| **Browser & Webhook SSRF** | Native CDP browser tools and n8n webhook test runners enforce strict `localhost` / `127.0.0.1` URL allowlisting and block non-local or cloud metadata targets. |
| **Credential & Secret Exposure** | Centralized error classification automatically redacts tokens and API keys from logs and diagnostics; the n8n static Mistake Checker flags hardcoded secrets before deployment. |
| **Unintended AI Edits or Commands** | Human-in-the-Loop (HITL) approval mode with fail-closed timeouts, live per-tool enable/disable toggles, and isolated **Shadow-Git** undo/redo checkpoints. |
| **Runaway Processes & Memory Leaks** | Hard execution deadlines, `RollingBuffer` output caps, sanitized child environments (stripping sensitive host variables), and detached process-group teardown. |

---

## 4. Opt-In n8n Automation Engine Architecture

When `tablegraphBridge.n8nPluginEnabled` is enabled, BridgeX exposes a modular 12-part workflow engineering engine targeting local Docker n8n instances:

| Layer | Responsibilities |
| :--- | :--- |
| **Parts Book Catalog** | Queries live installed node definitions, `typeVersion` defaults, credentials, and parameter schemas from the running Docker n8n container. |
| **Step-0 Credential Preflight** | Verifies required credentials and `.env` variables before workflow generation and renders an interactive Setup Card in the VS Code sidebar with automatic connection polling. |
| **Static Analyzer & Graph Patcher** | Lints node schemas, required parameters, Code-node JS syntax, `$('Node')` references, graph cycles, HTTP timeouts, and secret leaks; executes atomic `patch_graph` mutations with reference rewriting and auto-layout. |
| **Topological Deployer & Test Runner** | Deploys multi-workflow stacks in dependency order (error handlers → sub-workflows → orchestrators), resets static data for deterministic idempotency runs, executes webhook/CLI assertion matrices, and decodes execution failures via REST API or read-only container SQLite fallback. |

---

## 5. Complete MCP Tool Inventory (42 Tools)

### Core Tools (32)
- **Workspace & Atomic Editing (9):** `list_workspace_files`, `read_file_range`, `read_files_batch`, `get_lsp_diagnostics`, `propose_or_apply_patch`, `jcode_search`, `jcode_create_file`, `create_files_batch`, `bridgex_narrate`
- **Terminal & Parallel Swarm (10):** `get_tablegraph_progress`, `dispatch_jcode_task`, `start_background_task`, `get_task_status`, `cancel_task`, `list_background_tasks`, `start_parallel_agents`, `get_parallel_status`, `wait_for_agents`, `cancel_parallel_job`
- **Native CDP Browser QA (4):** `preview_localhost_ui`, `ui_browser_action`, `run_parallel_ui_checks`, `stop_localhost_preview`
- **Codebase Memory Graph (8):** `cbm_index_workspace`, `cbm_get_architecture`, `cbm_search_graph`, `cbm_trace_blast_radius`, `cbm_detect_changes`, `cbm_code_inspect`, `cbm_find_dead_code`, `cbm_advanced_tool`
- **Self-Diagnostics (1):** `get_bridgex_diagnostics`

### Opt-In Plugin Tools (10)
- **Inbuilt n8n Automation Plugin (10):** `n8n_get_architect_skill`, `n8n_preflight_setup`, `n8n_sync_parts_book`, `n8n_search_nodes`, `n8n_get_node_schema`, `n8n_check_workflow`, `n8n_format_and_fix`, `n8n_deploy_and_run`, `n8n_deploy_stack_and_test`, `n8n_list_and_inspect`
