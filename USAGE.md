# BridgeX — Usage & Deployment Overview

This guide summarizes how **BridgeX** operates across local and remote environments, how AI clients pair with it, how the opt-in n8n Automation Plugin works, and how developers stay in control of autonomous edits.

---

## 1. Three Connection Modes

BridgeX ships with **zero hardcoded server URLs**. Users choose one of three transport modes directly from the VS Code Activity Bar sidebar:

| Mode | Endpoint | Best For |
| :--- | :--- | :--- |
| **Localhost** | `http://127.0.0.1:3848/mcp` | Local IDPs, Claude Desktop, Gemini CLI, Claude Code, and local Docker automations (e.g., n8n) on the same machine. |
| **Private VM Relay** | `https://<your-vm-domain>/mcp` | Permanent HTTPS access for cloud & mobile AI apps using a user-owned Ubuntu VM running **Caddy v2** (`flush_interval -1`) + **OpenSSH reverse tunnel** (`ssh -N -T -R`), hardened with Wi-Fi switch and sleep-wake auto-recovery. |
| **Tailscale Funnel** | `https://<tailscale-host>/mcp` | Quick zero-VM remote HTTPS for personal Tailscale networks. |

---

## 2. Pairing AI Clients

Once BridgeX displays **MCP: Live** in the VS Code status bar:

1. **OAuth 2.1 + PKCE (Cloud & Mobile Clients):** Point the client to `https://<your-host>/mcp`. BridgeX advertises RFC 9728/8414 OAuth metadata (`/.well-known/oauth-protected-resource`) and prompts for explicit approval inside VS Code before issuing tokens.
2. **Bearer Token (Local IDPs & Scripts):** Use the dedicated **Copy MCP URL** and **Copy Bearer Token** (with show/hide masking) controls in the BridgeX sidebar to connect using the secret token stored in VS Code's encrypted `SecretStorage` (`Authorization: Bearer <token>`).
3. **Health Check:** `GET /health` returns HTTP `200` with live in-flight request counters for automated tunnel watchdogs.

---

## 3. Opt-In n8n Automation Plugin

To design, lint, deploy, and test workflows against a local Docker n8n instance:

1. Enable **`tablegraphBridge.n8nPluginEnabled`** in BridgeX Settings (disabled by default for zero overhead).
2. Configure **`tablegraphBridge.n8nContainerName`** (default `n8n`), **`tablegraphBridge.n8nBaseUrl`** (default `http://localhost:5678`), and optionally **`tablegraphBridge.n8nApiKey`**.
3. When an AI workflow requires external app credentials (e.g., Gmail, Google Sheets, Slack, Postgres), `n8n_preflight_setup` surfaces a 1-click interactive **Setup Card** in the VS Code sidebar and auto-detects connection completion before deploying and running the fixture test matrix.

---

## 4. Developer Controls & Observability

- **Manual (HITL) vs. Auto Approval:** Switch between reviewing every diff/command inside VS Code or allowing fast autonomous execution per session.
- **Per-Tool Permission Dock:** Toggle individual read, write, terminal, browser QA, Codebase Memory, or n8n tools on/off live without restarting the server.
- **Shadow-Git History View:** Inspect AI-applied file and terminal checkpoints and roll back cleanly without modifying your repository's `.git` commits.
- **Bug Monitor & Self-Diagnostics:** View live tool latency, active MCP sessions, deduplicated error fingerprints, and stuck-state warnings in the VS Code panel or via `get_bridgex_diagnostics`.
- **Instant Token Rotation:** Rotate the Bearer token from the Command Palette to revoke all active tokens and sessions immediately.

---

## 5. Current Status (Testing Phase)

BridgeX (`v0.1.3` + inbuilt n8n Automation Plugin) is **working properly** across all 42 tools (32 core + 10 opt-in n8n) and passes **`269 / 269` automated tests across `35` suites**. Ongoing testing focuses on multi-hour remote tunnel endurance, high-concurrency agent swarms, multi-workflow Docker n8n pipelines, and cross-platform validation (macOS primary, with Linux/Windows testing planned prior to `v1.0`).
