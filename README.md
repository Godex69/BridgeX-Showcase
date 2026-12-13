# BridgeX — Local VS Code MCP Server & Multi-Agent Bridge (Showcase)

> **Project Status: Working Properly — Active Testing Phase (`v0.1.3`)**  
> All core subsystems are functional and verified by **224 / 224 automated tests across 33 suites (`0` TypeScript errors)**.  
> **Repository Note:** This is a **public showcase repository** containing architecture and usage documentation only. Core extension source code and `.vsix` packages are maintained in a private repository; live demos or temporary review access are available upon request for technical interviews and evaluations.

**BridgeX** is a Visual Studio Code extension and **Streamable HTTP / SSE Model Context Protocol (MCP)** server architected by **Soumik Datta**. It securely bridges remote and local AI assistants (Gemini, Claude, ChatGPT, and custom Internal Developer Platforms) directly to a developer's local VS Code workspace—enabling code-graph navigation, atomic file editing with Shadow-Git undo/redo, parallel terminal orchestration, and zero-dependency browser UI auditing.

---

## Documentation in This Showcase

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — System architecture diagram, Streamable HTTP transport & session lifecycle, security boundaries, and the 31-tool MCP suite.
- **[USAGE.md](./USAGE.md)** — Connection modes (Localhost, Private VM Relay, Tailscale Funnel), AI client pairing (OAuth 2.1 / Bearer), HITL safety controls, and rollback workflows.

---

## Core Capabilities (31 MCP Tools)

| Category | Tool Count | Highlights |
| :--- | :---: | :--- |
| **Workspace & Atomic Editing** | 9 | Bounded water-filling batch reads, atomic multi-hunk patching, ReDoS-safe search, path/symlink jailing, live VS Code LSP diagnostics, and live sidebar narration. |
| **Terminal & Parallel Swarm** | 10 | Auto-promotion from sync to background jobs (`>4s`), bounded parallel agent swarms (up to 20 tasks), memory-capped rolling buffers, and clean process-tree teardown. |
| **Native CDP Browser QA** | 4 | Zero-dependency Chrome/Edge/Brave WebSocket CDP engine with isolated contexts, layout/overflow/network/console audits, Core Web Vitals, accessibility checks, and annotated vision screenshots. |
| **Codebase Memory Graph** | 8 | Static AST knowledge-graph indexing, inbound/outbound blast-radius tracing with risk labels, dead-code & circular-import audits, and passthrough to all 17 `codebase-memory-mcp` tools. |

---

## Engineering Highlights

- **Resilient Streamable HTTP / SSE Transport:** Session re-hydration, `1.5s` early TTFB keepalive frames (preventing reverse-proxy timeouts), batched JSON-RPC initialization handling, and concurrent OAuth refresh-token grace windows.
- **Security-First Design:** OAuth 2.1 (PKCE S256, RFC 7591 Dynamic Client Registration) + constant-time Bearer Auth, localhost-only browser SSRF whitelist, redacted diagnostic logs, and fail-closed approval timeouts.
- **Shadow-Git Rollback Engine:** Captures file and terminal diffs in an isolated shadow store for one-click undo/redo without polluting your real `.git` history.
- **Adaptive Payload Budgeting & Dual-Lane Concurrency:** Solo reads remain untruncated while burst traffic dynamically tightens payload budgets; heavy scans never starve fast interactive reads.

---

## Verification Snapshot (`v0.1.3`)

| Verification Check | Result |
| :--- | :--- |
| TypeScript Strict Typecheck (`tsc --noEmit`) | **PASS** (`0` errors) |
| Automated Test Suite (33 suites) | **PASS** (`224 / 224` tests passing) |
| Production Bundle (React 18 Webview + esbuild CJS) | **PASS** |

---

## Contact & Access

Architected and maintained by **Soumik Datta** ([@Godex69](https://github.com/Godex69)).  
All rights reserved. For technical interviews, collaboration, or a live walkthrough, reach out via GitHub.
