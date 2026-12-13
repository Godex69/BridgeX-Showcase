# BridgeX — Usage & Deployment Overview

This guide summarizes how **BridgeX** operates across local and remote environments, how AI clients pair with it, and how developers stay in control of autonomous edits.

---

## 1. Three Connection Modes

BridgeX ships with **zero hardcoded server URLs**. Users choose one of three transport modes directly from the VS Code Activity Bar sidebar:

| Mode | Endpoint | Best For |
| :--- | :--- | :--- |
| **Localhost** | `http://127.0.0.1:3848/mcp` | Local IDPs, Claude Desktop, Gemini CLI, Claude Code, and local Docker automations (e.g., n8n) on the same machine. |
| **Private VM Relay** | `https://<your-vm-domain>/mcp` | Permanent HTTPS access for cloud & mobile AI apps using a user-owned Ubuntu VM running **Caddy v2** (`flush_interval -1`) + **OpenSSH reverse tunnel** (`ssh -N -T -R`). |
| **Tailscale Funnel** | `https://<tailscale-host>/mcp` | Quick zero-VM remote HTTPS for personal Tailscale networks. |

---

## 2. Pairing AI Clients

Once BridgeX displays **MCP: Live** in the VS Code status bar:

1. **OAuth 2.1 + PKCE (Cloud & Mobile Clients):** Point the client to `https://<your-host>/mcp`. BridgeX advertises RFC 9728/8414 OAuth metadata (`/.well-known/oauth-protected-resource`) and prompts for explicit approval inside VS Code before issuing tokens.
2. **Bearer Token (Local IDPs & Scripts):** Click **Copy Config** in the BridgeX sidebar to copy the endpoint URL and secret Bearer token stored in VS Code's encrypted `SecretStorage`, then pass `Authorization: Bearer <token>`.
3. **Health Check:** `GET /health` returns HTTP `200` with live in-flight request counters for automated tunnel watchdogs.

---

## 3. Developer Controls & Observability

- **Manual (HITL) vs. Auto Approval:** Switch between reviewing every diff/command inside VS Code or allowing fast autonomous execution per session.
- **Per-Tool Permission Dock:** Toggle individual read, write, terminal, browser QA, or Codebase Memory tools on/off live without restarting the server.
- **Shadow-Git History View:** Inspect AI-applied file and terminal checkpoints and roll back cleanly without modifying your repository's `.git` commits.
- **Bug Monitor & Diagnostics:** View live tool latency, active MCP sessions, error previews, and stuck-state warnings directly inside the VS Code panel.
- **Instant Token Rotation:** Rotate the Bearer token from the Command Palette to revoke all active tokens and sessions immediately.

---

## 4. Current Status (Testing Phase)

BridgeX `v0.1.3` is **working properly** across all 31 tools and passes `224 / 224` automated tests. Ongoing testing focuses on multi-hour remote tunnel endurance, high-concurrency agent swarms, and cross-platform validation (macOS primary, with Linux/Windows testing planned prior to `v1.0`).
