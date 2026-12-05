# SECINV-S4-F1-IMPLEMENTATION-REPORT.md — Clean Environment Relaunch

Executed 2026-12-05 under the user's explicit F1-only approval, implementing F1 of `SECINV-S4-REMEDIATION-PLAN.md`. **Scope honoured exactly:** F1 only. No other finding was implemented; no credentials were rotated, deleted or modified; no application source was changed; no state files were touched by this operation; no other PM2 process or service was restarted; Stage B remains unauthorised and unexecuted.

## 1. Exact configuration changes

**No file on the server was modified.** `ecosystem.config.cjs` and `agent/.env` are byte-identical before and after (SHA-256 `8a95af19…` and `c5153ae3…` respectively, both unchanged); the repository working tree is clean. The change was made entirely at process level:

1. A recoverable pre-change snapshot was preserved on the server at `~/clavis-f1-snapshot-2026-12-05/` (mode 700): the pre-change PM2 dump (`dump.pm2.pre-f1`), a copy of the ecosystem file, the pre-change environment-name inventory, and the restart record.
2. The old PM2 process (PID 2017, up ~2 days) was deleted.
3. The agent was started fresh from the existing ecosystem definition under a stripped launcher environment (`env -i` with only HOME, PATH, LANG), so the new process received only: the minimal system set, the ecosystem configuration (NODE_ENV, DOTENV_CONFIG_PATH, DOTENV_CONFIG_OVERRIDE), and PM2's own runtime variables. The application loads its `agent/.env` values itself via dotenv, exactly as before.
4. `pm2 save` persisted the clean definition — the only persistent artefact changed is PM2's own dump file, so a future resurrect reproduces the clean environment, not the polluted one.

**Pre-restart validation.** Before any restart, the application's own configuration module was loaded standalone under exactly the stripped environment: `CONFIG_LOAD_OK`. A schema review confirmed the three variables absent from the .env file (NEAR_ACCOUNT_ID, NEAR_PRIVATE_KEY, LEGACY_AGENT_CONTRACT_ID) are an optional legacy triple, not required configuration — so the allowlist provably preserved the required runtime configuration, and the restart proceeded.

## 2. Before/after environment comparison (names only; values never read)

| | Count |
|---|---|
| Before (PID 2017) | **100 names** |
| After (PID 2963101) | **54 names** |
| Removed | 47 |
| Added | 1 (`instances`, a PM2 runtime key) |

The after-environment consists solely of: the minimal system set (HOME, PATH, LANG, PWD), the three ecosystem variables, and PM2 runtime/metadata keys. A small variance in PM2's own metadata keys between the two listings (e.g. `script`, `version` before; `instances` after) reflects the pre-existing PM2 in-memory/CLI version skew (7.1.2 vs 7.1.1), not this change.

## 3. Excluded inherited categories (removed names)

- **Unrelated credentials:** AGENTROUTER_API_KEY, AGENT_ROUTER_TOKEN, GITHUB_TOKEN, FIGMA_TOKEN.
- **Duplicated application credentials:** TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID — present in the old exec environment (inherited from the launching shell) *in addition to* the .env file. The relaunched agent loads them via dotenv and its Telegram poller started normally; they no longer sit in the process environment.
- **Another agent runtime's session metadata:** the CODEX_* family (7 variables incl. SESSION_ID and PERMISSION_PROFILE).
- **Interactive-shell and session residue:** SSH_CLIENT, SSH_CONNECTION, SSH_TTY, SHELL, SHLVL, TERM, USER, LOGNAME, OLDPWD, XDG_* (5), DBUS_SESSION_BUS_ADDRESS, LS_COLORS, LESSCLOSE, LESSOPEN, PAGER, GH_PAGER, GIT_PAGER, NO_COLOR, COLORTERM, LC_ALL, LC_CTYPE, DEBUGINFOD_URLS, HYPERFRAMES_BROWSER_PATH, `_`.

## 4. Restart and health verification

- New process: PM2 id 7, **PID 2963101, status online, 0 restarts**, ~101–107 MB, version 0.3.0. Still online with 0 restarts at the final check (2 minutes post-start, and cycling).
- Startup log (2026-12-05T22:51:29Z): `notification_api.started` on 127.0.0.1:8787; `telegram_link_poller.started`; `agent.started` with `"network":"testnet"`, factory `factory.clavis.testnet`; **`agent.contract_connected` with `"keyMode":"restricted"`** — the on-chain key-permission self-check passed.
- Scheduler cycles complete normally after the restart (`scheduler.cycle_complete` for `clavis.testnet`, 5 recipients).
- Error log: no new errors. The `payroll.plan_missing` warnings for legacy e2e contracts are pre-existing operational warnings, present in normal cycles.

## 5. Security controls — confirmed intact

Testnet enforcement active in the live startup record; restricted-key verification passed (`keyMode: restricted`); SETTLEMENT_PRIVATE_KEY, SETTLEMENT_ACCOUNT_ID, ALLOW_FULL_ACCESS_AGENT and NEAR_PRIVATE_KEY are absent from the new process environment (as before); notification authentication/authorisation code and configuration are untouched (working tree clean, both config hashes unchanged); no payroll, contract, intent or notification state was modified by this operation — state files changed only through the agent's own normal cycles.

## 6. Evidence and integrity

Captures: `evidence/clavis-f1-prep.txt`, `evidence/clavis-f1-restart.txt`, `evidence/clavis-f1-verify.txt`, hashed in `evidence/clavis-stagea/MANIFEST-F1.sha256`; the engagement EvidenceStore was extended with the F1 section and its hash chain re-verified. The server-side snapshot (including the pre-change PM2 dump, which contains the old environment *values* and therefore stays on the server, mode 700, never transmitted) remains available for rollback.

## 7. Deviations, failures, rollback

- **No failure occurred; rollback was not needed** and remains available (restore `dump.pm2.pre-f1`, `pm2 resurrect`).
- Deviation from the plan's expectation, recorded honestly: the Stage A capture had listed only the first 40 environment names; the full pre-change count was **100**. The allowlist design absorbed this — everything not allowed was excluded regardless.
- Beneficial surprise: the duplicated Telegram credentials in the exec environment (§3) were also eliminated.
- Not done, deliberately: `pm2 update` (the version-skew banner) — out of scope for F1.

**F1 status: IMPLEMENTED AND VERIFIED.** F2–F6 remain unapproved and unimplemented.
