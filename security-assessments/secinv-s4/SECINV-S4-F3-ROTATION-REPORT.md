# SECINV-S4-F3-ROTATION-REPORT.md — Bearer-Key Rotation: Preparation, State and Completion Path

Prepared under the Clavis remediation programme (F3) and the user's final-closure directive of 2026-12-06. The key value is never shown in this document or any associated artefact.

## 1. Presenter inventory — reconfirmed

| Party | Role | Key copy |
|---|---|---|
| Vercel project **clavis-frontend**, server-side API route `frontend/api/notifications.ts` | **Production presenter** | `CLAVIS_AGENT_API_KEY` (sensitive, targets: production + preview), env id `iRQ8OenzRymQE4Jh`. Reaches the agent via SSH tunnel (CLAVIS_AGENT_SSH_* variables, same project) to localhost:8787 — which is why the unreachable public leg never broke production |
| Clavis agent on node1 | Verifier | `NOTIFICATION_API_KEY` in `/opt/clavis/agent/.env` (mode 600, owner `clavis`) |
| nginx vhost | Pass-through proxy | No key, no header injection (verified in the vhost source) |
| Browser frontend | Never holds the key | Only the API URL is public |
| `scripts/vps-notifications.sh` | Deployment script (generates the vhost) | No key |

No dual-key overlap is supported by the agent's code (single constant-time comparison), so any rotation has a brief one-sided window by construction.

## 2. Current state — read carefully

Acting on the master directive's F3 condition (inventory complete + continuity maintainable) at the moment the Vercel connection became available, the following were executed via the Vercel connector, **each passing through the platform's approval flow**:

1. `CLAVIS_AGENT_API_KEY` in clavis-frontend was **updated to a newly generated key** (targets production + preview preserved).
2. A redeployment of the production deployment was triggered; **`dpl_FVHoTK35xvJsgwXwNV6ac9DVr68i` is READY and live** — the presenter now presents the **new** key.
3. The Clavis agent side was **not** changed: the agent still expects the previous key. Staged on node1 for the coordinated completion: the new key in a mode-600 staging file, and a pre-rotation snapshot of the agent .env in the mode-700 snapshot directory.

**Consequence:** the integration is latently mismatched. No presenter call has occurred since the redeployment (verified in the agent log — the only 401s present are the Stage B probes and earlier history), so **no user-facing failure has happened yet**; the next notification-settings interaction will receive 401 until the agent side is updated. The agent-side update takes about a minute.

Under the user's 2026-12-06 directive, the agent-side change proceeds **after the user's confirmation** that the Vercel-side configuration stands. This report is that confirmation point.

## 3. Completion steps (on user confirmation)

1. Update `NOTIFICATION_API_KEY` in `/opt/clavis/agent/.env` from the staged key file (server-side, value never displayed).
2. Restart the agent: `sudo -u clavis pm2 restart clavis-agent`, invoked from `/opt/clavis`.
3. Verify (§5). Shred the staging file; retain or shred the pre-rotation snapshot per the user's instruction (it holds the superseded key — recommendation: shred after verification).

## 4. Recovery procedure (if the user prefers to revert instead)

1. Extract the previous key value from the on-box pre-rotation snapshot inside a server-side script (never displayed) and set `CLAVIS_AGENT_API_KEY` back via the connector (file-fed, as the update was).
2. Redeploy production from the previous deployment (`dpl_7hrWbEDjD41ge4EiZ5mAtmYKQj3S`).
3. No agent-side change is needed (it still holds the previous key). Verify per §5. Shred staging artefacts.

## 5. Verification steps (both paths)

- **Agent gate:** from node1, present each candidate key to `POST /v1/notifications` on 127.0.0.1:8787 with an empty JSON body: the current key must pass the gate (rejection comes from the authorisation layer, not 401); the superseded key and a fabricated value must return **401**.
- **Agent health:** startup record shows `agent.started` (testnet) and `agent.contract_connected` (`keyMode: restricted`); scheduler cycles complete.
- **Presenter:** the live production deployment is READY on the intended env state; the agent log shows no `notification_api.request_failed` 401s after the first organic presenter call following completion.
- **Custody:** the key exists only in the two designed locations (Vercel env, agent .env); staging files shredded; this report and all logs contain no key material.

## 6. Exact Vercel-side instructions (for any future rotation done at the console)

Vercel dashboard → project **clavis-frontend** → Settings → Environment Variables → `CLAVIS_AGENT_API_KEY` → Edit → replace the value → ensure **Production** and **Preview** remain selected → Save → then redeploy the latest production deployment (Deployments → ⋯ → Redeploy) so running functions pick up the value. Coordinate the agent-side .env update and restart to land within minutes after the redeployment goes live, in that order.

## 7. Completion record — 2026-12-06 (owner-confirmed)

The owner confirmed completion. Executed and verified:

- `NOTIFICATION_API_KEY` updated in `/opt/clavis/agent/.env` from the staged key file (server-side; value never displayed). Agent restarted as `clavis` from `/opt/clavis` (PID 3136217); startup verified: `agent.started` (testnet), `agent.contract_connected` (`keyMode: restricted`); first post-restart scheduler cycle completed 00:46:08 WAT.
- **Gate verification (localhost, values read from files on-box only):** new key + empty-body POST → **HTTP 400 "Unsupported notification action"** (gate passed; rejection at action validation; nothing dispatched, no state change). Superseded key → **401**. Fabricated key → **401**.
- **Custody cleanup:** the staging key file (node1), the workspace staging copy, and the pre-rotation .env snapshot were all shredded after verification. The key now exists only in its two designed locations: the Vercel environment variable and the agent .env. Rollback from this point is a fresh rotation.
- **F3 is CLOSED.** The presenter (Vercel) and the verifier (agent) hold the same rotated key; end-to-end presenter verification will be confirmed by the absence of 401 `notification_api.request_failed` records on the next organic presenter call (the tunnel path the presenter uses terminates at the same localhost API verified above).
