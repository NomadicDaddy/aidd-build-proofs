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
Four of them carry a Vite release affected by
[GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7), a remote code execution
flaw in Vite's development server. Three of their `dev` scripts start that server with `--host`,
which exposes it to the network. The fourth listens only on the local machine unless it is started
with `--host`:

| Proof                                                                                   | Vite   | `dev` uses `--host` |
| --------------------------------------------------------------------------------------- | ------ | ------------------- |
| [A: fresh Habit Tracker](proofs/a-fresh-habit-tracker/README.md)                        | 8.1.2  | yes                 |
| [B: third-party-template Kanban Board](proofs/b-template-kanban-board/README.md)        | 8.1.3  | no                  |
| [C: Spernakit SMB Infrastructure Dashboard](proofs/c-spernakit-smb-dashboard/README.md) | 8.1.2  | yes                 |
| [G: agent-driven MarginMinder](proofs/g-agent-driven-marginminder/README.md)            | 8.0.16 | yes                 |

To run one of them, copy the snapshot out of this repository. Then raise Vite to a release the
advisory lists as fixed, or start it without `--host`, removing it from the `dev` script where it
is there. The snapshots in this repository stay as they were built, so they keep matching their
recorded hashes.
