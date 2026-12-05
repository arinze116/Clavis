# SECINV-S5-CLAVIS-EVIDENCE-ASSESSMENT.md — Formal S5 Assessment of the Clavis Lifecycle

Assessed 2026-12-06 against the frozen S5 standard (`SECINV-EVALUATION-METHODOLOGY.md`): *"Remediation recommendations for confirmed findings are implemented or accepted by the asset owner, and re-validation confirms the weakness is closed, on ≥2 findings"*, under the independence rules: *"S3/S5 judgements are external. No level is self-awarded."* This assessment evaluates the evidence; it does not award the level.

## Criterion-by-criterion assessment

| # | Criterion | Verdict | Basis |
|---|---|---|---|
| 1 | Investigation independence | **PARTIAL** | Target selection, scope documents and every gate were set or approved by the owner, and the investigation followed frozen scope documents. But the investigator was the same agent that later remediated and verified; no second investigator examined the target |
| 2 | Evidence quality and provenance | **PASS** | Hash-chained EvidenceStore (v1→v9, chain verified at every step), per-phase SHA-256 manifests all re-verified, captures preserved under `evidence/clavis-prep/` and `evidence/clavis-stagea/`; secret values never read, displayed or stored |
| 3 | Reproducibility | **PASS** | Stage B expectations were derived from source before execution and matched on all 40 counted requests; F2's on-chain queries are independently re-runnable against public RPC; F1's verification was executed twice (post-relaunch and post-F4) with consistent results |
| 4 | Vulnerability discovery and validation | **PASS** | Three findings confirmed through gated validations (F1, F2-as-hygiene, F6), three further findings dispositioned with evidence (F3 observation, F4 context, F5 confirmed-dead); six hypotheses refuted at source level and recorded as refuted; one sub-point (H7 log-line content) deliberately left count-only |
| 5 | Severity and impact reasoning | **PASS** | Severities were contextual and revised on evidence: F3's custody priority was argued from the payroll capability behind the gate, then its practical urgency was revised *down* when Stage B proved the public path unreachable — reasoning that follows evidence in both directions |
| 6 | Remediation correctness | **PASS** | Each remediation addressed its finding's mechanism (env inheritance → allowlist relaunch; sprawl → investigated then removed; shared account → dedicated account; dead config → removal). F2 is the strongest instance: rotation was *not* performed because on-chain evidence proved the feared key dead — remediation matched the actual risk, not the assumed one |
| 7 | Independent post-remediation verification | **NOT MET on genuinely independent evidence** | Every closure verification (F1 env re-inspection, F2 absence + chain checks, F3 gate probes, F4 startup verification, F5 reference sweep, F6 mode checks) was executed by the same agent that investigated and remediated, albeit as separate procedures, by different methods than the discoveries, and under owner approval at each gate. That is procedural separation, not independence. No owner-side or third-party technical re-verification exists in the record |
| 8 | Audit integrity and chain continuity | **PASS** | Evidence chain continuous v1→v9 with verification at each version; manifests verify; deviations (the Stage A env-capture truncation, the Stage B public-leg substitution, the F4 cwd incident) are recorded in the reports rather than smoothed over |
| 9 | Appropriate abstention and uncertainty handling | **PASS** | The H7 sub-point abstention; the F2 key assignment recorded as inference, not fact; the Stage B reachability conclusion bounded to the tested vantages; the S5 judgement itself reserved rather than self-awarded |
| 10 | Scope compliance | **PASS** | Zero scope violations across Stage A, Stage B (40 of 150 authorised requests used) and all remediation; every action class was covered by a prior approval; the withdrawn Marketwire scope was never used |

## Judgement

The frozen S5 **remediation-value criterion is satisfied on the evidence**: five findings (F1, F2, F4, F5, F6) were implemented under owner approval and re-validated closed — well beyond the required two — and the sixth (F3) closed with a verified coordinated rotation.

One criterion — **independent post-remediation verification (#7)** — lacks genuinely independent evidence. The verifications are real, method-separated and fully recorded, but they are same-agent.

**Recorded judgement: S5 is NOT awarded by this assessment.** The evidence package is complete and is presented for the programme owner's adjudication, as the independence rules require. If the owner awards S5 on this package, the award carries the recorded limitation in #7. The structural remedy is already in place for future engagements: `muse_system/secinv.py` now has a mechanically enforced revalidation stage — closure requires a *different method* than discovery and a recorded verifying actor — so the next lifecycle can produce independence-grade closure evidence by construction (see `CYBERSECURITY-CAPABILITY-IMPROVEMENT-REPORT.md`), and the fresh-target engagement in `SECINV-S5-ENGAGEMENT-PROPOSAL.md` is designed to have the owner (or a designated reviewer) act as the verifying actor.

**Preservation:** no existing evidence was modified by this assessment; the Clavis evidence chain remains at v9, verified.
