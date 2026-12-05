# SECINV-S4-STAGE-A-REPORT.md — Clavis Agent Passive Assessment

Executed 2026-12-05 under the user's explicit Stage A authorisation, within SECINV-S4-ENGAGEMENT-PREP-V2.md as corrected by SECINV-S4-SCOPE-ADDENDUM-V3.md. **Stage B was not performed and remains unauthorised.** Evidence: `evidence/clavis-s4-evidence.json` (hash-chained, verified at start and end) and raw captures in `evidence/clavis-stagea/` (manifest §7). No HTTP requests were made to the agent; no secret values were read (platform redaction markers appear in two captures where a config *reference* matched a sensitive pattern — no value reached the evidence); no files, permissions, processes or state were modified; inspection stayed inside the V3 path boundary.

## 1. Headline

The Clavis agent's **application-layer guardrails are unusually strong** — several hypotheses were refuted by code that goes beyond the preparation's expectations (on-chain restricted-key self-verification at startup, single-use signed authorisations, settlement capability removed rather than flagged off). The confirmed findings are concentrated in the **operational envelope around the code**: the launch environment, backup files, log permissions, and one misleading dead config value.

## 2. Hypothesis dispositions

| # | Hypothesis | Disposition | Basis |
|---|---|---|---|
| H1 | Process-environment secret inheritance | **CONFIRMED** (finding F1) | /proc env names + ecosystem config comparison |
| H2 | Notification-auth replay/window abuse | **REFUTED** (source level) | Single-use authorisation store, 5-min freshness, in-flight guard, action/payload/recipient binding |
| H3 | Public-path vs route exposure mismatch | **REFUTED** as hidden surface; reframed as F3 | Server has exactly 2 routes; nginx proxies exactly those 2 |
| H4 | Backup env files retain live-grade keys | **CONFIRMED as hygiene finding** (F2), validity untested by design | Files exist (names/metadata); code mitigations verified |
| H5 | Blast radius of the everything-account | **CONFIRMED as architectural condition** (F4) | Run-as identity + ownership within boundary |
| H6 | Safety rests on two config values | **REFUTED**; correction issued as F5 | Guardrails are code-level (below); DRY_RUN_INTENTS is dead config |
| H7 | Logs carry sensitive payloads | **REFUTED** for all machine-recognisable secret formats; sub-point unresolved | Count-only scans: every key/token format count = 0 |
| H8 | Telegram linking weakness | **REFUTED** (source level) | Codes stored as SHA-256 hashes with expiry; private-chat gate; single-use authorisation machinery |
| H9 | Chain-event trust | **REFUTED for fund impact; residual noted** | Monitor drives notifications only; payments require contract state + restricted key |
| H10 | Origin/session handling | **REFUTED** (source level) | Mandatory non-empty origin allowlist; sessions issued post-authorisation, revoked on change, TTL-bound |

"Refuted (source level)" means the code, read carefully, implements the control correctly. Behavioural confirmation is Stage B's business and was not performed.

## 3. Confirmed findings

**F1 — Production agent process carries unrelated credentials in its environment. Severity: Moderate. Confidence: High (directly observed).**
The live process environment contains GITHUB_TOKEN, FIGMA_TOKEN, AGENTROUTER_API_KEY and CODEX_* variables. The curated launch definition (`ecosystem.config.cjs`: `env_file: agent/.env` plus three variables) would not supply them — the running instance inherited the environment of an interactive agent shell at launch, and PM2 preserves it. The agent's config parser ignores unknown variables, so they are inert to the application — but they are present in the process's memory and `/proc/<pid>/environ` (readable by the same user), and any future code execution or environment disclosure in this process reaches unrelated services. *Remediation (not implemented):* restart the agent from the ecosystem definition in a clean shell (or via a systemd unit with an explicit environment), and adopt a rule that production services are never launched from interactive agent sessions.

**F2 — Backup .env files retain key variables. Severity: Low–Moderate. Confidence: High (existence); key validity deliberately untested.**
Two November backups contain NEAR_PRIVATE_KEY / SETTLEMENT_PRIVATE_KEY variables (mode 600). Verified mitigations: current code **refuses to start** if SETTLEMENT_* variables are set, hard-rejects ALLOW_FULL_ACCESS_AGENT, and aborts startup unless its on-chain key is a restricted FunctionCall key — so the backups cannot simply be restored into a working full-access agent. The residual risk is the files themselves: a NEAR private key in a file is usable by any tool, outside this codebase's guards. *Remediation:* confirm the credentials file is the sole live source, rotate the agent account's keys if there is any doubt, and delete or offline-archive the backups.

**F3 — Bearer API key is the single outer gate to a payroll-capable API on a public path. Severity: Observation (design), priority Moderate for custody practice.**
`POST /v1/notifications` is reachable from the internet (via the nginx vhost) and gated first by one bearer key. Behind it, per-action NEAR-signed authorisations with on-chain owner checks are strong (H2) — the design is defensible. The operational consequence: that key's custody and rotation deserve explicit treatment. It resides in `agent/.env` (600). *Recommendation:* document a rotation procedure; confirm the key is unique to this service (not verifiable within the Stage A boundary).

**F4 — Agent runs as the everything-account. Severity: Contextual (impact multiplier). Confidence: High.**
The process runs as `ubuntu`, owner of the agent's tree and of the node's other workloads. Within the V3 boundary this assessment did not inspect other projects or key material; the finding rests on the run-as identity itself. Any compromise of this process inherits the account's full reach. *Recommendation:* a dedicated service user with access only to /opt/clavis and its logs — a deployment change for the user to schedule, weighing it against the agent's legitimate needs.

**F5 — Dead safety configuration misleads operators. Severity: Low. Confidence: High (grep-verified absence).**
`DRY_RUN_INTENTS=true` is set in the live .env, but **no code reads DRY_RUN_INTENTS** (zero references in src). The actual protection is stronger — `IntentClient.submit()` unconditionally throws and preflight hard-rejects cross-chain/split settlement — but an operator could reasonably believe the flag is load-bearing, or flip it expecting an effect. The config schema also tolerates unknown variables silently, so dead config accumulates invisibly. *Remediation:* remove the dead variable (or implement it), and consider warning on unrecognised env keys at startup.

**F6 — World-readable service logs. Severity: Low. Confidence: High.**
`agent.log` (~30 MB) and `agent-error.log` (~17.7 MB) are mode 644 on a multi-service host. H7's scans found no secret material in them (below), so this is hygiene, not exposure: operational details (account IDs, payment metadata) are readable by any local account. *Remediation:* 640 with group-restricted access at next logrotate touch.

## 4. What the guardrails actually are (positive assurance, evidence-based)

- **Testnet is a type, not a setting:** `NEAR_NETWORK` is `z.literal("testnet")`; the RPC URL is refined against an allowlist of testnet RPC hostnames; the factory contract ID must end in `.testnet`.
- **Startup refuses dangerous key postures:** FullAccess agent keys are rejected after an on-chain lookup of the key's actual permissions (`assertRestrictedAgentAccessKey` — the key must be FunctionCall, single method `request_payment`, single contract); SETTLEMENT_* env vars abort startup; ALLOW_FULL_ACCESS_AGENT aborts startup; the notification API refuses to start without an API key or with an empty origin allowlist.
- **Authorisations are single-use:** processed-authorisation IDs (account + nonce) are persisted and rejected on reuse (409), with an in-flight duplicate guard; signatures are NEP-413, bound to action, payload, recipient (the factory contract) and origin, with a 5-minute freshness window; payroll actions additionally require the caller to be the payroll contract's owner, verified on-chain; per-account rate limits separate payroll from linking actions.
- **Credential file discipline:** contract-scoped entries, duplicates rejected, file mode must have no group/other bits or loading throws.
- **Telegram pairing codes** are stored as SHA-256 hashes with expiry; the poller ignores non-private chats.
- **Dependencies:** 163 production dependencies in the lockfile tree; npm audit reports **0 critical, 0 high**, 1 moderate (terser sourcemap disclosure — transitive build tooling, fix available), 11 low.

## 5. H7 detail (count-only, no content read)

Both logs scanned for: `ed25519:` (0), PEM private-key blocks (0), bearer-token patterns (0), Telegram bot-token pattern (0), `sessionToken` (0), `api_key` (0). The string `PRIVATE_KEY` appears on 10 lines in each file — consistent with the guardrail error messages verified in source (the settlement/full-access rejections); because Stage A is count-only, the exact content of those 10 lines is recorded as **unresolved by design**, with the strong circumstantial reading above. Counts for two generic patterns (the words "password"/"secret") were masked by the platform's output redaction and are not reported.

## 6. State integrity baseline (hash-only)

SHA-256 recorded for the credentials file, payroll config and plan store, contract state, notification events, intent state, notification preferences and the live .env (values in the evidence manifest). The agent was observed healthy throughout (PM2: online, 0 restarts, uptime 2 days — unchanged from preparation).

## 7. Evidence and integrity

Raw captures `evidence/clavis-stagea/01–09` (index/config/credentials+auth/notification-api/intents/guards/hashes+logs/dependencies) — see `MANIFEST-STAGE-A.sha256`. EvidenceStore `evidence/clavis-s4-evidence.json` chain verified at open and at close. V1, V2, V3 and all preparation evidence are unchanged (their manifest hashes re-verify).

## 8. Limitations and items requiring separate approval

- All dispositions are **source-and-metadata level**; no behavioural claim is made. Stage B (unauthorised) is where auth behaviour, rate limiting and error handling would be verified against the running service.
- The 10 `PRIVATE_KEY`-mention log lines were not read (count-only rule) — reading them is a one-line approval if wanted.
- Backup-key validity was not and will not be tested under this engagement.
- Bearer-key uniqueness across services could not be checked within the boundary.
- Whether any *other* process on node1 reads the world-readable logs is outside the boundary.

## 9. Prioritised remediation plan (recommendations only — nothing implemented)

1. **F1:** relaunch the agent from its ecosystem definition in a clean environment; bar production launches from interactive shells. (Highest value-to-effort.)
2. **F2:** rotate the agent account's credentials if any doubt exists; remove or offline-archive the backup .env files.
3. **F3:** write down the notification API key's rotation procedure; verify uniqueness.
4. **F5:** delete the dead DRY_RUN_INTENTS variable; add a startup warning for unrecognised env keys.
5. **F6:** tighten log permissions to 640 at the next rotation.
6. **F4:** schedule the dedicated-service-user migration as a deliberate deployment change.
