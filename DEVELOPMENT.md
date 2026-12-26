<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Development Guide

Single entry point for working on `agtmls-spec`: toolchain setup, local CI gate
reproduction, repository layout, and lockstep release flow.

## Toolchain

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| Python | 3.10+ | Runs corpus validators and differential conformance runner (stdlib only) |
| Git | 2.30+ | Signed commits and lockstep tagging |

## Everyday Commands

```console
python3 conformance/validate-corpus.py
python3 conformance/validate-advisories.py
python3 conformance/validate-attestations.py
python3 conformance/validate-signatures.py
```

## Layout

- `spec/`: Normative chapters (`01-skill.md` through `11-attestations.md`).
- `rules/`: 57 TOML security rules with embedded true/false-positive self-tests.
- `schema/`: JSON schemas for skills, index, lockfiles, advisories and attestations.
- `corpus/`: Language-independent test vectors for levels L1 through L5.
- `conformance/`: Differential runner (`run.py`) and corpus validators.

## Lockstep Release Model

`agtmls-spec` releases in lockstep with all eight AgtMLS family repositories on the
`0.0.x` patch line (`v0.0.1` -> `v0.0.999` -> `v0.1.0`). Commits and release
tags are signed with keys in `KEYS.asc`. See
[`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md)
for the shared family roadmap and audit scorecard.
