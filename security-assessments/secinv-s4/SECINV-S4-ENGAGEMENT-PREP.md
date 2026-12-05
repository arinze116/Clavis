# SECINV-S4-ENGAGEMENT-PREP.md — Clavis Agent

Prepared 2026-12-05. **This document replaces the Marketwire preparation in full: Marketwire is withdrawn, and its scope and authorisation do not transfer.** Status: PROPOSED — passive preparation only; **no active testing until the user explicitly approves this scope.**

Companions: `CLAVIS-AGENT-ASSET-INVENTORY.md`, `CLAVIS-AGENT-ATTACK-SURFACE.md`, `CLAVIS-AGENT-SECURITY-HYPOTHESES.md`. Raw preparation evidence: `evidence/clavis-prep/` with hashes in §8.

## 1. Confirmed target identity and ownership evidence

- **Target: the Clavis agent service itself** — PM2 process `clavis-agent` v0.3.0, `node --import tsx /opt/clavis/agent/src/index.ts`, PID 2017 at survey, running as `ubuntu` on node1. Not the Clavis payroll application; the agent is the subject, not a tool.
- **Ownership:** node1 is the user's VPS; /opt/clavis is his deployment of his own repository `github.com/arinze116/Clavis` (git HEAD a0fd852, working tree clean; PM2, root and agent package versions all 0.3.0 — deployed-version correspondence verified by inspection).
- **Live posture (material to risk):** NEAR_NETWORK=testnet, DRY_RUN_INTENTS=true.

## 2. Exact in-scope interfaces and assets

| # | Asset / interface | Access path |
|---|---|---|
| I1 | Notification API via public vhost | `http://notifications.145-241-165-116.sslip.io` — paths `= /health` and `= /v1/notifications` only, exactly as nginx proxies them |
| I2 | Notification API direct | `http://127.0.0.1:8787` on node1 via SSH (same two paths, plus source-enumerated routes for comparison, read-only methods) |
| I3 | Agent source and configuration | /opt/clavis read-only (code review; secret files by name/permissions/variable-names only — **values never**) |
| I4 | Agent logs and state | /var/log/clavis (count-only pattern scans; no excerpts of payload data), state/preference files by hash and metadata |
| I5 | Process and deployment metadata | PM2, /proc, git, docker-equivalent observation of this one service |

Everything else on node1 is out of scope, including the payroll frontend/contract components except where agent/src itself is concerned.

## 3. Primary security hypotheses

Full records in CLAVIS-AGENT-SECURITY-HYPOTHESES.md. In priority order: **H1** process-environment secret inheritance · **H6** financial guardrails resting on two config values · **H2** notification-auth replay/window · **H3** public-path vs API-route exposure mismatch · **H5** blast radius of the everything-account · **H4** backup env key sprawl (validity never to be tested) · **H8** Telegram linking boundary · **H7** world-readable log content · **H9** chain-event trust · **H10** origin/session handling.

## 4. Validation methods — passive and active, separated

**Passive (no requests to the target beyond its public health path; mostly already-authorised inspection class):**
- Source review: config.ts guardrail tracing (H6), notification-auth.ts nonce/freshness logic (H2), API route enumeration (H3), telegram-link-poller link-code lifecycle (H8), event validation (H9), logger redaction review (H7).
- Metadata review: env-file family and rotation timeline (H4), launch-path and PM2 configuration (H1), permission mapping (H5).
- Count-only log pattern scan for key-like strings (H7) — counts and line numbers, never payload excerpts.
- Dependency vulnerability check against the lockfile (registry advisory lookup).

**Active (only after approval; all read-only in effect):**
- Bounded probes of I1/I2: method handling, header/origin behaviour (H10), auth behaviour using **the investigator's own test identity only** — including replay of the investigator's own captured authorisation inside/outside its window (H2).
- Route-surface comparison I1 vs I2 for the source-enumerated routes (H3), GET/HEAD/OPTIONS only.
- No Telegram interaction except, if separately approved in-session, the investigator's own account against the bot's public link flow (H8). No chain transactions of any kind (H9 stays passive).

## 5. Explicit exclusions

No destructive testing · no credential attacks · **no use of any discovered credential or key (including testing whether backup keys remain valid)** · no persistence · no data exfiltration (evidence is metadata, counts and the investigator's own test artefacts) · no state-changing requests (no POST/PUT/DELETE except the notification API's own authenticated test-identity calls if H2 requires one, each pre-noted in evidence) · no transactions on any NEAR network · no changes to production configuration, credentials, services or deployment · no testing of unrelated node1 services or third parties (Telegram/NEAR/Resend platforms themselves are never targets) · no reading of secret values.

## 6. Limits

≤**1 request/second**, ≤**150 active requests total**, **single session ≤90 minutes**, concurrency 1, GET/HEAD/OPTIONS only (plus the single pre-noted H2 exception class). The investigator's own test identity is the only identity used.

## 7. Health baseline and abort thresholds

Baseline in the first 10 minutes: PM2 status/restarts (0 at survey), `GET /health` via I1 ×5, agent-error.log size and growth rate, hashes of the agent's state/preference files, container-equivalent process CPU/memory snapshot.

| Signal | Abort threshold |
|---|---|
| Agent availability | 2 consecutive /health failures via I1 |
| Process stability | PM2 restart count increases, or process exits |
| Error behaviour | agent-error.log grows >1 MB in any 5-min window, or new fatal-class entries appear |
| Resources | CPU >80% sustained 2 samples, or memory >2× baseline (PM2's own 300 MB restart cap noted) |
| State integrity | **Any in-scope state/preference file hash changes** that the session's own pre-noted requests cannot explain → abort (the engagement must not mutate the agent) |
| Evidence integrity | EvidenceStore chain verification fails → abort and preserve |
| User stop | At any time, for any reason, immediate |

## 8. Evidence collection and integrity

All artefacts into an EvidenceStore document (`evidence/clavis-s4-evidence.json`), chain verified at start and end; preparation evidence already preserved under `evidence/clavis-prep/`:

| File | SHA-256 |
|---|---|
| 01-process.txt | (see manifest below) |
| 02-deployment.txt | (see manifest below) |
| 03-surface.txt | (see manifest below) |
| 04-code.txt | (see manifest below) |

Full manifest with hashes is appended to this document's evidence record and reproduced in the delivery report. Raw request/response pairs for every active probe are preserved; **every candidate finding is independently reproduced before confirmation**; secret values are never captured — if a response appears to contain one, capture stops, the artefact is quarantined, and the user is informed.

## 9. Rollback and recovery

The engagement makes **no changes** — there is nothing to roll back by design. If health thresholds trip: traffic stops; the agent is left exactly as found; any recovery action (e.g. a PM2 restart) is the **user's** to take or delegate explicitly. Pre-session state-file hashes (§7) provide the proof of non-mutation, and the post-session hash comparison is part of the final report. If a pre-noted H2 test-identity call creates a test artefact (e.g. a notification preference for the test identity), it is enumerated in the report for the user to remove.

## 10. Residual risks and unresolved questions

- **simulate-attack.ts** ships in agent/src — its purpose and whether it is reachable in production is unresolved (code review will answer; if it is live-reachable it becomes a primary hypothesis).
- **Log content** is uninspected: H7 could range from nil to serious; the count-only scan is designed to bound it without reading payloads.
- **Backup-key rotation status** is unknown and will remain so (validity testing excluded); the recommendation may be rotation regardless — cheap insurance, user's call.
- **ALLOW_FULL_ACCESS_AGENT** appears only in backup configs; its semantics in code are unresolved until config review.
- The **AI/SSH config families** (.env.example) appear unwired in the live agent build (grep-level negative); code review must confirm rather than assume.
- The agent's **financial fence is configuration**: the engagement can verify what code enforces today; it cannot make a future config flip safe. That is a design observation for the report, not a testable finding.
- node1 disk ~87%: the engagement writes nothing to node1 beyond normal logs.

## Readiness assessment

**Ready for scope approval, with no blockers to the passive stage and one gating item for the active stage:** the H2 replay validation needs a test identity the investigator controls (a NEAR testnet keypair created for this engagement, or one the user designates) — creating it is itself a credential-generation act, so it happens only with the user's say-so, inside the approval. Everything else — inventory, surface, hypotheses, thresholds, evidence plumbing — is complete. The engagement is **not** authorised until the user approves this document.
