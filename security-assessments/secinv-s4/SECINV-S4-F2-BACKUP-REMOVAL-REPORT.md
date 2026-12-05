# SECINV-S4-F2-BACKUP-REMOVAL-REPORT.md — Controlled Removal of the November Backup .env Files

Executed 2026-12-06 under the user's explicit removal authorisation, following `SECINV-S4-F2-KEY-PERMISSION-REPORT.md` (GitHub `f4c1547`), which established that the backups' NEAR keys are no longer live on-chain and that the files' remaining exposure was duplicated, still-live API credentials. **Scope honoured exactly:** only the two identified files were removed. No credential was rotated, read, exported or tested; the active .env was not modified; no code, configuration, permission or service was changed; no restart was performed or needed.

## 1. Exact paths removed

1. `/opt/clavis/agent/.env.backup.20261103T093300Z`
2. `/opt/clavis/agent/.env.backup.20261105T025552Z`

Both were addressed by exact absolute path. No wildcards or directory-level deletion were used for the removal itself (a pattern listing was used only to *verify* that exactly two files matched the inventory before acting — it did).

## 2. Pre-removal checks and records

All checks passed before any deletion:

- **Identity:** exactly two files matched the backup pattern; both matched the published inventory.
- **Metadata:** file 1 — owner `ubuntu:ubuntu`, mode 600, 1,782 bytes, mtime 2026-11-03T10:33:00+01:00. File 2 — owner `ubuntu:ubuntu`, mode 600, 2,364 bytes, mtime 2026-11-03T10:33:00+01:00 (filename date 20261105 with an earlier preserved mtime, as recorded in the plan).
- **SHA-256 (contents never displayed or extracted):**
  - File 1: `a00f0dcd7c82755426adfa416eaa00be1a1a5e2b1c97e8b332310ff9b6fc5ec2`
  - File 2: `236192693ce6980c5560308fd53dde34166021cc7c864a3a0d7f41be475701d7`
- **Active configuration:** `/opt/clavis/agent/.env` present, hash `c5153ae3973e1b120d5d7f882e9f3d030944e79734e9b0b91340024ef5282dca` — identical to the F1 baseline.
- **No dependencies:** no references to either backup in the ecosystem configuration or application code; no process held an open handle on either file; both files were git-ignored (untracked), so removal does not alter the repository state.
- **Deletion rationale (preserved):** the F2 investigation proved the backups' NEAR private keys cannot act as full-access keys (the era's FullAccess key was deleted on-chain by 2026-11-11; the account now holds only a restricted FunctionCall key), while the files still duplicated live third-party API credentials (INTENTS_API_KEY, RESEND_API_KEY, TELEGRAM_BOT_TOKEN). Removal eliminates that duplicated live-credential surface and the dead key material.

## 3. Removal method and result

Each file was removed individually with `shred -u` (overwrite passes followed by unlink), the best-effort secure-deletion tool available on the host. Both commands succeeded.

**Secure-erasure limitation, stated plainly:** the host filesystem is copy-on-write, so overwrite-based erasure **cannot be guaranteed** — residual historical storage blocks may remain possible at the storage layer, and filesystem journals or snapshots (none identified for these paths) could retain copies. This limitation is acceptable here precisely because of the F2 findings: the NEAR key material in the files is already cryptographically dead on-chain, and the live API credentials' real protection is their custody in the active configuration, not the erasure strength of these stale copies. If those API credentials are ever suspected compromised, rotation — not deletion — is the control; no such suspicion exists in this evidence.

## 4. Post-removal verification

- Both targeted paths confirmed **absent**; zero files now match the backup pattern.
- Active `.env` hash re-verified after removal: `c5153ae3…` — **unchanged**.
- **Clavis operational:** PM2 shows `clavis-agent` online (PID 2963101, 0 restarts, the F1 process — undisturbed by this operation), and the agent log shows normal scheduler cycles completing after the removal.
- **No collateral change:** repository working tree clean; no other file was modified or deleted.
- **Evidence integrity:** all prior manifests (V1, V3, Stage A, remediation, F1, F2) re-verified OK after this operation, and the engagement EvidenceStore hash chain verifies at its new version with the removal recorded.

## 5. Evidence

Captures: `evidence/clavis-f2-removal-pre.txt` (all pre-removal checks), `evidence/clavis-f2-removal-post.txt` (removal + post-verification), hashed with this report in `evidence/clavis-stagea/MANIFEST-F2-REMOVAL.sha256`. The hashes and metadata in §2 are the permanent record of the removed files; their contents were never preserved and cannot be recovered from this evidence.

**F2 status: CLOSED** — investigation complete, rotation determined unnecessary (and impossible for the deleted key), removal executed and verified. F3–F6 remain unapproved; Stage B remains unauthorised.
