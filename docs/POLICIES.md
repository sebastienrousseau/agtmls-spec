<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Policies

## Toolchain Floor

Conforming runners require Python 3.10+ (stdlib only) with zero external packages.

## Dependency Discipline

Zero runtime dependencies. Rules are data (`rules/*.toml`), loaded identically by Python and Rust engines.

## Versioning and Support

- Releases follow the strict `0.0.x` patch line in lockstep across all eight
  AgtMLS family repositories (`agtmls`, `agtmls-spec`, `agtmls-core`,
  `agtmls-wasm`, `agtmls-action`, `agtmls-lsp`, `agtmls-mcp`,
  `agtmls-scorecard`).
- Security issues are handled privately per [`SECURITY.md`](../SECURITY.md).
- Dual-licensed under Apache-2.0 OR MIT with SPDX headers and `REUSE.toml`.
