# Publication note — SECINV S4 Clavis Agent assessment

**This note was added at publication time (2026-12-05). It is not one of the original deliverables.**

## Provenance

The four assessment documents in this directory — and the raw preparation captures under `evidence/` — were authored on 2026-12-05 as part of the MUSE programme's SECINV S4 preparation and were originally committed in the MUSE programme's own local repository (no remote), branch `master`, commit:

`e5b576f6f41b1f20f94bb88e18b1c588451ff21c`

They were **not** part of this repository, and were not part of the deployed commit they describe. They were published here on 2026-12-05 at the owner's direction after a review correctly observed their absence from this repository.

## What they describe

The documents assess the Clavis agent **as deployed on node1** at git HEAD `a0fd852` (working tree clean; PM2 and package versions 0.3.0) at survey time, 2026-12-05. This repository's `main` has since advanced beyond the deployed commit (PRs #31 and #32); the documents describe the deployment, not current `main`.

## Hash verification

`MANIFEST.sha256` is the original manifest, byte-identical to the original. Its paths refer to the original MUSE-repository layout; the mapping to this directory is:

| Manifest path | Published path |
|---|---|
| `CLAVIS-AGENT-ASSET-INVENTORY.md` | `./CLAVIS-AGENT-ASSET-INVENTORY.md` |
| `CLAVIS-AGENT-ATTACK-SURFACE.md` | `./CLAVIS-AGENT-ATTACK-SURFACE.md` |
| `CLAVIS-AGENT-SECURITY-HYPOTHESES.md` | `./CLAVIS-AGENT-SECURITY-HYPOTHESES.md` |
| `SECINV-S4-ENGAGEMENT-PREP.md` | `./SECINV-S4-ENGAGEMENT-PREP.md` |
| `evidence/clavis-prep/01-process.txt` | `./evidence/01-process.txt` |
| `evidence/clavis-prep/02-deployment.txt` | `./evidence/02-deployment.txt` |
| `evidence/clavis-prep/03-surface.txt` | `./evidence/03-surface.txt` |
| `evidence/clavis-prep/04-code.txt` | `./evidence/04-code.txt` |

Every file's SHA-256 matches the manifest entry under this mapping (verified before and after publication). The four documents are byte-identical to the originals.

## Status

The engagement described in `SECINV-S4-ENGAGEMENT-PREP.md` is **proposed, not authorised**. No active testing has been performed. No secret values appear in any published file — the preparation recorded secret-bearing files by name, permissions and variable names only.
