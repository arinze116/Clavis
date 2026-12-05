# CLAVIS-AGENT-SECURITY-HYPOTHESES.md

Hypotheses for the SECINV S4 Clavis engagement — **hypotheses, not findings**. Each follows the SECINV record discipline: observation, why it matters, candidate class, evidence in hand, alternative explanations, and the validation the authorised engagement would run. Nothing here has been actively tested.

**H1 — Process-environment secret inheritance.**
Observation: the live agent's environment contains unrelated token names (GITHUB_TOKEN, FIGMA_TOKEN, AGENTROUTER_API_KEY, CODEX_*). Class: secret exposure / lateral movement. Evidence: /proc environment variable *names* (values never read). Alternatives: PM2 may have been deliberately started from that shell once and the vars are inert leftovers the code never reads. Validation (passive): launch-path review (ecosystem config, PM2 dump names), code grep for process.env reads beyond config. If confirmed, any agent code execution or env disclosure reaches unrelated services.

**H2 — Notification API authorisation replay or window abuse.**
Observation: signature auth uses a nonce + issuedAt; a session TTL exists in config. Class: authentication boundary. Evidence: notification-auth.ts structure. Alternatives: nonce may be single-use server-side and the freshness window tight — in which case the hypothesis is refuted by code + probe. Validation (active, read-only): replay a legitimately captured own-authorisation within and beyond the window; check nonce reuse handling. Uses only the investigator's own test identity.

**H3 — Public-path overexposure.**
Observation: nginx proxies exactly = /health and = /v1/notifications; the API server itself routes more (route table not yet enumerated). Class: exposure mismatch. Evidence: vhost block; notification-api.ts has method/url dispatch beyond /health. Alternatives: the API may itself restrict by path/host correctly. Validation (passive + bounded active): enumerate the API's own routes from source; probe the two public paths for method/parameter behaviour differences vs localhost.

**H4 — Backup env files retain live-grade key material.**
Observation: two November backups in agent/ contain NEAR_PRIVATE_KEY / SETTLEMENT_PRIVATE_KEY variable names at mode 600. Class: secret sprawl. Evidence: file listing + variable names. Alternatives: the keys may be rotated/dead (the live env moved to a credentials file — possibly precisely because of rotation). Validation (passive only): file metadata and rotation timeline from git/docs. **Whether the keys remain valid will not be tested — that is credential use, excluded by scope.**

**H5 — Blast radius: agent runs as the everything-account.**
Observation: process user is ubuntu; no sandbox or dedicated account. Class: privilege architecture. Evidence: ps/PM2 + account reach. Alternatives: none for the fact itself; the question is whether compensating controls exist (none observed). Validation (passive): permission mapping — what the agent's data/credential paths allow, and what ubuntu can reach that the agent has no need of (SSH keys, Docker, other projects' env files).

**H6 — Safety posture rests on two config values.**
Observation: testnet + DRY_RUN_INTENTS=true are the financial fence; history shows mainnet-shaped config existed. Class: guardrail integrity. Evidence: config values; backup env names (incl. ALLOW_FULL_ACCESS_AGENT in backups only). Alternatives: code may hard-enforce dry-run on testnet or refuse mainnet without extra flags. Validation (passive): config.ts and intents.ts code review — trace every path from config to a signed transaction.

**H7 — World-readable logs may carry sensitive payloads.**
Observation: agent.log (~30 MB) and agent-error.log (~17.6 MB) are mode 644 on a multi-service box. Class: information disclosure. Evidence: permissions and sizes only — content deliberately not inspected during preparation. Alternatives: the logger may redact rigorously. Validation (passive, count-only): pattern-count scan for key-like strings (counts and line numbers, not excerpts) under the engagement.

**H8 — Telegram linking boundary.**
Observation: telegram-link-poller accepts private-chat messages and drives account linking. Class: impersonation / session fixation at the link step. Evidence: poller structure (private-chat check present at the gate). Alternatives: link codes may be high-entropy, single-use and short-lived — refuting by code. Validation (passive code review first; any active step uses only the investigator's own Telegram account and is separately noted).

**H9 — Chain-event trust.**
Observation: contract events from an env-configured RPC drive triggers. Class: unauthenticated input to execution. Evidence: monitor/trigger structure. Alternatives: events may be verified against contract state independently. Validation (passive): code review of event validation; no testnet transactions under this engagement without a separate authorisation line.

**H10 — Origin/session handling on the notification API.**
Observation: config carries NOTIFICATION_ALLOWED_ORIGINS and a session TTL; the example family includes an allow-originless-requests flag (for a different API in the same codebase). Class: cross-origin / session boundary. Evidence: config names. Alternatives: defaults may be strict. Validation (active, read-only): origin-header probes against the two public paths with the investigator's own identity only.
