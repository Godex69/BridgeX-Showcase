# BridgeX — Deployment, Client Pairing & Operations Guide

This guide outlines how **BridgeX** connects across local and remote environments, how AI clients authenticate safely, how the opt-in n8n Automation Plugin operates, and how developers retain full control over autonomous workflows.

---

## 1. Connection Modes

BridgeX ships with **zero hardcoded server URLs or private infrastructure endpoints**. Developers select one of three transport modes from the VS Code Activity Bar sidebar:

| Mode | Endpoint Pattern | Primary Use Case |
| :--- | :--- | :--- |
| **Localhost** | `http://127.0.0.1:3848/mcp` | Local IDPs, Claude Desktop, Gemini CLI, Claude Code, and local Docker automation stacks on the same workstation. |
| **Private VM Relay** | `https://<your-domain>/mcp` | Persistent HTTPS access for cloud and mobile AI assistants via a user-owned Ubuntu VM running **Caddy v2** (`flush_interval -1`) and an **OpenSSH reverse tunnel** (`ssh -N -T -R`), hardened with automatic Wi-Fi and sleep-wake recovery. |
| **Tailscale Funnel** | `https://<tailscale-host>/mcp` | Rapid zero-VM HTTPS connectivity across personal Tailscale networks. |

---

## 2. Pairing AI Clients

Once the VS Code status bar reports **MCP: Live**:

1. **OAuth 2.1 + PKCE (Cloud & Mobile Clients):** Point your MCP client to `https://<your-host>/mcp`. BridgeX serves RFC 9728 / 8414 discovery metadata (`/.well-known/oauth-protected-resource`) and displays an interactive approval prompt inside VS Code before issuing access tokens.
2. **Bearer Token (Local IDPs & Scripts):** Use the sidebar's separate **Copy MCP URL** and **Copy Bearer Token** controls (with show/hide masking) to retrieve the master token stored in VS Code's encrypted `SecretStorage`, then send `Authorization: Bearer <token>`.
3. **Health & Watchdog Probe:** `GET /health` returns HTTP `200` with live in-flight request counters for automated tunnel health verification.

---

## 3. Enabling the Inbuilt n8n Automation Plugin

The n8n plugin is **disabled by default** (`tablegraphBridge.n8nPluginEnabled: false`) so non-n8n sessions incur zero extra tool overhead.

| VS Code Setting | Default | Description |
| :--- | :--- | :--- |
| `tablegraphBridge.n8nPluginEnabled` | `false` | Registers the 10 n8n MCP tools and activates sidebar preview/setup cards. |
| `tablegraphBridge.n8nContainerName` | `"n8n"` | Docker container name hosting your local n8n instance. |
| `tablegraphBridge.n8nBaseUrl` | `"http://localhost:5678"` | Local n8n endpoint for webhook execution and optional REST API inspection. |
| `tablegraphBridge.n8nApiKey` | `""` | Optional n8n REST API key (auto-reads workspace `.env` or falls back to read-only container inspection when empty). |

**Typical End-to-End Flow:**
1. The AI agent calls `n8n_preflight_setup` to check required app credentials (e.g., Gmail, Google Sheets, Slack, Postgres) and `.env` variables.
2. If any connection is missing, BridgeX displays a **1-click Setup Card** in the VS Code sidebar and auto-detects completion once connected in n8n.
3. The agent syncs live node schemas (`n8n_sync_parts_book` / `n8n_get_node_schema`), builds and statically checks workflows (`n8n_check_workflow`), deploys the stack in topological order, and verifies webhook behavior against fixture test matrices (`n8n_deploy_stack_and_test`).

---

## 4. Developer Controls & Observability

- **Manual (HITL) vs. Auto Approval:** Switch dynamically between reviewing every file patch and shell command inside VS Code or enabling fast autonomous execution per session.
- **Per-Tool Permission Dock:** Enable or disable individual workspace, terminal, browser QA, Codebase Memory, or n8n tools at runtime without restarting the server.
- **Shadow-Git History & Rollback:** Inspect diffs for every AI-applied edit and shell operation in the sidebar and roll back cleanly without modifying your repository's `.git` commits.
- **Bug Monitor & Self-Diagnostics:** Inspect live tool latency, active MCP sessions, deduplicated error fingerprints, and stuck-task warnings directly in the sidebar or via `get_bridgex_diagnostics`.
- **Instant Token Rotation:** Run **`Rotate Bearer Token`** from the Command Palette (`tablegraphBridge.rotateToken`) to immediately revoke active tokens and force re-authentication.

---

## 5. Operational Status

BridgeX is **working properly** across all `42` tools (`32` core + `10` opt-in n8n) and verified by **`269 / 269` automated tests across `35` suites (`0` TypeScript errors)**. Active testing focuses on multi-hour remote tunnel endurance, high-concurrency parallel swarms, multi-workflow Docker n8n pipelines, and cross-platform validation (macOS primary; Linux and Windows hardening planned prior to `v1.0`).
