<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# AGENTS.md

`agtmls-spec` is the normative specification, rules-as-data catalogue (57 TOML rules), JSON schemas, and L1 to L5 conformance corpus for the AgtMLS family. Read this file in full before changing anything.

## Master Standards and Authoritative Sources of Truth

All contributions to `agtmls-spec` MUST comply with the maintainer's portfolio
standards published in
[`sebastienrousseau/standards`](https://github.com/sebastienrousseau/standards):

- [`AGENTS.md`](https://github.com/sebastienrousseau/standards/blob/main/AGENTS.md): Code Repositories Standard
- [`README-TEMPLATE.md`](https://github.com/sebastienrousseau/standards/blob/main/README-TEMPLATE.md): Canonical README Standard
- [`REPO-STANDARD.md`](https://github.com/sebastienrousseau/standards/blob/main/REPO-STANDARD.md): Repository Gold Standard
- [`PR-TEMPLATE.md`](https://github.com/sebastienrousseau/standards/blob/main/PR-TEMPLATE.md): Pull Request Specification
- [`IMPLEMENTATION-PLAN-TEMPLATE.md`](https://github.com/sebastienrousseau/standards/blob/main/IMPLEMENTATION-PLAN-TEMPLATE.md): Implementation Plan Standard

## Core Invariants

1. **Strict SemVer lockstep sequencing**: Public releases stay on the `0.0.x`
   line, advance by exactly `0.0.1`, and ship in lockstep across all eight
   AgtMLS family repositories (`Decision D18`). `v0.1.0` is forbidden until
   `v0.0.999` exists.
2. **Dependency discipline**: Add no third-party dependency of any kind
   (runtime, build, test, CI action, tool) without explicit human approval
   (`AGENTS.md` section 11).
3. **Preserve dual licensing**: The repository is dual-licensed under
   `Apache-2.0 OR MIT`. Every file declares an SPDX license header or is
   covered by `REUSE.toml`.
4. **Four engineering principles**: Data first, simplicity first, surgical
   changes, show me the code (`AGENTS.md` section 12).
5. **Signed commits and tags**: All maintainer commits and release tags are
   signed with keys listed in `KEYS.asc`.

6. **Permanent rule identifiers**: Rule IDs (`AGT-*`) are never reused, including after withdrawal.

## Before You Claim To Be Done

Run the repository verification gate locally and report exact observed output:

```console
python3 conformance/validate-corpus.py && python3 conformance/validate-advisories.py && python3 conformance/validate-attestations.py && python3 conformance/validate-signatures.py
```

Before starting any task, check open Dependabot PRs, security alerts, open
issues, and CI status on `main` (`AGENTS.md` section 0), and fix hygiene
issues first.

## Handover Commands

Handover commands left to the human go into `/tmp/agtmls-spec/<script-name>.sh` and
are invoked with `zsh /tmp/agtmls-spec/<script-name>.sh`.
