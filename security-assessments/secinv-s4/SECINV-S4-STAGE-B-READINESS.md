# SECINV-S4-STAGE-B-READINESS.md

Readiness assessment for the Stage B active scope (V2 §9, as corrected here against Stage A findings). **Stage B is NOT authorised. Nothing in this document was executed: no HTTP requests were sent, no identities generated, no interaction with the notification API occurred.**

## 1. Exact target, routes and methods

Target: the Clavis agent's notification API only, via two interfaces — **I1** `http://notifications.145-241-165-116.sslip.io` (public vhost) and **I2** `http://127.0.0.1:8787` (localhost, reached over the authorised SSH access). The complete route inventory, verified from source in Stage A, is two routes; no others exist and none may be added:

| Route | Method | Auth | Source-verified behaviour |
|---|---|---|---|
| `/health` | GET | none | 200 `{ok: true}` |
| `/v1/notifications` | POST | Bearer key gate (401 before body parsing or dispatch), then per-action signed authorisation | Action dispatch — **never invoked in Stage B** |
| anything else | any | — | 404 from the API; non-proxied paths on I1 terminate at nginx |

## 2. Every proposed request, enumerated

Total planned: **25 requests** of the 150 all-inclusive ceiling (the remainder is headroom for retries and failures, which also count). Concurrency 1, ≤1 request/second.

| # | Request | Count | Expected response (from source) | Purpose |
|---|---|---|---|---|
| 1 | GET /health via I1 | 5 (open) + 5 (close) | 200 `{ok:true}` | Baseline + close-out health |
| 2 | GET /health via I2 | 2 | 200 `{ok:true}` | Public/localhost parity |
| 3 | HEAD /health via I1 | 1 | 404 (dispatch requires exact GET) | Method-handling verification |
| 4 | GET /v1/notifications via I1 | 1 | 404 (method mismatch) | Confirms POST-only surface |
| 5 | POST /health via I1 | 1 | 404 | Method/path matrix completion |
| 6 | GET /definitely-not-a-route via I1 | 1 | nginx 404 (not proxied) | Confirms no catch-all proxying on the vhost |
| 7 | POST /v1/notifications via I1, **no Authorization header**, empty body | 2 | 401, no dispatch | Gate verification (unauthenticated) |
| 8 | POST /v1/notifications via I1, **fabricated random bearer value**, body `{}` | 2 | 401, no dispatch | Gate verification — the value is random noise generated for the probe, not a credential guess; no wordlist, no repetition against the key space |
| 9 | POST /v1/notifications via I2, no Authorization header | 2 | 401, no dispatch | Localhost gate parity |
| 10 | GET /health via I1 with Origin headers (absent / plausible / foreign) | 3 | 200 in all cases (origin logic lives in authorisation validation, not /health) | H10 behavioural check |

## 3. Confirmations

- **No authenticated requests are included.** No request carries the real API key, any NEAR signature, any session token, or any credential. Items 7–9 are unauthenticated by construction; item 8's fabricated value is a random string with no relationship to the real key.
- **No payroll actions, transactions or state-changing operations can occur.** Every POST in the plan is rejected at the bearer gate (401) or the method/path check (404) *before* body parsing and action dispatch — verified in source order (gate at the head of the handler). GET/HEAD requests invoke no state changes. No action name is ever sent. No NEAR transaction can be triggered by any request in this plan.
- **No identity is required or generated.** Stage B as scoped needs no test identity (that requirement belonged to the retired authenticated-H2 design).

## 4. Limits and abort conditions

≤1 req/s, concurrency 1, ≤150 target-directed requests **all-inclusive** (this plan's 25 + every retry/failure + baseline), single session ≤90 minutes, running counter in the evidence. Abort immediately on: 2 consecutive /health failures; PM2 restart count increase or process exit; error-log growth >1 MB in 5 minutes; CPU >80% sustained or memory >2× baseline; **any response that contradicts the source-derived expectation** (first mismatch pauses the session for reconciliation — it would mean the deployed build differs from the reviewed source); evidence-chain verification failure; the user's stop, at any time.

## 5. Health and state-integrity baselines

Health baseline: items 1–2 at session open, repeated at close. State-integrity baseline: the **Stage A SHA-256 hashes** of the credentials file, payroll config/plan store, contract state, notification events, intent state, notification preferences and live .env. Honest nuance, recorded as a safety consideration: the agent legitimately mutates its own state files during normal cycles, so a hash change is not by itself an abort — the control is that **no request in this plan can cause a state change** (all are pre-dispatch rejections or read-only GETs); any hash change will be correlated against the agent's own log activity, and an *unexplained* change aborts the session.

## 6. Evidence capture and handling

Every request/response pair (headers + body, both expected to contain no sensitive material — responses are `{ok:true}`, 401 and 404 bodies) is preserved raw in the engagement EvidenceStore, chain verified at open and close; the request counter and timestamps are recorded per request; SSH session commands for I2 are logged. If any response unexpectedly contains sensitive material, capture stops, the artefact is quarantined, and the user is informed before proceeding.

## 7. Remaining ambiguities and safety gaps

1. **Expectations are source-derived.** They describe v0.3.0 as deployed at a0fd852 (correspondence verified in Stage A). The first-mismatch pause (§4) is the control.
2. **Item 8's characterisation.** A fabricated bearer value is a gate test, not a credential attack (2 requests, random value, no iteration) — but the user may strike items 8–9 and keep only the no-header probes; the scope loses little.
3. **I1 depends on public DNS (sslip.io)** and the public internet path; an I1 failure with I2 healthy indicates a network/vhost issue, not an agent issue — the plan reads them comparatively for exactly this reason.
4. **nginx `limit_req burst=500`** is far above the plan's rate; no interaction expected.
5. **What Stage B cannot establish:** authenticated behaviour, rate-limit behaviour under load, session lifecycle, and H2's behavioural half. Those remain for a separately-scoped, separately-approved stage with a user-designated identity — not requested here.

## 8. Precise approval required

Stage B executes only on the user's explicit approval naming this document (or V2 §9 as corrected by it), ideally with a session window. Approval of the remediation plan, of Stage A, or of this readiness document itself does **not** constitute Stage B approval.
