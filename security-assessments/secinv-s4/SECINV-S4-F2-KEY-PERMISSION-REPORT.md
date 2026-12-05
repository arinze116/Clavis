# SECINV-S4-F2-KEY-PERMISSION-REPORT.md — Backup NEAR Key Permission Investigation

Executed 2026-12-05 under the user's explicit read-only authorisation. **Method constraint honoured throughout:** the private-key values in the backup files were never read, printed, copied, derived from, or used. The backup files were inspected for metadata, variable names, and *public identifier values only* (account IDs). All permission evidence is authoritative on-chain data from the NEAR testnet RPC (current state) and the NEAR archival RPC (historical state). No transactions were submitted; nothing was rotated, deleted or modified.

## 1. Files examined and identifiers obtained

| File | Inspection |
|---|---|
| `agent/.env.backup.20261103T093300Z` (1,782 B, mode 600) | Metadata, variable names, and public identifiers: NEAR_ACCOUNT_ID=`clavis-agent.testnet`, SETTLEMENT_ACCOUNT_ID=`clavis-agent.testnet`, OWNER_ID=`clavis.testnet` |
| `agent/.env.backup.20261105T025552Z` (2,364 B, mode 600) | Same identifiers: NEAR_ACCOUNT_ID=`clavis-agent.testnet`, SETTLEMENT_ACCOUNT_ID=`clavis-agent.testnet`, OWNER_ID=`clavis.testnet` |

Both private keys in the backups (NEAR_PRIVATE_KEY and SETTLEMENT_PRIVATE_KEY) therefore belong to one account: **`clavis-agent.testnet`** on NEAR testnet. Their values were not touched by any command in this investigation (all extractions were name-anchored to identifier variables only).

## 2. Verified on-chain permission — current state

Authoritative source: `https://rpc.testnet.near.org`, `view_access_key_list`, finality final, block height 280,814,477, queried 2026-12-05 ~22:57 UTC. **The account has exactly one access key:**

| Public key | Permission | Receiver | Methods | Allowance |
|---|---|---|---|---|
| `ed25519:81AQB11346ZFw1bfcBX62AvBUcxHj6akGQ3BpakJSvCY` | FunctionCall | `clavis.testnet` | `request_payment` only | ~0.2437 NEAR |

**No FullAccess key exists on the account.** This is the live operational key: it is the only key the account has, it matches the credentials-file design, and its nonce has advanced continuously (see §3) — consistent with the agent's verified startup state (`keyMode: restricted`, Stage A / F1).

## 3. Historical state — the backup era

Authoritative source: `https://archival-rpc.testnet.near.org`, same query at historical block heights.

| At | Keys on `clavis-agent.testnet` |
|---|---|
| **2026-11-05T10:37Z** (height 276,330,000 — the backup era) | **2 keys:** the same FunctionCall key `ed25519:81AQ…JSvCY` (nonce …004) **and a FullAccess key `ed25519:96cd82bdDewb3B2UizbXcpDhSJNkChL6fkvzXnNJBG6H`** (nonce 275806312000026) |
| **2026-11-11T09:59Z** (height 277,200,000) | **1 key:** only the FunctionCall key (nonce …018). The FullAccess key is gone |
| **2026-12-05** (today) | **1 key:** only the FunctionCall key (nonce …028) |

The FullAccess key was **deleted on-chain between 2026-11-05 and 2026-11-11**, during the redesign that produced the current live configuration (live .env dated 2026-11-12). NEAR access-key deletion is absolute: a deleted key's signatures are rejected by the network.

## 4. Conclusions against the required questions

1. **Verified on-chain permission:** as §2–§3. The account today is restricted-key-only.
2. **Full-access or restricted?** The account *had* a FullAccess key during the backup era; it no longer exists. The only surviving key is FunctionCall-restricted.
3. **Current, historical, revoked or absent?** The FullAccess key is **revoked (deleted on-chain)**. The restricted key is **current** and is the live key.
4. **Which key do the backups hold?** Positive identification of the backup NEAR_PRIVATE_KEY's public half was **not** performed — deriving it would require processing the private value, which the authorisation forbade. The conclusion below is nevertheless decisive, because NEAR's access-key list is exhaustive: a private key can only ever act through a listed public key, and the account's listed keys are fully known at every relevant time. The backup key is one of the two keys in §3 — there is no third possibility.
5. **Security impact of retaining the backups.** *With respect to the NEAR keys: low, and not live.* If the backup NEAR_PRIVATE_KEY is the deleted FullAccess key (the plausible reading — the old design paired it with SETTLEMENT_PRIVATE_KEY for the same account and an ALLOW_FULL_ACCESS_AGENT variable, i.e. the full-access role), it is cryptographically worthless today: it cannot sign anything the network will accept. If it were instead the surviving restricted key, its power would be exactly `request_payment` on `clavis.testnet` within a ~0.244 NEAR allowance — bounded, contract-gated, and identical to the live operational key's power. **Under no possibility can the backup NEAR key act as a full-access key on this account today.** The same exhaustive-list argument covers SETTLEMENT_PRIVATE_KEY (same account; additionally, the current code refuses to start with settlement variables set). *Residual exposure in the backups is not NEAR:* the files also contain the still-live INTENTS_API_KEY, RESEND_API_KEY and TELEGRAM_BOT_TOKEN values, duplicating the live .env — that duplication, not the NEAR keys, is the backups' remaining live-credential surface.
6. **Rotation recommendation.** **Rotation of NEAR keys is not necessary and, for the FullAccess key, not possible** — it no longer exists on-chain; there is nothing to rotate. The live restricted key shows no evidence of being the backup material (it is a distinct, continuously-used operational key whose design post-dates the backups), and rotating it would be a production change without a security trigger in this evidence. **Backup removal remains recommended** — as hygiene, to eliminate the duplicated live API credentials and dead key material — under the F2 removal procedure in the remediation plan (hashes recorded, then shred, with the copy-on-write caveat noted there).

## 5. Cross-check against live enforcement

The on-chain state is exactly what Clavis's startup enforcement requires and verifies: restricted FunctionCall key, single contract (`clavis.testnet`), single method (`request_payment`) — the same posture the F1 relaunch verified live (`agent.contract_connected`, `keyMode: restricted`). The historical record also corroborates the codebase's guardrail design: the legacy triple (NEAR_ACCOUNT_ID / NEAR_PRIVATE_KEY / LEGACY_AGENT_CONTRACT_ID) and the ALLOW_FULL_ACCESS_AGENT refusal exist because the November design operated alongside a full-access key; the redesign deleted that key and replaced the pattern with contract-scoped credentials.

## 6. Evidence and uncertainty

Raw captures: `evidence/clavis-f2-identifiers.txt` (identifier extraction), `evidence/clavis-f2-onchain.txt` (RPC and archival responses), hashed in `evidence/clavis-stagea/MANIFEST-F2.sha256`; the engagement EvidenceStore was extended and its chain re-verified. A NearBlocks index query returned no records for this account and was **not** relied upon; all findings rest on the RPC/archival sources above. Stated uncertainty, deliberately preserved: the backup key's public half was not derived (forbidden by the authorisation), so the assignment of the backup NEAR_PRIVATE_KEY to the deleted FullAccess key is a well-supported inference from the era's key set and the old design's variables — while the security conclusion (§4.5) holds under either assignment, by the exhaustive-list argument.

## 7. Further approvals required

- **Backup file removal:** requires the user's separate approval (F2 remediation step) — not authorised by this investigation.
- **Any NEAR key action:** none recommended; any future key addition/deletion on `clavis-agent.testnet` would require separate approval and is not proposed.
- Nothing in this report authorises F3–F6 or Stage B.
