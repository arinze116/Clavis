# SECINV-S4-ENGAGEMENT-PREP.md — Clavis Agent · VERSION 2

Revised 2026-12-05 per the user's six mandated corrections. **Version 1 is preserved unchanged** (MUSE repository commit e5b576f; GitHub `security-assessments/secinv-s4/`). This version supersedes v1 for authorisation purposes. Status: **Stage A proposed, awaiting its gate; Stage B unauthorised.**

## Change log (v1 → v2)

1. **H2 reclassified passive.** Source review for this revision established that the only authenticated surface — `POST /v1/notifications` — is an action-dispatch endpoint whose actions issue sessions, send email, create/cancel Telegram pairings, mutate notification preferences **and mutate payroll plan state** (sync_payroll_plan, upsert/remove_payroll_recipient, reconcile_payroll_operation). It is not read-only. All authenticated-call validation is removed from the active stage; H2 proceeds by code review only until a separate, action-level approval exists.
2. **Route inventory completed and frozen** (§2): exactly two routes exist in the server. No dynamic expansion is permitted.
3. **Preparation correction:** v1 described the API as notifications-only. It is also a payroll-plan control channel (bearer API key at the gate; per-action NEAR-signed authorisation inside handlers). The hypotheses are unchanged in identity; H2/H3's weight increases.
4. **Test identity:** Stage B as revised needs **no identity at all**. Any future authenticated stage first asks the user to designate an existing identity; keypair generation, production keys and backup-key validity testing each require their own explicit approval and are not requested here.
5. **H5 boundary fixed to exact paths** (§5). Nothing outside them will be inspected; broader metadata analysis, if ever needed, will be proposed separately with its own paths.
6. **Request budget clarified** (§6): the ceiling counts every target-directed request — baseline, public, localhost, retries and failures alike.
7. **H2 state handling specified** (§7) as a protocol for any future authenticated stage, since none is authorised now.
8. **Engagement split into two independently gated stages** (§8, §9).

## 1. Target identity and ownership

Unchanged from v1 §1: the Clavis agent service (PM2 `clavis-agent` v0.3.0, /opt/clavis, repo arinze116/Clavis @ a0fd852 as deployed), the user's own service on his own VPS. Live posture: NEAR testnet, DRY_RUN_INTENTS=true.

## 2. Exact route and method inventory (complete, from source)

The server (`agent/src/notification-api.ts`, node:http) implements exactly:

| Route | Method | Auth | Behaviour |
|---|---|---|---|
| `/health` | GET | none | 200 `{ok: true}` |
| `/v1/notifications` | POST | Bearer API key (constant-time compare; 401 before action dispatch), then per-action NEAR-signed authorisation inside handlers | Action dispatch (below) |
| anything else | any | — | 404 |

Actions on `POST /v1/notifications` (frozen list; all are **state-changing or delivery-triggering** unless marked read): `begin_email_link` (creates challenge, **sends verification email**), `confirm_email_link`, `begin_telegram_link` (creates pairing), `telegram_link_status` (read), `cancel_telegram_link`, `unlink_notification_channel`, `sync_payroll_plan`, `upsert_payroll_recipient`, `remove_payroll_recipient`, `reconcile_payroll_operation`, `transaction_event`.

Public reachability is narrower than the server's surface: nginx proxies only `= /health` and `= /v1/notifications` on the notifications vhost. Localhost (127.0.0.1:8787) reaches the same two routes — there are no additional routes to find, which closes H3's enumeration question at the source level; H3's remaining content is the public-vs-localhost behavioural comparison of these two routes only.

## 3. Hypotheses (status under this revision)

H1 env inheritance — passive (launch-path/config review). **H2 auth/session/replay — PASSIVE ONLY** (code review of notification-auth.ts and handler authorisation; no authenticated calls). H3 exposure comparison — active part limited to §9's read-only probes of the two routes. H4 backup-key sprawl — passive (metadata/rotation timeline; validity never tested). H5 blast radius — passive, within §5's boundary. H6 guardrails — passive (code tracing). H7 log content — passive, count-only. H8 Telegram linking — passive (code review of the poller and pairing lifecycle). H9 chain-event trust — passive. H10 origin/session handling — passive review + the /health origin probes in §9.

## 4. Stage A — Passive S4 (proposed; requires the user's gate)

Source and configuration review (auth logic, session issuance/TTL, guardrail tracing in config/intents, logger redaction, route/action semantics), process and deployment metadata, permission analysis within §5, count-only log pattern scans (counts and line numbers only), dependency advisory check against the lockfile. **No HTTP requests to the agent's interfaces, no credential use, no identity generation.** Host metadata is collected via SSH and enumerated in the evidence; it is not counted against the request budget because it is not target-directed traffic — every item is nevertheless logged.

## 5. H5 permission-analysis boundary (exact)

In scope, metadata only (names, modes, owners, sizes — never contents of secret-bearing files):
- `/opt/clavis/` tree (the agent's own deployment)
- the agent's configured data, credentials, preferences and state paths **as recorded in its own config**, metadata only
- `/var/log/clavis/` (metadata; count-only scans per Stage A)
- PM2 metadata for the `clavis-agent` process only

Explicitly out: `~/.ssh` and any key material, `~/ai-vault`, other projects' directories, other services' files or volumes, other users' data. Anything broader requires a separate proposal naming its exact paths.

## 6. Limits and request budget (Stage B)

**150 target-directed requests total, all-inclusive**: baseline health checks, public-vhost probes, localhost probes, retries, and failed/errored requests all count. ≤1 request/second, concurrency 1, single session ≤90 minutes. A running counter is kept in the evidence; the session stops at 150 regardless of progress.

## 7. H2 state-handling protocol (for any future authenticated stage — none authorised)

Should authenticated actions ever be approved, per action and in advance: exact method/path/body format, maximum calls, expected side effects enumerated from source, and cleanup. Artefacts are identified by the test accountId in the store files; a pre-session hash inventory of the store files is taken; cleanup uses the API's own inverse actions (cancel pairing, unlink channel) plus session expiry by TTL; a post-session hash diff is reported, and **no production record is touched** — the test identity's records only. Until such an approval exists, this section is a protocol on paper and H2 remains passive.

## 8. Stage A execution outline

Gate → evidence store opened, chain verified → source review in the order H6, H2, H8, H9, H3(source side), H10(code side) → H1 launch-path review → H5 within §5 → H7 count-only scan → dependency advisories → H4 timeline → Stage A report with per-hypothesis dispositions (confirmed/refuted/abstained at the *code-and-metadata* level, labelled as such — passive confirmation is weaker than behavioural confirmation and will be worded that way).

## 9. Stage B — Active S4 (UNAUTHORISED; corrected exact scope for future approval)

Permitted probes, exhaustively: `GET /health` via I1 and I2 (baseline + behaviour); method/path probes against the two routes (GET/POST mismatches → expect 404); **unauthenticated** `POST /v1/notifications` with absent and with deliberately invalid bearer tokens (expect 401, no dispatch — a maximum of 6 such calls); origin-header variations on `GET /health`. No authenticated calls, no action dispatch, no Telegram interaction, no chain transactions. Health thresholds and abort conditions as in v1 §7, with the budget rule of §6 above. Any expansion — any route, method, action or identity — is a new scope requiring new approval.

## 10. Evidence, rollback, residual risks

Evidence and integrity as v1 §8 (EvidenceStore, chain verified at start/end; this revision's source captures preserved as `evidence/clavis-prep/05-h2-routes.txt` and `06-h2-actions.txt`, appended to the manifest record — v1's manifest and files untouched). Rollback: the engagement changes nothing; recovery actions remain the user's. Residual risks and unresolved questions as v1 §10, plus: the payroll-plan actions reachable through the notification API mean the bearer key's custody is a higher-value question than v1 assessed — where NOTIFICATION_API_KEY is stored and who/what else presents it belongs in Stage A's review list.
