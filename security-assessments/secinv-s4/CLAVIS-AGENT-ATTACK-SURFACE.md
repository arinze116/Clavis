# CLAVIS-AGENT-ATTACK-SURFACE.md

Attack surface of the Clavis agent service (node1), from read-only inspection 2026-12-05. Companion to CLAVIS-AGENT-ASSET-INVENTORY.md. Everything here is an observed interface or a labelled inference — hypotheses live in CLAVIS-AGENT-SECURITY-HYPOTHESES.md.

## Network interfaces

| Interface | Binding | Reachable from | Notes |
|---|---|---|---|
| Notification API (node:http) | 127.0.0.1:8787 | localhost; **public internet via nginx** | nginx vhost `notifications.145-241-165-116.sslip.io` proxies exactly two exact-match locations: `= /health` and `= /v1/notifications`; body cap 32k; `limit_req burst=500`. Any other path on that vhost is not proxied to the agent |
| Everything else in the agent | no listener | — | Scheduler/intents/payroll are outbound-only workers |

## Inbound trust boundaries

1. **Internet → nginx → notification API.** Two paths only. Authentication is NEAR signature-based (notification-auth.ts: public-key verification of a signed message carrying a nonce and `issuedAt`; labels distinguish "private payroll authorization" from "notification authorization"), plus a configured API key and an origin allowlist (`NOTIFICATION_ALLOWED_ORIGINS`) with a session TTL. This is the agent's only internet-facing boundary and the engagement's primary surface.
2. **Telegram cloud → telegram-link-poller.** Long-polling with the bot token; code checks `chat.type === "private"` before handling. Telegram messages are untrusted input reaching an agent that can act — the classic injection/impersonation boundary, here via account-linking flows.
3. **NEAR RPC (testnet) → contract-event-monitor → trigger/scheduler.** On-chain events drive agent action; the RPC endpoint is env-configured. Event authenticity rests on the RPC's honesty and the monitor's validation.
4. **Solver relay → intents.** Intent execution depends on an env-configured relay URL and the intents API; responses cross back into agent state.
5. **Resend API** (outbound email) and **Telegram send** — outbound only.

## Execution and privilege surface

- The process runs as **ubuntu** with that account's full reach: every project on node1, `~/.ssh` keys (including access to other systems), the 93 GB ai-vault, Docker via group membership paths. There is no sandbox, seccomp, or dedicated account. **Process compromise ≈ account compromise** — the dominant impact fact of this target.
- Financial capability is real but currently fenced: NEAR testnet + `DRY_RUN_INTENTS=true`. The fence is **two configuration values**; the historical backups show the same deployment previously carried mainnet-shaped key variables and an `ALLOW_FULL_ACCESS_AGENT` flag. What in code enforces dry-run/testnet (config.ts) is a first-order review question.
- Credential file loading has a genuine control (permission-mode enforcement in agent-credentials.ts). Counterweights: world-readable logs (content uninspected — unknown whether secrets or signed payloads appear in them), backup env files retaining key variables, and a process environment inherited from an interactive shell carrying unrelated tokens (GITHUB_TOKEN, FIGMA_TOKEN, AgentRouter keys by name).
- No SSH or MCP client code found in the live source (grep-level). The documented SSH config family (`.env.example`) is not wired into agent/src as far as this inspection can tell — to be confirmed in engagement, not assumed.

## What is NOT surface

The Clavis payroll *application* (frontend/contract dirs) is not the target and not assessed; the agent's payroll *module* is in scope only as part of the agent service's own behaviour. No other node1 service is in scope.
