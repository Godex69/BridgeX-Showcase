# BridgeX — Release & Milestone History

This changelog summarizes user-facing capabilities, architecture upgrades, and verification milestones for **BridgeX**.

---

## Latest Milestone — Inbuilt n8n Automation Plugin, Self-Diagnostics & Wake Recovery (`2026-12-14`)

### Added
- **Inbuilt n8n Automation Plugin (Opt-In):** Modular 12-part local Docker n8n workflow engineering engine exposing 10 MCP tools (`n8n_get_architect_skill`, `n8n_preflight_setup`, `n8n_sync_parts_book`, `n8n_search_nodes`, `n8n_get_node_schema`, `n8n_check_workflow`, `n8n_format_and_fix`, `n8n_deploy_and_run`, `n8n_deploy_stack_and_test`, `n8n_list_and_inspect`), disabled by default via `tablegraphBridge.n8nPluginEnabled`.
- **Self-Diagnostics MCP Tool (`get_bridgex_diagnostics`):** Single-call inspection of Bug Monitor logs, Stuck Monitor snapshots, deduplicated error fingerprints, active file locks, and running background jobs.
- **Structured Error Classification:** Centralized error categorization with automatic secret and token redaction across logs and tool telemetry.
- **Sidebar n8n Preview & Setup Cards:** Live workflow deployment preview cards, Step-0 credential preflight Setup Cards with automatic connection detection, and an n8n container status badge.
- **Expanded Automated Verification:** Added 45 new automated tests across n8n tooling, error handling, and disconnect recovery (**`269 / 269` passing tests across `35` suites**, `0` TypeScript errors).

### Changed
- **Sidebar Connection Controls:** Separated MCP URL and Bearer token copy actions with show/hide token masking for safer screen sharing and pairing.
- **VSIX Packaging Hygiene:** Updated packaging flags for cleaner extension archives.

### Fixed
- **Azure SSH Tunnel Wake & Wi-Fi Recovery:** Added OS network-interface fingerprinting, sleep/wake timer-drift detection, `Connection: close` health probes, and rejection guards on reconnect scheduling to prevent stalled tunnels after Wi-Fi switches or sleep.

---

## `v0.1.3` — Initial Public Showcase Baseline (`2026-12-12`)

### Highlights
- **31 Core MCP Tools:** Workspace & atomic editing (9), terminal & parallel agent swarms (10), zero-dependency Native CDP browser visual QA (4), and Codebase Memory AST graph analysis (8).
- **Streamable HTTP / SSE Transport & OAuth 2.1:** Full PKCE S256 + RFC 7591 Dynamic Client Registration, constant-time Bearer auth, `1.5s` early TTFB SSE keepalives, dual-lane concurrency throttling, and adaptive water-filling payload budgeting.
- **Safety & Rollback:** Human-in-the-Loop (HITL) approval controls, isolated Shadow-Git checkpointing, symlink/path-traversal jailing, ReDoS protection, and localhost browser SSRF allowlisting.
- **Zero-Hardcoded-Infrastructure Defaults:** Configurable Localhost, Private VM Relay (Caddy v2 + OpenSSH `-R`), and Tailscale Funnel connection modes (`224 / 224` passing tests across `33` suites).
