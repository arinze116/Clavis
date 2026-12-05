# SECINV-S4 — Scope Addendum V3: Resolved Path Inventory and Boundary Verification

Addendum to SECINV-S4-ENGAGEMENT-PREP-V2.md, prepared 2026-12-05 under the user's scope-clarification instruction. **V1, V2 and all existing evidence are unchanged.** This addendum is preparation only — **it is not approval to execute Stage A, and Stage B remains unauthorised.**

## Change log (V2 → V3)

1. Every configured Clavis data, credential, preference and state path is resolved to its exact absolute path (§1–§2), each with purpose, owner, permissions and a permitted inspection method.
2. Boundary verification performed (§3): **all resolved paths lie inside the approved Clavis boundary; zero conflicts; nothing was excluded and nothing outside the boundary was inspected.**
3. SSH access basis confirmed in writing (§4).
4. Inspection-method discipline tightened: state and payroll *contents* are metadata/hash-only — Stage A reviews the code that handles them, not the operational data.

## 1. How paths were resolved

The live process loads `/opt/clavis/agent/.env` (confirmed via the process's `DOTENV_CONFIG_PATH`). `agent/src/config.ts` resolves relative values against `agentRoot` = `/opt/clavis/agent` (`resolveAgentPath`). All live values equal the code defaults. Resolution is therefore exact, not inferred.

## 2. Path inventory

All entries: owner `ubuntu:ubuntu`. "Hash-only" = SHA-256 recorded for the integrity baseline; content never read.

| Absolute path | Purpose | Mode / size | Permitted inspection |
|---|---|---|---|
| `/opt/clavis/agent/.env` | Live service configuration (secrets by value) | 600 / 2,117 B | Metadata + variable **names** only |
| `/opt/clavis/agent/.env.backup.20261103T093300Z`, `.env.backup.20261105T025552Z` | Historical config backups (H4) | 600 | Metadata + variable names only |
| `/opt/clavis/agent/config/agent-credentials.local.json` | Agent credential file (AGENT_CREDENTIALS_PATH) | 600 / 258 B | **Metadata only** — content is secret material; the loader's permission enforcement is reviewed in code |
| `/opt/clavis/agent/config/payroll.local.json` | Payroll configuration (PAYROLL_CONFIG_PATH) | 600 / 1,173 B | Metadata only — content is production business data; its schema is reviewed via code/types |
| `/opt/clavis/agent/config/payrolls/` (PAYROLL_DIRECTORY) | Payroll plan store: `.pending-payroll-operations.json` (3 B), `clavis.testnet.json` (1,147 B), both 600 | dir 775 | Metadata (entry names/modes/sizes) + hash-only |
| `/opt/clavis/agent/data/contracts/` (AGENT_DATA_DIRECTORY) | Contract/agent state: `clavis.testnet.json` (3,648 B), `clavis.testnet.json.before-recovery` (1,379 B), `notification-events.json` (844 B), all 600 | dir 775 | Metadata + hash-only |
| `/opt/clavis/agent/data/intents.json` | Intent execution state (INTENT_STATE_PATH) | 600 / 1,712 B | Metadata + hash-only |
| `/opt/clavis/agent/data/notification-preferences.json` | Notification preferences/sessions store (NOTIFICATION_PREFERENCES_PATH) | 600 / 1,917 B | Metadata + hash-only |
| `/opt/clavis/agent/reports/` (REPORT_DIRECTORY) | Generated reports: `clavis.testnet/` | dir 775 | Metadata only |
| `/opt/clavis/agent/src/**`, `agent/package.json`, `package-lock.json`, `ecosystem.config.*`, `.env.example`, git metadata | Source, dependencies, launch configuration | various | **Source/configuration review** |
| `/var/log/clavis/agent.log` (30,265,992 B), `agent-error.log` (17,684,893 B) | Service logs | 644 | Metadata + **count-only** pattern scans (H7 justification: bounding possible secret leakage without reading payloads) |
| `/home/ubuntu/.pm2/logs/clavis-agent-out.log` (12,699,883 B) | PM2 stdout for this process | 644 | Metadata only |
| PM2 process metadata for `clavis-agent` | Process identity/health | — | Metadata only |

## 3. Boundary verification

Approved boundary (V2 §5): `/opt/clavis/**`; the agent's own configured paths; `/var/log/clavis/**`; PM2 metadata for this process. **Every resolved path above falls inside it** — the configured paths all resolve under `/opt/clavis/agent/**`, the logs under `/var/log/clavis/**`, and the single home-directory entry is this process's own PM2 log. **Boundary conflicts: none. Exclusions required: none. No path outside the boundary was inspected in preparing this addendum** (the inventory was built from the agent's own config, its code, and stat-level metadata of the listed paths only).

## 4. Access basis

All inspection to date and all Stage A inspection uses MUSE's **pre-existing authorised operational SSH access to node1** (the user's VPS; pinned SSH configuration and this environment's key, established before and independently of this assessment). No credential discovered during the assessment has been used; no unrelated service has been accessed; sessions touched only the paths in §2, process metadata for `clavis-agent`, and (during earlier preparation) the nginx configuration read and PM2/container listings already in evidence.

## 5. Standing restrictions (unchanged, restated)

No secret values read or disclosed · no unrelated projects, SSH key material or the ai-vault · **no HTTP requests to the agent during Stage A** · no identity generation, no credential testing, no payroll actions, no modification of the running agent · Stage B unauthorised · this addendum authorises nothing by itself.
