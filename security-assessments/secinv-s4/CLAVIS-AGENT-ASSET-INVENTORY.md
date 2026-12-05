# CLAVIS-AGENT-ASSET-INVENTORY.md

Read-only inventory of the Clavis agent service on node1, collected 2026-12-05 for SECINV S4 preparation. No secret values were read at any point; secret-bearing files are recorded by name, permissions and variable names only. Raw captures: `evidence/clavis-prep/` (hashed in the evidence manifest).

## Identity and deployment

| Attribute | Value (evidence) |
|---|---|
| Service | Clavis agent, version **0.3.0** (PM2 and both package.json files agree) |
| Repository | `github.com/arinze116/Clavis`, deployed at `/opt/clavis`, git HEAD `a0fd852` (merge PR #28), **working tree clean** — deployed-version correspondence verified |
| Process | PM2 `clavis-agent` (id 0), fork mode, PID 2017, `node --import tsx /opt/clavis/agent/src/index.ts`, cwd `/opt/clavis` |
| Runtime | Node 22.23.4, TypeScript via tsx, NODE_ENV=production, max-memory-restart 300 MB |
| Run-as user | **ubuntu** — the same account that owns every other project and the SSH keys on node1; no dedicated service account, no sandboxing |
| Uptime / restarts | Up 2 days at survey; 0 restarts, 0 unstable restarts |
| Logs | `/var/log/clavis/agent.log` (~30 MB) and `agent-error.log` (~17.6 MB), both **mode 644 (world-readable)**; PM2 logs under `~/.pm2/logs/` |
| Live posture | `NEAR_NETWORK=testnet`, `DRY_RUN_INTENTS=true` — the running agent operates on NEAR testnet with dry-run intents |

## Components (agent/src)

`scheduler.ts`, `trigger.ts`, `anomaly.ts` (execution cycle and guards) · `intents.ts`, `intent-store.ts` (NEAR intents via solver relay) · `payroll.ts`, `payroll-plan-store.ts` · `near.ts` (chain client) · `contract-event-monitor.ts` · `notification-api.ts`, `notification-auth.ts`, `notification-event-store.ts`, `notification-preferences.ts`, `notifications/` (email via Resend, Telegram send) · `telegram-link-poller.ts` (inbound Telegram) · `agent-credentials.ts` (credential file loader) · `config.ts`, `state.ts`, `logger.ts`, `reporter.ts` · `simulate-attack.ts` (an attack-simulation script ships in src; its role is a question for the engagement, §10 of the prep doc). Extensive vitest suites accompany most modules.

## Secrets and credentials (names and handling only)

- Live `agent/.env` (mode 600): API keys for Intents and Resend, Telegram bot token, notification API key. It does **not** contain NEAR_PRIVATE_KEY / SETTLEMENT_PRIVATE_KEY — key material moved to a credentials file (`AGENT_CREDENTIALS_PATH`); `agent-credentials.ts` **enforces** that the file's mode has no group/other bits (`mode & 0o077 == 0`) before parsing.
- **Two dated backups** — `agent/.env.backup.20261103T093300Z` and `.env.backup.20261105T025552Z` (mode 600) — still contain variables named NEAR_PRIVATE_KEY and SETTLEMENT_PRIVATE_KEY, and an `ALLOW_FULL_ACCESS_AGENT` flag absent from the live env.
- **Process environment:** the live process's environment contains variable names from an interactive agent shell — `CODEX_*`, `GITHUB_TOKEN`, `FIGMA_TOKEN`, `AGENTROUTER_API_KEY`, `AGENT_ROUTER_TOKEN` — indicating the production agent was launched from a development/agent session and inherited its environment rather than a curated service environment.
- The `.env.example` family documents an SSH capability (`CLAVIS_AGENT_SSH_*`) and a NEAR AI API (`NEAR_AI_*`); **no SSH or MCP client code was found in the live agent/src** (grep-level negative evidence), and the live env carries no NEAR_AI key.

## Dependencies (agent/package.json)

near-api-js 6.5.1 (pinned), @fastnear/intents ^2.5.0, borsh ^1.0.0, dotenv ^16.4.7, resend ^6.5.2, zod ^4.6.7. Small surface; a registry vulnerability check has not yet been run (listed as a passive method in the engagement prep).

## Data and state

JSON state files under the agent data directory (intent state, notification preferences, event store) per config paths; payroll config and report directories under /opt/clavis. Filesystem reach of the process = the ubuntu account's reach (all projects under /home/ubuntu, ~/.ssh, /opt/clavis).
