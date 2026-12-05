# CLAVIS-FINAL-SECURITY-CLOSURE-INDEX.md — Consolidated Closure Record

The single index to the complete Clavis SECINV S4 programme: investigation, findings, remediation and verification. Published in the Clavis repository's `security-assessments/secinv-s4/` alongside every referenced report. Evidence chain: `evidence/clavis-s4-evidence.json`, **final version 9, chain verified**; per-phase SHA-256 manifests (V1, V3, STAGE-A, REMEDIATION, F1, F2, F2-REMOVAL, CLOSURE, F3-COMPLETION) all re-verified at closure.

## Findings, root causes, remediations, verifications

| # | Finding (severity) | Root cause | Remediation | Verification |
|---|---|---|---|---|
| F1 | Process-environment secret inheritance (Moderate) | PM2 inherited the operator shell's full environment at first launch; unrelated credentials (GitHub, Figma, AgentRouter, CODEX family, duplicated Telegram) sat in the agent's exec env | Clean relaunch under an allowlist environment; `pm2 save` persisted the clean definition (report: `SECINV-S4-F1-IMPLEMENTATION-REPORT.md`) | Env names 100 → 54 at relaunch; re-verified after F4 (55 names, zero foreign credentials); startup self-checks pass |
| F2 | Backup .env key sprawl (Low–Moderate hygiene) | Two November backup .env files duplicated still-live API credentials; the NEAR key question required on-chain resolution | Key investigation first (public identifiers only — `SECINV-S4-F2-KEY-PERMISSION-REPORT.md`), then owner-approved shredding of both files by exact path (report: `SECINV-S4-F2-BACKUP-REMOVAL-REPORT.md`) | On-chain: the FullAccess key that existed 2026-11-05 was deleted by 2026-11-11; the account holds only the restricted FunctionCall key — rotation unnecessary and impossible for the deleted key. Post-removal: paths absent, active .env hash unchanged, agent undisturbed |
| F3 | Notification bearer-key custody (Observation; custody priority Moderate) | A single static bearer key is the outer gate to a payroll-capable API, held by one presenter, with no rotation history | Coordinated rotation (report: `SECINV-S4-F3-ROTATION-REPORT.md`): presenter inventory established (Vercel server-side route via SSH tunnel), Vercel env updated + redeployed, agent-side key updated on owner confirmation, staging artefacts shredded | Gate probes: new key passes (400 at action validation, nothing dispatched); superseded key 401; fabricated key 401. Key exists only in the Vercel env var and the agent .env |
| F4 | Agent ran as the general-purpose `ubuntu` account (context multiplier) | Original deployment used the operator account and its PM2 daemon | Migration to a dedicated `clavis` system account (uid 984, no password, no SSH keys) owning /opt/clavis and /var/log/clavis, under its own PM2 daemon | Process owner `clavis`; startup verifies testnet + `keyMode: restricted`; process environment no longer readable by `ubuntu`; cycles completing. Operational rule recorded: manage via `sudo -u clavis pm2 …` from /opt/clavis |
| F5 | Dead configuration and stale build artefacts (Low) | `DRY_RUN_INTENTS` config outlived its code path; an unreferenced `dist/` build tree lingered beside the tsx-run source | Removed the dead variable from the live .env and the stale `dist/` tree, with a rollback snapshot preserved on node1 | Zero references remain in the live tree; the running application (tsx from source) is unaffected |
| F6 | World-readable logs (Low) | Log files created mode 644 under /var/log/clavis | Permissions restricted to 640 (owner `clavis`); logrotate policy installed (weekly + 10 MB maxsize, rotate 8, compress, copytruncate) | Modes verified; logrotate configuration debug-verified; application logging confirmed live afterwards |

Stage reports: engagement preparation V1–V3 (`SECINV-S4-ENGAGEMENT-PREP*.md`, `SECINV-S4-SCOPE-ADDENDUM-V3.md`), Stage A passive assessment (`SECINV-S4-STAGE-A-REPORT.md`), Stage B active validation (`SECINV-S4-STAGE-B-REPORT.md`), remediation plan and completion report (`SECINV-S4-REMEDIATION-PLAN.md`, `SECINV-S4-REMEDIATION-COMPLETION-REPORT.md`).

## Live state at closure (verified 2026-12-06)

- Clavis agent **online** under the dedicated `clavis` account, 0 unexpected restarts, notification API listening on localhost:8787, scheduler cycles completing.
- **Restricted NEAR FunctionCall permissions remain enforced**: startup connects with `keyMode: restricted` (application refuses full-access/settlement overrides in code), and the F2 on-chain record shows the account's only key is the FunctionCall key to `clavis.testnet` `request_payment` with a limited allowance.
- No unrelated VPS service was modified at any point in the programme (verified against PM2/Docker inventories at closure).

## Limitations — read with the record

- **Stage B external reachability:** the public leg of the notification API proved unreachable from three independent vantages (node1 hairpin, egress proxy, cloud browser) because the cloud network layer does not admit the port in practice. The I1 request set was therefore executed through the identical nginx vhost chain via localhost with the production Host header. Conclusions about the public path are accordingly about *practical* unreachability from the tested vantages, not a proof that no network path exists.
- **F6:** the logrotate policy is installed and debug-verified; the first scheduled rotation had not yet occurred at closure.
- **F3:** end-to-end presenter verification rests on the agent-side gate probes plus the tunnel architecture (the presenter's tunnel terminates at the same verified localhost API); no organic presenter call had occurred by closure.
- **Secure erasure (F2):** the filesystem is copy-on-write; shredding is best-effort and residual historical blocks cannot be excluded — mitigated by the on-chain fact that the principal key in those files no longer exists.
- **Positive key assignment (F2):** that the backup NEAR key *was* the deleted FullAccess key is a well-supported inference (its public half was never derived, per the authorisation); the security conclusion does not depend on it.

## Verified evidence vs reported conclusions

**Verified evidence** (hash-chained or independently checkable): all file hashes, metadata and permission records; the on-chain key list and its history (NEAR RPC, archival); Stage B request/response records against pre-registered expectations with byte-identical state hashes; process ownership, environment inventories and startup records; the gate-probe results for F3. **Reported conclusions** (judgements resting on that evidence): severity ratings; the F3 custody-priority assessment; the practical-unreachability characterisation; the S5 evaluation in `SECINV-S5-CLAVIS-EVIDENCE-ASSESSMENT.md`. Where a statement is an inference, the underlying report says so.
