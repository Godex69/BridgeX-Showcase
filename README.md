# BridgeX

### Local VS Code MCP Server, Multi-Agent Control Plane & Opt-In n8n Automation Engine

`Active Testing Phase` · `269 / 269 Tests Passing (35 Suites)` · `TypeScript Strict (0 Errors)` · `42 MCP Tools (32 Core + 10 n8n)` · `OAuth 2.1 PKCE + Bearer` · `VS Code 1.93+`

> [!NOTE]
> **Public Architecture & Capabilities Showcase**  
> This repository publishes BridgeX's system architecture, security model, operational workflows, and release history. Core extension source code and `.vsix` packages are maintained in a private repository. Live technical walkthroughs and temporary code review access are available upon request for interviews and engineering evaluations.

---

## Overview

**BridgeX** is a Visual Studio Code extension and **Streamable HTTP / SSE Model Context Protocol (MCP)** server architected by **Soumik Datta** ([@Godex69](https://github.com/Godex69)).

Remote and mobile AI assistants (Gemini, Claude, ChatGPT, and custom Internal Developer Platforms) normally operate blind to your local VS Code workspace, live language-server diagnostics, local browser rendering, Dockerized automation stacks, and project-wide dependency graph. BridgeX turns your active VS Code window into a **hardened, observable MCP control plane** featuring:

- **42 modular MCP tools** (`32` core tools + `10` opt-in local Docker n8n workflow tools)
- **Zero-dependency Native CDP browser QA** with isolated contexts, layout/network auditing, Core Web Vitals, accessibility checks, and annotated vision screenshots
- **Static AST Codebase Memory Graph** integration (`codebase-memory-mcp`) for blast-radius tracing and low-token codebase navigation
- **Shadow-Git Rollback Engine** for one-click undo/redo of AI file edits and shell commands without touching your repository's `.git` history
- **Production-grade transport & security** featuring OAuth 2.1 (PKCE S256 + RFC 7591 DCR), constant-time Bearer Auth, workspace symlink jailing, Wi-Fi/sleep-wake SSH tunnel auto-recovery, and structured secret-redacted diagnostics

---

## Documentation Index

| Document | Scope |
| :--- | :--- |
| **[ARCHITECTURE.md](./ARCHITECTURE.md)** | System topology, Streamable HTTP/SSE request lifecycle, dual-lane concurrency, security boundaries, and the complete 42-tool MCP inventory. |
| **[USAGE.md](./USAGE.md)** | Connection modes (Localhost, Private VM Relay, Tailscale Funnel), OAuth 2.1 / Bearer pairing, opt-in n8n Automation Plugin setup, HITL controls, and rollback workflows. |
| **[CHANGELOG.md](./CHANGELOG.md)** | Milestone history covering the `v0.1.3` core baseline, inbuilt n8n Automation Plugin, self-diagnostics, and tunnel wake-recovery hardening. |

---

## System Topology

```mermaid
flowchart TB
    Clients["Remote & Local AI Clients<br/>(Gemini · Claude · ChatGPT · Custom IDP)"]
    Relay["Transport & Relay Layer<br/>Private VM (Caddy v2 + OpenSSH -R) · Tailscale Funnel · Localhost"]

    subgraph VSCode["VS Code Extension Host — BridgeX"]
        direction TB
        HTTP["McpHttpServer<br/>Streamable HTTP/SSE · OAuth 2.1 PKCE · 1.5s TTFB Keepalive · Dual-Lane Throttling"]
        Tunnel["TunnelManager<br/>Reverse SSH & Tailscale Lifecycle · Wi-Fi & Sleep-Wake Auto-Recovery"]
        Guard["Safety & Observability<br/>HITL Approvals · Shadow-Git Rollback · StuckMonitor · Secret-Redacted Diagnostics"]
        UI["React 18 Activity Bar Sidebar<br/>Live Narration · Diff Review · n8n Preview & Setup Cards · Masked Token Copy · QR Pairing"]

        subgraph Tools["42 Registered MCP Tools (32 Core + 10 Opt-In n8n)"]
            direction LR
            T1["Workspace & Edits<br/>9 Tools"]
            T2["Terminal & Swarm<br/>10 Tools"]
            T3["Native CDP QA<br/>4 Tools"]
            T4["Codebase Graph<br/>8 Tools"]
            T5["Self-Diagnostics<br/>1 Tool"]
            T6["n8n Plugin (Opt-In)<br/>10 Tools"]
        end
    end

    Clients -->|"HTTPS (OAuth 2.1 / Bearer)"| Relay
    Relay -->|"Streamable HTTP / SSE (/mcp)"| HTTP
    HTTP --> Guard
    HTTP --> Tools
    Guard --> UI
    Tunnel -.->|"Health & Wake Watchdog"| Relay
```

---

## Core Capabilities (42 MCP Tools)

| Subsystem | Tools | Engineering Capabilities |
| :--- | :---: | :--- |
| **Workspace & Atomic Editing** | `9` | Water-filling batch file reads, atomic multi-hunk patching, ReDoS-safe regex search, workspace path/symlink jailing, live VS Code LSP diagnostics, and real-time sidebar narration streaming. |
| **Terminal & Parallel Swarm** | `10` | Automatic sync-to-background job promotion (`>4s`), bounded parallel command swarms (up to `20` tasks), memory-capped `RollingBuffer` streams, sanitized child environments, and full process-group teardown. |
| **Native CDP Browser QA** | `4` | Zero-dependency Chrome/Edge/Brave WebSocket CDP engine with auto-detected dev servers, isolated browser contexts, DOM overflow/broken-image/console/network checks, Core Web Vitals, accessibility audits, and annotated vision screenshots. |
| **Codebase Memory Graph** | `8` | Static AST symbol-graph indexing, inbound/outbound blast-radius tracing with risk labels, dead-code and circular-import audits, and passthrough to all 17 `codebase-memory-mcp` tools. |
| **Self-Diagnostics & Bug Monitor** | `1` | Single-call telemetry (`get_bridgex_diagnostics`) exposing Bug Monitor logs, Stuck Monitor snapshots, deduplicated error fingerprints, active file locks, and running background jobs. |
| **Inbuilt n8n Automation Plugin *(Opt-In)*** | `10` | Modular Docker n8n workflow engineering engine featuring live node schema sync, Step-0 credential preflight Setup Cards, static workflow linting, atomic graph patching, topological stack deploys, and fixture-driven webhook test matrices. |

---

## Inbuilt n8n Automation Plugin (Opt-In)

Disabled by default (`tablegraphBridge.n8nPluginEnabled: false`) to guarantee zero prompt or tool overhead when unused, BridgeX ships an integrated workflow engineering suite for local Docker n8n stacks:

- **Zero-Hallucination Parts Book Sync:** Extracts exact installed node types, `typeVersion` defaults, credential types, and parameter schemas directly from your running Docker n8n container.
- **Step-0 Credential & Environment Preflight:** Detects missing n8n credentials and `.env` variables before workflow generation and renders an interactive 1-click **Setup Card** in the VS Code sidebar with automatic connection detection.
- **Deep Static Mistake Checker & Declarative Patcher:** Validates node schemas, required parameters, Code-node JavaScript syntax, `$('Node')` references, connection cycles, HTTP timeouts, and secret leaks before deploy—paired with atomic `patch_graph` edits, auto-layout, and two-way live diff/pull.
- **Topological Stack Deployment & Automated Test Matrix:** Deploys multi-workflow stacks in dependency order (error handlers → sub-workflows → orchestrators), runs fixture-based webhook/CLI assertions, and decodes execution errors via REST API or read-only container SQLite fallback.

---

## Engineering Highlights

- **Resilient Streamable HTTP & Wake-Recovery Transport:** Handles MCP session re-hydration, `1.5s` early TTFB `: keepalive` heartbeats (preventing reverse-proxy timeouts on long builds), batched JSON-RPC `initialize` detection, concurrent OAuth refresh-token rotation grace windows, and OS network-interface fingerprinting + timer-drift wake detection for SSH reverse tunnels.
- **Adaptive Payload Budgeting & Dual-Lane Concurrency:** Solo file reads remain untruncated while burst traffic dynamically tightens payload budgets via water-filling allocation; fast interactive read slots are isolated from heavy workspace scans so editing never stalls.
- **Security-First Defaults:** OAuth 2.1 (PKCE S256 + RFC 7591 DCR + interactive VS Code approval), timing-safe Bearer verification, workspace symlink jailing, localhost-only browser and webhook SSRF allowlisting, ReDoS guardrails, structured error classification with automatic secret redaction, and fail-closed HITL timeouts.
- **Zero-Pollute Shadow-Git Rollback:** Records pre/post diffs for both file patches and terminal tasks inside an isolated shadow repository so any autonomous change can be inspected or reverted cleanly without altering your project's Git history.

---

## Verification Status

BridgeX is **fully functional across all implemented subsystems** and is currently in its **active testing phase** prior to a stable `v1.0` release.

| Verification Gate | Command / Target | Result |
| :--- | :--- | :--- |
| TypeScript Strict Typecheck | `tsc --noEmit` | **PASS** (`0` errors) |
| Automated Unit & Integration Suite | `35` test suites | **PASS** (`269 / 269` tests passing) |
| Production Bundle Build | Vite React 18 Webview + esbuild CJS Extension | **PASS** |

> Ongoing validation covers multi-hour remote tunnel endurance, high-concurrency parallel swarms, multi-workflow Docker n8n stacks, third-party MCP client updates, and cross-platform testing beyond macOS (Linux/Windows).

---

## Author & Contact

Architected and maintained by **Soumik Datta** ([@Godex69](https://github.com/Godex69)) — AI Infrastructure, Agentic Orchestration & MCP Tool Engineering.  
All rights reserved. For technical interviews, architecture walkthroughs, or collaboration inquiries, connect via GitHub.
