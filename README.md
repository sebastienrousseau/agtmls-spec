<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/logos/agtmls.svg" alt="AgtMLS logo" width="128" />
</p>

<h1 align="center">agtmls-spec</h1>

<p align="center">
  The normative specification for AgtMLS agent skills, rules as data, JSON schemas and the L1 to L5 conformance corpus.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/agtmls-spec/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/agtmls-spec/ci.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="https://github.com/sebastienrousseau/agtmls-spec/releases"><img src="https://img.shields.io/github/v/release/sebastienrousseau/agtmls-spec?style=for-the-badge&color=fc8d62&logo=github&label=Release" alt="Release" height="28" /></a>
  <a href="https://sebastienrousseau.com/agtmls/"><img src="https://img.shields.io/badge/docs-reference-blue.svg?style=for-the-badge&labelColor=555555&logo=markdown" alt="Docs" height="28" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/agtmls-spec"><img src="https://img.shields.io/ossf-scorecard/github.com/sebastienrousseau/agtmls-spec?style=for-the-badge&label=OpenSSF%20Scorecard&logo=openssf" alt="OpenSSF Scorecard" height="28" /></a>
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
  <a href="docs/POLICIES.md"><img src="https://img.shields.io/badge/python-3.10%2B-93450a.svg?style=for-the-badge&logo=python" alt="Python 3.10+" height="28" /></a>
</p>

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/images/ecosystem-architecture-v1.svg" alt="AgtMLS Eight-Repository Lockstep Ecosystem Architecture" width="100%" />
</p>

---

## Contents

**Getting started**

- [Install](#install): git clone or submodule pin for conforming tools and CI
- [Requirements](#requirements): toolchain floor, platforms
- [Quick Start](#quick-start): validate the corpus and replay differential conformance

**The agtmls-spec ecosystem**

- [The agtmls-spec ecosystem](#the-agtmls-spec-ecosystem): all eight lockstep AgtMLS repositories

**Library reference**

- [Capabilities at a glance](#capabilities-at-a-glance): the current surface by theme
- [Ecosystem comparison](#ecosystem-comparison): short matrix; full table at [`docs/COMPARISON.md`](docs/COMPARISON.md)
- [Benchmarks](#benchmarks): performance budgets and measurement policy
- [Features](#features): core design, contracts and guarantees
- [Configuration](#configuration): options, inputs and environment variables
- [Examples](#examples): runnable examples and fixtures

**Operational**

- [When not to use agtmls-spec](#when-not-to-use-agtmls-spec): explicit boundaries and non-goals
- [Development](#development): local commands, tests and CI gates
- [Security](#security): vulnerability reporting, boundaries and supply-chain controls
- [Documentation](#documentation): reference docs and shared implementation plan
- [Stability guarantees](#stability-guarantees): SemVer axis, output stability and toolchain floor
- [License](#license)

---

## Install

### As a pinned specification checkout

```bash
git clone --branch v0.0.36 https://github.com/sebastienrousseau/agtmls-spec.git
```

Set `AGTMLS_SPEC=/path/to/agtmls-spec` when running `agtmls-core`, `agtmls-wasm`,
`agtmls-lsp`, or `agtmls-mcp` against a pinned rule set.

---

## Requirements

- **Python 3.10+** (standard library only) for `conformance/` validators and `run.py`.
- **Zero runtime dependencies.** This repository contains no runtime code; it is the normative arbiter.

---

## Quick Start

```bash
# Validate every corpus manifest offline
python3 conformance/validate-corpus.py
python3 conformance/validate-advisories.py
python3 conformance/validate-attestations.py
python3 conformance/validate-signatures.py

# Replay differential conformance across Python and Rust implementations
python3 conformance/run.py --python ../agtmls --rust ../agtmls-core/target/release/agtmls-rs
```

---

## The agtmls-spec ecosystem

Four surfaces (CLI, LSP, MCP, WASM) across Python and Rust must agree on what a skill is, what its content address is, and what counts as a security finding. `agtmls-spec` is the single normative source shared by all eight repositories.

| Component | Purpose | Use case |
| :--- | :--- | :--- |
| [`agtmls`](https://github.com/sebastienrousseau/agtmls) | The registry, CLI and reference implementation (Python) | Install, verify and audit skills |
| [`agtmls-spec`](https://github.com/sebastienrousseau/agtmls-spec) | Normative documents, rules as data, schemas, conformance corpus | Implement a conforming tool |
| [`agtmls-core`](https://github.com/sebastienrousseau/agtmls-core) | Rust engine: digest, rules, analyzers, lockfile | Embed verification in a Rust tool |
| [`agtmls-wasm`](https://github.com/sebastienrousseau/agtmls-wasm) | `@sebastienrousseau/agtmls-wasm`, the engine compiled to WebAssembly | Run the analyzer in Node or a browser |
| [`agtmls-action`](https://github.com/sebastienrousseau/agtmls-action) | GitHub Action emitting SARIF to code scanning | Audit skills in pull requests |
| [`agtmls-mcp`](https://github.com/sebastienrousseau/agtmls-mcp) | Model Context Protocol server over stdio | Give an agent registry tools and resources |
| [`agtmls-lsp`](https://github.com/sebastienrousseau/agtmls-lsp) | Language server: diagnostics, frontmatter completion, code actions | Author skills in an editor |
| [`agtmls-scorecard`](https://github.com/sebastienrousseau/agtmls-scorecard) | Automated rubric scorer against `agtmls/docs/SCORECARD.md` | Gate repository quality in CI |

---

## Capabilities at a glance

| Area | Capability | Status |
| :--- | :--- | :--- |
| Specification | Normative chapters `01-skill.md` through `11-attestations.md` (including Spec 4.13 binary skip and 4.14 `AGT-DRIFT`) | Shipped |
| Rules as data | 57 TOML security rules in `rules/` with mandatory self-test examples | Shipped |
| Schemas | Machine-readable JSON schemas under `schema/` | Shipped |
| Conformance | L1 to L5 differential test corpus (96 vectors including evasion variants) | Shipped |

---

## Ecosystem comparison

`agtmls-spec` separates normative format, digest, lockfile and rule definitions from implementations so Python and Rust stay byte-identical.

| Implementation | Language | Claimed & Verified Level |
| :--- | :--- | :---: |
| [`agtmls`](https://github.com/sebastienrousseau/agtmls) | Python (stdlib only) | L5 |
| [`agtmls-core`](https://github.com/sebastienrousseau/agtmls-core) | Rust | L5 |

See [`docs/COMPARISON.md`](docs/COMPARISON.md) for the complete family matrix.

---

## Benchmarks

Corpus validation runs offline in under 1 second using Python stdlib only. Every PR replays the full differential suite against both `agtmls` and `agtmls-core`; any disagreement fails the build.

---

## Features

### Normative documents

| Document | Defines |
| :--- | :--- |
| [`spec/01-skill.md`](spec/01-skill.md) | `SKILL.md`: frontmatter, body budget, progressive disclosure |
| [`spec/02-metadata.md`](spec/02-metadata.md) | `metadata.json`: `safety_policy`, `bundle`, `maturity` |
| [`spec/03-integrity.md`](spec/03-integrity.md) | The skill digest algorithm |
| [`spec/04-rules.md`](spec/04-rules.md) | Analyzer rule identifiers, severities, binary skip (4.13) and drift (4.14) |
| [`spec/05-index.md`](spec/05-index.md) | `index.json` registry format |
| [`spec/06-lockfile.md`](spec/06-lockfile.md) | `.agtmls/manifest.json` install lockfile |
| [`spec/07-conformance.md`](spec/07-conformance.md) | How an implementation claims and proves a conformance level |

### Conformance levels

| Level | Name | Requires |
| :--- | :--- | :--- |
| **L1** | Reader | Parses skills and index correctly (`frontmatter`, `index`) |
| **L2** | Verifier | L1, plus digests match the normative vectors (`digest`) |
| **L3** | Analyzer | L2, plus the full security corpus including evasions |
| **L4** | Registry | L3, plus install, lockfile and verification semantics |
| **L5** | Trust | L4, plus index signatures, advisories and attestations |

---

## Configuration

| Variable | Effect |
| :--- | :--- |
| `AGTMLS_SPEC` | Path to a local `agtmls-spec` checkout used by downstream Rust, WASM, LSP and MCP tools |

---

## Examples

- [`corpus/security/`](corpus/security/): security detection and evasion manifests
- [`corpus/digest/`](corpus/digest/): deterministic SHA-256 content-address vectors
- [`corpus/frontmatter/`](corpus/frontmatter/): parser agreement vectors
- [`rules/`](rules/): 57 self-tested TOML rule definitions

---

## When not to use agtmls-spec

- **Model routing policies.** How an agent chooses which skill to load is a model behaviour, not a wire format.
- **Skill authoring prose.** This specification defines what a skill is structurally and securely, not domain content.

---

## Development

```bash
python3 conformance/validate-corpus.py
python3 conformance/validate-advisories.py
python3 conformance/validate-attestations.py
python3 conformance/validate-signatures.py
```

See [`DEVELOPMENT.md`](DEVELOPMENT.md) for full contributor guidance.

---

## Security

Every security rule carries mandatory `true_positive` and `false_positive` self-tests verified at load time, plus evasion vectors (split lines, alternate invisible channels, malicious non-markdown files). CI verifies signed commits, CodeQL, and OpenSSF Scorecard under `harden-runner` `egress-policy: block`.

Report vulnerabilities according to [`SECURITY.md`](SECURITY.md).

---

## Documentation

| Document | Purpose |
| :--- | :--- |
| [`spec/`](spec/) | Normative specification chapters |
| [`rules/`](rules/) | 57 TOML security rule definitions |
| [`schema/`](schema/) | JSON schemas |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Toolchain setup and local CI reproduction |
| [`docs/POLICIES.md`](docs/POLICIES.md) | Toolchain floor, dependency and support policies |
| [`docs/COMPARISON.md`](docs/COMPARISON.md) | Ecosystem comparison context |
| [`AGENTS.md`](AGENTS.md) | Invariants for AI-assisted contributors |
| [`SECURITY.md`](SECURITY.md) | Private disclosure policy and trust boundaries |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Pull request and commit signing guidelines |
| [`CHANGELOG.md`](CHANGELOG.md) | Per-release history |
| [`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md) | Shared family roadmap and scored audit |

---

## Stability guarantees

- **Repository release (`CITATION.cff`):** moves in lockstep with all eight AgtMLS repos on the `0.0.x` patch line.
- **Format version (`spec_version`):** moves independently and slowly; rule identifiers (`AGT-*`) are permanent and never reused.

---

## License

Dual-licensed under the **Apache License, Version 2.0** and the **MIT License**,
at your option:

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

<p align="right"><a href="#contents">Back to Top</a></p>
