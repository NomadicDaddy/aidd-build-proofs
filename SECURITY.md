# Security policy

This repository publishes sanitized historical build evidence. A missed credential, private path,
machine identifier, personal address, private network address, or unrelated project reference is a
security and privacy issue even when it appears only in a transcript archive.

Do not open a public issue containing the exposed value. Use GitHub private vulnerability reporting
through **Security → Report a vulnerability** and include the affected path or release asset and
enough context to locate the material without repeating the sensitive value unnecessarily.

The maintainer will remove or replace affected release assets, rotate exposed credentials where
applicable, and publish corrected checksums and indexes. Historical source snapshots are otherwise
immutable; corrections to prose or evidence metadata will be documented in the repository history.

## Running a source snapshot

The source snapshots pin the dependency versions they were built with, and they are not updated.
Three of them pin a Vite release affected by
[GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7), a remote code execution
flaw in Vite's development server, and their `dev` scripts start that server with `--host`, which
exposes it to the network:

| Proof                                                                                   | Pinned Vite |
| --------------------------------------------------------------------------------------- | ----------- |
| [A: fresh Habit Tracker](proofs/a-fresh-habit-tracker/README.md)                        | 8.1.2       |
| [C: Spernakit SMB Infrastructure Dashboard](proofs/c-spernakit-smb-dashboard/README.md) | 8.1.2       |
| [G: agent-driven MarginMinder](proofs/g-agent-driven-marginminder/README.md)            | 8.0.16      |

To run one of them, copy the snapshot out of this repository, then raise Vite to a release the
advisory lists as fixed, or remove `--host` from the `dev` script, before you start it. The
snapshots in this repository stay as they were built, so they keep matching their recorded hashes.
