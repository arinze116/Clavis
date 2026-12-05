# SECINV-S4-REMEDIATION-COMPLETION-REPORT.md — Clavis Agent Findings F1–F6

Completion report for the remediation programme flowing from the SECINV S4 Stage A assessment of the Clavis agent, executed under the user's staged approvals (F1 and F2 separately approved 2026-12-05; F3–F6 under the master directive of 2026-12-06). All changes were made on node1 to the Clavis deployment only; no unrelated application or service was modified.

## Final status by finding

| Finding | Status | Evidence |
|---|---|---|
| F1 — Inherited process environment (Moderate) | **CLOSED** (2026-12-05) | Relaunched under an allowlist environment: 100 → 54 variable names; unrelated credentials (GitHub, Figma, AgentRouter ×2, CODEX_*) and duplicated Telegram credentials removed from the exec environment; no file changed. `SECINV-S4-F1-IMPLEMENTATION-REPORT.md` |
| F2 — Backup .env key sprawl (Low–Moderate) | **CLOSED** (2026-12-06) | On-chain investigation proved the era's FullAccess key was deleted by 2026-11-11 and the account is restricted-key-only; rotation unnecessary and impossible for the deleted key. Both backup files then removed by exact path (`shred -u`) after full pre-checks. `SECINV-S4-F2-KEY-PERMISSION-REPORT.md`, `SECINV-S4-F2-BACKUP-REMOVAL-REPORT.md` |
| F3 — Bearer-key custody (Observation) | **INVENTORY COMPLETE — ROTATION BLOCKED (off-box presenter)** | See §1 below |
| F4 — Runs as `ubuntu` (Contextual) | **CLOSED** (2026-12-06) | Migrated to a dedicated `clavis` service account; see §2 |
| F5 — Dead `DRY_RUN_INTENTS` + stale `dist/` (Low) | **CLOSED** (2026-12-06) | Variable removed from the live .env (its only remaining live occurrence; zero references anywhere in the live tree afterwards); stale `dist/` build tree removed after confirming the running tsx application does not reference it; both preserved in a rollback snapshot first |
| F6 — World-readable, unrotated logs (Low) | **CLOSED** (2026-12-06) | Both Clavis logs now mode 640 under the service account; `/etc/logrotate.d/clavis` installed (weekly + 10 MB maxsize, 8 rotations, compress, copytruncate, `su clavis clavis`) and debug-verified; application logging verified live afterwards |

## 1. F3 — presenter inventory and the rotation block

Tracing (code, nginx, deployment scripts, cross-project search) established the complete presenter picture:

- **Production presenter:** the frontend's server-side API route (`frontend/api/notifications.ts`, deployed on **Vercel** — `vercel.json` present, no on-box frontend service). It reads the key as `CLAVIS_AGENT_API_KEY` from the Vercel project's environment and presents it as a Bearer token, reaching the agent via the public URL or an SSH tunnel (both supported in its code).
- **Verifier:** the agent itself (`NOTIFICATION_API_KEY` in `agent/.env`, mode 600).
- **Confirmed non-presenters:** nginx (pass-through proxy, no header injection — verified in the vhost source); `scripts/vps-notifications.sh` (the deployment script that *generates* the vhost; holds no key); the browser frontend (never holds the key — only the API URL is public, by design).

**Rotation was not executed**, under the master directive's own condition ("Rotate only when the presenter inventory is complete and continuity can be maintained… do not invalidate a legitimate integration through an incomplete rotation"). The inventory is complete, but continuity cannot be maintained from this boundary: the production key copy lives in the **Vercel environment**, which cannot be updated or verified from node1, and the agent's code compares against a single key with no dual-key overlap — rotating only the server side would break the production notification integration with certainty. **Documented rotation procedure (for a coordinated user action, ~minutes):** (1) generate the new key; (2) set `CLAVIS_AGENT_API_KEY` to it in the Vercel project and redeploy; (3) update `NOTIFICATION_API_KEY` in `agent/.env` and restart the agent (`sudo -u clavis pm2 restart clavis-agent` from `/opt/clavis`); (4) verify a legitimate notification-preferences call succeeds and the old key returns 401. Steps 2–3 in either order produce a brief 401 window for the lagging side; there is no zero-downtime path without a code change to support dual keys (recorded as a recommendation, not implemented). **Recovery:** restore the prior value in both places from the user's own vault.

## 2. F4 — migration record

A dedicated system user `clavis` (uid 984, no password, no SSH keys) now owns `/opt/clavis` and `/var/log/clavis` and runs the agent under its own PM2 daemon (`/home/clavis/.pm2`, dump saved). The ubuntu PM2 entry was deleted and its dump re-saved, so the agent exists under exactly one manager. The clean-environment property from F1 was preserved (55 names, zero foreign credentials; the process environment is also no longer readable by the ubuntu account). Startup under the new owner verified: `agent.started` on testnet, `agent.contract_connected` with `keyMode: restricted`, scheduler cycles completing, port 8787 listening. **Operational changes to note:** agent management is now `sudo -u clavis pm2 …` **run from `/opt/clavis`** — the working directory matters (see incident note); git operations on the repo as ubuntu will meet git's ownership check (use `sudo -u clavis git …` or a safe.directory entry). **Incident note, recorded honestly:** the first start attempts under the new user failed with PM2 `spawn /usr/bin/node EACCES`; root cause was PM2 baking the *invoking shell's* working directory (`/home/ubuntu`, inaccessible to the service account) into the spawn — resolved by invoking from `/opt/clavis`. The application itself ran correctly under the service account throughout (verified by direct launch). Total migration downtime ≈ 15 minutes; no state was lost (state files are file-persisted with atomic writes). **Rollback remains available:** stop the clavis-side process, `chown -R ubuntu:ubuntu /opt/clavis /var/log/clavis`, restore the pre-F4 PM2 dump preserved at `~/clavis-f1-snapshot-2026-12-05/dump.pm2.pre-f4`, `pm2 resurrect`.

## 3. Verification summary (Part 4 checks)

- Clavis online as `clavis`, 0 restarts since migration, cycles completing; testnet + restricted key mode verified in the live startup record and independently on-chain during F2.
- No unexpected credential exposure: the F4/F5/F6 work read no secret values; the only secret-bearing artefact handled was the pre-F4 PM2 dump snapshot, preserved on-box in the mode-700 snapshot directory.
- Existing evidence intact: all SECINV manifests re-verified; the engagement EvidenceStore chain verifies at its current version.
- MUSE regression suite: full run OK after these operations.

## 4. Remaining limitations

- F3 rotation awaits the coordinated Vercel action (§1); the bearer key itself remains a single shared secret — the dual-key code change is recommended but unimplemented.
- F4's git/deploy workflow now requires the service account (documented above); a future deployment pipeline should be adjusted accordingly.
- F6's first real rotation will occur under logrotate's schedule (the policy is verified by debug run; the 30 MB log already exceeds maxsize, so the next logrotate pass will rotate it).

## Addendum — 2026-12-06 (final closure directive)

- **F3 status updated:** after this report was published, the Vercel connection became available and the rotation was begun via the connector (each action passing the platform approval flow): the `CLAVIS_AGENT_API_KEY` value in clavis-frontend was updated and a production redeployment (`dpl_FVHoTK35…`) went live. The agent-side change is staged and proceeds on the user's confirmation, per `SECINV-S4-F3-ROTATION-REPORT.md`, which holds the full state, completion steps, recovery procedure and verification steps. Until then the integration is latently mismatched at that point (no presenter call, and therefore no failure, had occurred since the redeployment). **The owner then confirmed completion the same night: the agent-side key was updated, the agent restarted under the `clavis` account, and the gate verified — new key passes (400 at action validation), superseded and fabricated keys return 401; staging artefacts shredded. F3 is CLOSED** (see the F3 rotation report §7).
- **S5:** the Clavis lifecycle's S5 evaluation package is published as `SECINV-S5-PROPOSAL.md` Part A — evidence complete, judgement reserved to the owner under the methodology's independence rule. Part B proposes a fresh-target (TeleGlance) engagement for a second, independent demonstration; it requires separate authorisation.
- **Operational verification (2026-12-06):** Clavis online as `clavis`; restricted-key posture verified; F1/F2/F4/F5/F6 spot-re-verified closed (env names 55 with zero foreign credentials, backups absent, zero DRY_RUN_INTENTS references, logs 640, logrotate present); Artex containers remain stopped; no unrelated service was modified.
