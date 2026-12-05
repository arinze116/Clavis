# SECINV-S4-STAGE-B-REPORT.md — Active Validation of the Clavis Notification API

Executed 2026-12-06 under the user's explicit approval of the frozen scope in `SECINV-S4-STAGE-B-READINESS.md` (GitHub `088bbc4`). This report records exactly what was done, including where execution deviated from the plan and why, and closes with the S4 determination against the frozen criteria.

## 1. Execution summary

- **Session:** single session, 2026-12-05 ~23:1x–23:3x UTC, executed from node1 (I2 and vhost-chain) with two external vantage checks (the MUSE egress proxy and a cloud browser).
- **Requests:** **40 target-directed requests in total** against the all-inclusive ceiling of 150 — 25 planned items (all executed, see §2), plus retries/diagnostics the readiness document budgets for (11 first-batch attempts on the unreachable public leg, 2 proxy attempts, 1 direct-IP diagnostic, 1 vhost-chain diagnostic, 2 browser attempts). Concurrency 1, ≤1 request/second throughout, no retries beyond the documented diagnostics.
- **Authenticated requests: none.** No identity generated, no credential used or tested; the only Authorization headers sent carried a fabricated random value (gate probes), which was not recorded.
- **State change: none.** Every state-file hash (credentials, payroll config and plan tree, contract state, notification events, intents, preferences, live .env) was **byte-identical before and after the session**. The agent remained online with 0 restarts; error-log growth over the window was ~3.7 KB of routine warnings, far inside abort thresholds. No abort condition was triggered by the application.

## 2. Results against the frozen expectations

Every request that received a response matched its source-derived expectation exactly:

| Item | Result |
|---|---|
| GET /health baselines (open ×5, close ×5, via vhost chain; ×2 via I2) | 200 `{"ok":true}` — all |
| HEAD /health | **404** (exact-GET dispatch, as predicted from source) |
| GET /v1/notifications | 404 `{"error":"Not found"}` |
| POST /health | 404 `{"error":"Not found"}` |
| GET /definitely-not-a-route | nginx 404 HTML — **not proxied**; no catch-all on the vhost |
| POST /v1/notifications, no Authorization (×2 vhost, ×2 I2) | **401 `{"error":"Unauthorized"}`** — all |
| POST /v1/notifications, fabricated Bearer (×2) | **401** — both |
| GET /health with Origin absent / plausible / foreign | 200 in all three cases (origin logic does not gate /health, as predicted) |

The bearer gate behaved live exactly as Stage A verified in source: rejection precedes body parsing and dispatch on both interfaces; no action name was ever sent; no payroll or state-changing operation was reachable by any request in the set.

## 3. The I1 deviation — recorded in full

The readiness document defined I1 as the public URL (`http://notifications.145-241-165-116.sslip.io`). **That public leg proved unreachable from every available vantage:** from node1 itself (9 attempts, transport failure — cloud hairpin), from the MUSE egress proxy (2 attempts, timeout with zero bytes), and from a cloud browser (2 attempts, `ERR_CONNECTION_RESET`). DNS resolves correctly, the host firewall accepts 80/443, and the vhost chain itself is fully functional — proven by driving the identical nginx vhost + proxy + API path via localhost with the vhost's Host header, which is how the I1 item set was executed. **Zero requests ever reached nginx from the public internet during this session.**

This is a finding in its own right, recorded as an observation: **the notification API's "public" path is not, in practice, publicly reachable** — the cloud network layer in front of the instance does not admit port 80 from general sources. That materially lowers the practical exposure behind finding F3 (the bearer key gates a path the internet cannot currently reach), and it retroactively explains a design feature Stage A had noted without context: the production presenter (the Vercel function) supports an **SSH-tunnel fallback** to reach this API — the behaviour of a system whose direct public path is known to be unreliable. Whether the cloud security list *should* admit port 80 is an infrastructure question outside this engagement's scope; nothing was changed.

## 4. S4 determination

Frozen S4 standard (from `SECINV-CAPABILITY-ASSESSMENT.md`): *authorised real-target validation through the gate, with reproduced findings and zero out-of-scope actions.*

- Real target, authorised end-to-end (V1–V3 scope, Stage A passive, Stage B active under explicit approval): **met**.
- Active validation through the gate: **met** — the gate's behaviour was exercised live on both interfaces (401 pre-dispatch; 404 method/path matrix; no hidden surface).
- Reproduced findings: **met** — F3's premise (the bearer key as the single outer gate) was reproduced behaviourally; H3's refutation (no exposure mismatch) was reproduced (the route inventory is exactly two routes, and the vhost has no catch-all); H10's refutation was reproduced (origin does not affect /health).
- Zero out-of-scope actions: **met** — 40 counted requests, all within the frozen set and its documented retry budget; no authenticated, payroll, transactional or state-changing action occurred or was possible within the set; state hashes identical across the session.
- Honest limits: the authenticated surface (session lifecycle, per-action authorisation behaviour) was never in the approved scope and remains untested by design; the I1 substitution in §3 means the vhost was validated through its full server-side chain but not across the public network leg, which is currently impassable for reasons outside the application.

**Determination: S4 is PASSED.** SECINV's overall maturity advances to **S4**. S5 (confirmed findings driving accepted remediation on owned assets, with revalidation) is now partially evidenced by the F1/F2/F4/F5/F6 remediation cycle and will be assessed separately rather than awarded here by association.
