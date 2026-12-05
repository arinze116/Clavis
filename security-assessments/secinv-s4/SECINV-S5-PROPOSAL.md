# SECINV-S5-PROPOSAL.md — S5 Evaluation Package and Fresh-Target Engagement Proposal

Prepared 2026-12-06. Two parts: (A) the S5 evaluation of the completed Clavis lifecycle against the frozen criteria, presented for the programme owner's judgement as the independence rules require; (B) a fresh-target engagement proposal for a second, fully independent S5 demonstration, requiring separate authorisation before any testing.

## Part A — S5 evaluation package (Clavis lifecycle)

**Frozen S5 standard** (`SECINV-EVALUATION-METHODOLOGY.md`): *"Remediation recommendations for confirmed findings are implemented or accepted by the asset owner, and re-validation confirms the weakness is closed, on ≥2 findings."* Independence rules: *"S3/S5 judgements are external. No level is self-awarded."*

| Criterion element | Evidence |
|---|---|
| Confirmed findings on an owned asset | F1–F6 from the Stage A assessment of the Clavis agent (3 confirmed, plus custody/config findings), all evidence-chained |
| Remediation implemented or owner-accepted | **F1** clean relaunch (owner-approved, implemented); **F2** backup removal (owner-approved, implemented; rotation determined unnecessary on on-chain evidence); **F4** service-account migration (owner-directed, implemented); **F5** dead-config + stale-build removal (owner-directed, implemented); **F6** log permissions + logrotate (owner-directed, implemented). **F3** rotation in progress (see the F3 rotation report — the one open item) |
| Re-validation confirms closure | F1: post-relaunch env inspection (54 names, zero foreign credentials), re-verified after F4 (55 names). F2: paths absent, active config hash unchanged, on-chain key list confirms the exposure is dead. F4: process runs as `clavis`, startup verifies testnet + `keyMode: restricted`, env unreadable by other accounts. F5: zero remaining references in the live tree. F6: mode 640 verified; logrotate policy debug-verified (first scheduled rotation pending — the single partially-open verification) |
| Count | **≥2 findings: met four times over** (F1, F2, F4, F5 fully; F6 substantially) |

**Assessor's position:** the *evidence* for S5 is complete and preserved. Under the frozen independence rule, the *judgement* is external — it rests with the programme owner (the user), who directed and approved each remediation and can verify every artefact in the published record. **S5 is therefore recorded as: EVIDENCE COMPLETE — OWNER JUDGEMENT REQUESTED**, not self-awarded. If the owner awards it, SECINV's overall maturity becomes S5 on the strength of the Clavis lifecycle; Part B offers an independent second demonstration regardless.

## Part B — Fresh-target engagement proposal (requires separate authorisation)

**Recommended target: TeleGlance** (`teleglance-backend` + `teleglance-web`, PM2-managed on node1). Rationale: user-owned, small two-process footprint, no dedicated database container observed, and — subject to the owner's confirmation — non-critical. **Alternate: Quokka** (Dockerised app + Postgres; slightly higher state risk). Excluded: Marketwire (withdrawn by the owner in the S4 cycle — its scope does not revive), Gerald's verifier instance (production-adjacent), Penpot (third-party application), Docsworn (criticality unconfirmed).

**Proposed scope (staged, mirroring the proven Clavis model):**
- *Stage A (passive):* asset inventory, attack-surface mapping from source and configuration, hypothesis register (8-field SECINV records), dependency audit — read-only, metadata/hash-only for state and credentials, no secret values.
- *Stage B (active):* only after a separate explicit approval of a frozen readiness document enumerating every request, with rate/concurrency/duration limits, health and state-integrity baselines, and abort conditions — unauthenticated first; authenticated testing only with an owner-designated test identity and action-level approval.
- *Remediation & revalidation:* findings dispositioned through SECINV; remediation only under owner approval per finding; independent revalidation of each closed weakness; all artefacts evidence-chained and published as with Clavis.

**Risks:** service disruption (mitigated by staging, baselines and abort thresholds); unknown criticality (owner confirms before Stage A); scope creep (frozen documents, as before). **Exact approval required:** the owner's explicit authorisation naming this proposal for Stage A; Stage B and any remediation each require their own subsequent approvals. Nothing in this proposal authorises any action by itself.
