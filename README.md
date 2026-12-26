<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<h1 align="center">agtmls-spec</h1>

<p align="center">
  The normative specification for AgtMLS agent skills, and the conformance
  corpus that proves an implementation follows it.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/agtmls-spec/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/agtmls-spec/ci.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="https://github.com/sebastienrousseau/agtmls-spec#readme"><img src="https://img.shields.io/badge/docs-reference-blue.svg?style=for-the-badge&labelColor=555555&logo=markdown" alt="Docs" height="28" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/agtmls-spec"><img src="https://img.shields.io/ossf-scorecard/github.com/sebastienrousseau/agtmls-spec?style=for-the-badge&label=OpenSSF%20Scorecard&logo=openssf" alt="OpenSSF Scorecard" height="28" /></a>
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
</p>

This repository contains no runtime code. It exists because four surfaces —
a CLI, a language server, an MCP server and a WASM module — will need to agree
about what a skill *is*, what its content address is, and what counts as a
finding. Without a single normative source and a shared corpus, that agreement
decays quietly: a payload one implementation blocks becomes one another calls
clean, and nobody notices until it matters.

## Why this exists

Four surfaces will need to agree about what a skill is: a CLI, a language
server, an MCP server and a WASM module, across two implementation languages.
Without a normative source and a shared corpus they agree only by coincidence,
and the divergence shows up as a security hole — a payload one implementation
blocks is one another calls clean, and because both still pass their own test
suites, nothing reports a problem.

This repository has **no runtime code**. It is the arbiter.

## What is normative here

| Document | Defines |
| :--- | :--- |
| [`spec/01-skill.md`](spec/01-skill.md) | `SKILL.md`: frontmatter, body budget, progressive disclosure |
| [`spec/02-metadata.md`](spec/02-metadata.md) | `metadata.json`: `safety_policy`, `bundle`, `maturity` |
| [`spec/03-integrity.md`](spec/03-integrity.md) | The skill digest algorithm |
| [`spec/04-rules.md`](spec/04-rules.md) | Analyzer rule identifiers, severities, categories |
| [`spec/05-index.md`](spec/05-index.md) | `index.json` registry format |
| [`spec/06-lockfile.md`](spec/06-lockfile.md) | `.agtmls/manifest.json` install lockfile |
| [`spec/07-conformance.md`](spec/07-conformance.md) | How an implementation claims a conformance level |

Machine-readable schemas live in [`schema/`](schema/). Rules are **data**, not
code: [`rules/`](rules/) holds one TOML file per rule, loaded identically by
every implementation, so adding a rule never means writing the same regex
twice in two languages.

## The corpus is the contract

| Corpus | Cases | Proves |
| :--- | ---: | :--- |
| [`corpus/security/`](corpus/security/) | 16 | The analyzer detects what it claims, and stays quiet on benign input |
| [`corpus/digest/`](corpus/digest/) | 12 | Two implementations compute the same content address |
| [`corpus/frontmatter/`](corpus/frontmatter/) | 10 | Parsers agree on the same inputs |

A corpus case is a data manifest, not a directory of fixture files. Two
reasons: a fixture with deliberately malformed JSON or an unsigned shell
script would fail the host repository's own validators, and a
language-independent manifest can be replayed against any implementation,
including ones that do not exist yet.

The security corpus deliberately includes **evasion variants** — a payload
split across a newline, alternate invisible-character channels, malicious code
in a non-markdown file. Testing each rule against one canonical string proves
the regex compiles and nothing else; the AgtMLS analyzer passed exactly that
kind of test while three independent evasions walked through it.

## Conformance levels

| Level | Name | Requires |
| :--- | :--- | :--- |
| **L1** | Reader | Parses skills and index correctly (`frontmatter`, `index`) |
| **L2** | Verifier | L1, plus digests match the normative vectors (`digest`) |
| **L3** | Analyzer | L2, plus the full security corpus including evasions |
| **L4** | Registry | L3, plus install, lockfile and verification semantics |
| **L5** | Trust | L4, plus index signatures, advisories and attestations (`signatures`, `advisories`, `attestations`) |

An implementation publishes `conformance.json` declaring its level. The runner
recomputes it. **A claimed level that differs from the computed level is a
build failure** — the point of a conformance claim is that it is checked.

## Implementations

| Implementation | Language | Level |
| :--- | :--- | :--- |
| [`agtmls`](https://github.com/sebastienrousseau/agtmls) | Python (stdlib only) | L5 |
| [`agtmls-core`](https://github.com/sebastienrousseau/agtmls-core) | Rust | L5 |

Both are replayed against this corpus in CI. **If they disagree, both builds
fail.** That is the mechanism that keeps two implementations from becoming two
products.

## What this does not specify

**Routing.** How an agent decides which skill to load is a model behaviour,
not a wire format. Freezing a guess about it into a specification would be
worse than saying nothing, and it is the part most likely to change.

**Skill content.** This says what a skill *is*, not what a good one contains.

## Versioning

This specification versions independently of any implementation, and
deliberately more slowly. Implementations declare a compatible range.

The repository's release number (CITATION.cff) is not this
version: it moves in lockstep with the AgtMLS family, one release for
every member. The format version (`spec_version`) follows the rules below.

- **Patch** — editorial only; no behaviour change.
- **Minor** — new rules, new optional fields, new corpus cases. Backwards
  compatible for readers.
- **Major** — a change that makes a previously conformant implementation
  non-conformant. Requires a migration note in `spec/`.

Rule identifiers are permanent. A withdrawn rule is marked withdrawn and its
identifier is **never reused**.

## Implementation plan

Family roadmap, scored audits and cross-repository milestones live in
[`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md).

## Licence

Apache-2.0 OR MIT.
