# BridgeX — Local VS Code MCP Server & Multi-Agent Bridge (Showcase)

> **Project Status: Working Properly — Active Testing Phase (`v0.1.3` + Inbuilt n8n Automation Plugin)**  
> All core subsystems and the opt-in n8n workflow engine are functional and verified by **269 / 269 automated tests across 35 suites (`0` TypeScript errors)**.  
> **Repository Note:** This is a **public showcase repository** containing architecture and usage documentation only. Core extension source code and `.vsix` packages are maintained in a private repository; live demos or temporary review access are available upon request for technical interviews and evaluations.

**BridgeX** is a Visual Studio Code extension and **Streamable HTTP / SSE Model Context Protocol (MCP)** server architected by **Soumik Datta**. It securely bridges remote and local AI assistants (Gemini, Claude, ChatGPT, and custom Internal Developer Platforms) directly to a developer's local VS Code workspace—enabling code-graph navigation, atomic file editing with Shadow-Git undo/redo, parallel terminal orchestration, zero-dependency browser UI auditing, self-diagnostics, and opt-in local Docker n8n workflow engineering.

---

## Documentation in This Showcase

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — System architecture diagram, Streamable HTTP transport & session lifecycle, security boundaries, and the 42-tool MCP suite (32 core + 10 opt-in n8n tools).
- **[USAGE.md](./USAGE.md)** — Connection modes (Localhost, Private VM Relay, Tailscale Funnel), AI client pairing (OAuth 2.1 / Bearer), opt-in n8n Automation Plugin setup, HITL safety controls, and rollback workflows.

---

## Core Capabilities (42 MCP Tools: 32 Core + 10 Opt-In n8n)

| Category | Tool Count | Highlights |
| :--- | :---: | :--- |
| **Workspace & Atomic Editing** | 9 | Bounded water-filling batch reads, atomic multi-hunk patching, ReDoS-safe search, path/symlink jailing, live VS Code LSP diagnostics, and live sidebar narration. |
| **Terminal & Parallel Swarm** | 10 | Auto-promotion from sync to background jobs (`>4s`), bounded parallel agent swarms (up to 20 tasks), memory-capped rolling buffers, and clean process-tree teardown. |
| **Native CDP Browser QA** | 4 | Zero-dependency Chrome/Edge/Brave WebSocket CDP engine with isolated contexts, layout/overflow/network/console audits, Core Web Vitals, accessibility checks, and annotated vision screenshots. |
| **Codebase Memory Graph** | 8 | Static AST knowledge-graph indexing, inbound/outbound blast-radius tracing with risk labels, dead-code & circular-import audits, and passthrough to all 17 `codebase-memory-mcp` tools. |
| **Self-Diagnostics & Bug Monitor** | 1 | Single-call health telemetry (`get_bridgex_diagnostics`) surfacing Bug Monitor logs, Stuck Monitor snapshots, deduplicated error fingerprints, active file locks, and running jobs. |
| **Inbuilt n8n Automation Plugin *(Opt-In)*** | 10 | Zero-hallucination local Docker n8n engine: live Parts Book schema sync, Step-0 credential preflight Setup Cards, static Mistake Checker, atomic graph patching, topological stack deploys, and fixture webhook test matrices. |

---

## Inbuilt n8n Automation Plugin (Opt-In)

Disabled by default (`tablegraphBridge.n8nPluginEnabled: false`) for zero overhead when unused, BridgeX includes a modular n8n workflow engineering plugin for local Docker n8n instances:

- **Live Parts Book Sync:** Queries exact installed node types, `typeVersion` defaults, credentials, and parameter schemas directly from your running Docker n8n container.
- **Step-0 Credential & Env Preflight:** Detects missing credentials or `.env` variables before workflow generation and displays a 1-click interactive Setup Card in the VS Code sidebar with automatic connection detection.
- **Static Mistake Checker & Declarative Graph Patching:** Validates node schemas, required parameters, Code-node JavaScript syntax, `$('Node')` references, cycles, HTTP timeouts, and leaked secrets—plus atomic `patch_graph` edits, auto-layout, and live n8n diff/pull.
- **Topological Stack Deploy & Test Matrix:** Deploys multi-workflow stacks in dependency order (error handlers → sub-workflows → orchestrators), executes fixture-driven webhook/CLI assertions, and decodes failing-node execution traces.

---

## Engineering Highlights

- **Resilient Streamable HTTP / SSE Transport & Wake Recovery:** Session re-hydration, `1.5s` early TTFB keepalive frames (preventing reverse-proxy timeouts), batched JSON-RPC initialization handling, concurrent OAuth refresh-token grace windows, and OS network-interface fingerprinting + sleep/wake timer-drift auto-recovery for SSH reverse tunnels.
- **Observability & Security-First Design:** OAuth 2.1 (PKCE S256, RFC 7591 Dynamic Client Registration) + constant-time Bearer Auth with dedicated URL and masked-token copy controls, localhost-only browser SSRF whitelist, structured error classification with automatic secret redaction, `get_bridgex_diagnostics`, and fail-closed approval timeouts.
- **Shadow-Git Rollback Engine:** Captures file and terminal diffs in an isolated shadow store for one-click undo/redo without polluting your real `.git` history.
- **Adaptive Payload Budgeting & Dual-Lane Concurrency:** Solo reads remain untruncated while burst traffic dynamically tightens payload budgets; heavy scans never starve fast interactive reads.

---

## Verification Snapshot (`v0.1.3` + n8n Plugin)

| Verification Check | Result |
| :--- | :--- |
| TypeScript Strict Typecheck (`tsc --noEmit`) | **PASS** (`0` errors) |
| Automated Test Suite (35 suites) | **PASS** (`269 / 269` tests passing) |
| Production Bundle (React 18 Webview + esbuild CJS) | **PASS** |

---

## Contact & Access

Architected and maintained by **Soumik Datta** ([@Godex69](https://github.com/Godex69)).  
All rights reserved. For technical interviews, collaboration, or a live walkthrough, reach out via GitHub.
