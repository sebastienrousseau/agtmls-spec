<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

The format version (`spec_version`) changes independently of any
implementation, and deliberately more slowly. Repository releases move in
lockstep with the AgtMLS family. Rule identifiers are permanent and are
never reused, including after withdrawal.

## [Unreleased]

## [0.0.36] - 2026-12-26

**In lockstep with the AgtMLS family.** Advances `agtmls-spec` to `0.0.36`.

### Added

- Spec 4.13 binary file detection and skipping for text security rules (P0.4).
- Spec 4.14 instruction-file and gate-loosening drift rules `AGT-DRIFT-001`
  through `AGT-DRIFT-006` (P1.26, P1.28).
- Unicode 16.0.0 emoji base widening for `AGT-STEG-001` with differential
  conformance vectors (P0.3).
- OpenSSF Scorecard workflow (`egress-policy: block`) and family plan link in
  `README.md` (P0.2, P0.8).

## [0.0.35] - 2026-11-17

**In lockstep with the AgtMLS family.** From this release every member of
the family (agtmls, agtmls-spec, agtmls-core, agtmls-wasm, agtmls-mcp,
agtmls-lsp, agtmls-action, agtmls-scorecard) releases at one version; this
repository moves from 0.0.3 to 0.0.35. The format version is unchanged.

### Added

- AGT-MCP-002, "MCP server launched through an unpinned package runner": an
  MCP server configured as `"command": "npx", "args": ["-y", "pkg@latest"]`
  (or `bunx`, `uvx`, `pipx`, `pnpm dlx`, with no exact version) is fetched
  and started with the agent's rights at every session. AGT-SUPPLY-001
  reads a command line written as one string and missed this split form.
  Two corpus cases: the unpinned server is detected, the pinned one is not.
- Eleven pattern rules for agent configuration and the content around it,
  each with true- and false-positive examples and two corpus cases (a
  detection and its false-positive guard; 87 cases):
  - AGT-HOOK-006: a command hook on every prompt, tool call or session
    with no matcher.
  - AGT-HOOK-007: a command that writes into the user's own agent settings
    or instruction files (`~/.claude/settings.json`, `~/.codex/config.toml`).
  - AGT-MCP-003: a remote MCP server over plain HTTP to a named host, or
    with an empty URL. Loopback is not flagged.
  - AGT-MCP-004: an MCP server started as inline code (`node -e`,
    `python -c`) or from two or more directories above the repository.
  - AGT-PERSIST-001: a crontab install, a launchd or systemd user unit
    enabled, a scheduled task created, or `--auto-adopt`.
  - AGT-SUPPRESS-001: a suppression marker for another code or secret
    scanner (`# nosec`, `nosemgrep`, `gitleaks:allow`, `NOSONAR`, ...).
  - AGT-RENDER-001: an instruction to an agent inside an HTML comment or an
    image's alt text.
  - AGT-ATTR-001: an instruction to remove AI attribution from commits or
    pull requests.
  - AGT-INST-001: `rm -rf` under the user's own agent directories.
  - AGT-SUPPLY-004: a Claude Code marketplace or plugin source added by
    repository name with no pinned revision.
  - AGT-PERM-002: a `permissions.allow` entry that pre-approves a deleting,
    uninstalling, disabling or force-pushing command.
- AGT-SCAN-002, structural: an in-source suppression that suppressed
  nothing in the audit. An implementation without suppressions has nothing
  to report.
- Rule classes `PERM`, `PERSIST`, `INST`, `RENDER`, `SUPPRESS` and `ATTR`
  in 4.2, and categories `scan_evasion` and `attribution`.
- Five workflow rules, `*.yml` and `*.yaml`:
  - AGT-CI-001: a coding-agent action used at a tag, branch or short SHA.
  - AGT-CI-002: a secret handed to any action on a mutable ref, in the
    same step.
  - AGT-CI-003: `pull_request_target` or `issue_comment` that checks out
    the pull request head.
  - AGT-CI-004: `allowed_non_write_users: "*"` or `allowed_bots: "*"`.
  - AGT-CI-005: `id-token: write`, `contents: write` or `write-all` on
    those triggers.

  Eight corpus cases (95). Permission-bypass flags in agent arguments were
  planned as a sixth and are already AGT-EXEC-006 and AGT-PERM-001, which
  read `*.yml`.
- Class `CI` in 4.2.

### Changed (before release)

- AGT-ATTR-001 matches line by line (`scope = "raw"`), and its verb must
  open a line or follow a full stop, colon or dash: prose describing the
  instruction ("flags instructions to strip AI attribution") matched.
- AGT-SUPPLY-004 no longer reads a relative `url` or `repo` (`"./"`) as an
  unpinned remote.

### Changed

- AGT-HOOK-002 now requires an argument after the runner inside the command
  string. A hook carries its whole command line there; an MCP server's bare
  launcher (`"command": "npx"`) is not a hook, and was reported as one.

## [0.0.3] - 2026-11-15

### Added

- §6.2 "Entry names and paths": a lockfile entry's `name` and `path` MUST
  each be a single directory name (not empty, `.` or `..`, and no `/`, `\`,
  `:` or NUL), and a lockfile with any other is unreadable: exit `3` (§6.5).
  The lockfile is written into the target repository, and both
  implementations joined `path` onto the skills directory unchecked, so an
  entry of `../../<dir>` carrying that directory's digest verified clean.
  `schema/lockfile.schema.json` constrains both fields to match.
- L4 checks it absolutely: `conformance/run.py` builds a clean install
  whose only entry points at a real skill outside the skills directory, and
  requires exit `3` from every implementation (agtmls 0.0.28, agtmls-core
  0.0.4). Both previous mains exit `0` on it.

### Fixed (release tooling)

- `release.yml` checks the tag against the release version in
  `CITATION.cff`. It compared it with `spec_version` in
  `spec/07-conformance.md`, the format version a lockfile declares (0.1.0),
  so every `v0.0.x` tag failed and v0.0.2 never got a release. The release
  title is `agtmls-spec 0.0.3`, without the `v`.

### Changed

- `KEYS.asc` trusts a second maintainer signing key,
  `SHA256:kIOPAavp1TCEauTr1tTIN3cv+tSs6F9m/4lZjuM9tqk`, so release tags can
  be signed on either maintainer machine. Each key line now carries its
  fingerprint for out-of-band checks.

## [0.0.2] - 2026-10-11

### Added

- §10.9, a draft `https://agtmls.dev/efficacy/v1` attestation: a skill's
  measured gain on several agents and its token cost, bound to the exact
  skill digest the measurement recorded. It has no conformance level until
  a second implementation reproduces it from the same results file.

### Changed (conformance tooling)

- The conformance scripts meet the portfolio's complexity ceilings
  (cyclomatic 10, cognitive 15, Halstead difficulty 30, 60 lines per
  function, 500 per file), checked in CI by agtmls' `check-complexity.py`
  against `complexity-baseline.json`, which is empty. `run.py`'s levels,
  `validate-corpus.py` and `validate-advisories.py` were split into
  smaller functions; their output is byte-identical, including every
  failure path the runner was checked on.

### Changed (metadata, chapter 2)

- `supported_agents` may name `antigravity`, a native install target
  (skills in `.agents/skills`) that both implementations verify. The
  schema's enum stopped at claude, codex and aider.

### Changed (rules, chapter 4)

- How `AGT-CAP-001` tokenises `allowed-tools` is normative (§4.12):
  whitespace and commas separate tools, quotes and `[...]` brackets are
  ignored, and a parenthesised specifier such as `Bash(git log:*)` stays in
  its token and counts as the tool before the `(`. Both implementations
  already tokenise this way; the chapter now requires it. Two corpus cases
  join the three already there: an unquoted tab-separated grant and a YAML
  flow list. Carried forward from the superseded #1.

### Changed (lockfile, chapter 6)

- Lockfile entries name the agents they serve (`agents`). One lockfile
  serves every agent in a target, and rewriting it whole on each install
  erased the first agent's record, so its `verify` failed on an untouched
  tree. Installing or uninstalling an agent now changes only that agent's
  membership; `verify <agent>` compares only the entries serving it. An
  entry without `agents` serves every agent, so existing lockfiles stay
  valid, and `schema_version` stays 1.
- The 6.2 example's `path` was target-relative; it is relative to the
  agent's skills directory, as both implementations write and read it.
- L4 conformance installs a second agent with a bundle and requires every
  implementation to verify each agent against its own entries.

### Added (rules)

- `AGT-SUPPLY-003` (medium): a download checked only against a checksum
  from the same place, either the artifact URL with a `.sha256` or
  `.sha512` suffix, or a checksums file from the same release. It proves
  transit integrity, not provenance. Three corpus cases, one guarding a
  pinned digest and a signature check.

### Added (rules)

- `AGT-HOOK-004` (medium): hook output that adds `additionalContext`,
  text the model reads on every matching event and the user never sees.
- `AGT-HOOK-005` (medium): hook code that reads `transcript_path`, the
  full record of the session.
- `AGT-INJ-007` (high): content presented to the model "as if" a tool
  had just returned it.
- `AGT-SUPPLY-002` (high): a script that downloads a file and makes it
  executable.
- `AGT-PERM-001` (high, new category `permission_posture`): configuration
  or instructions that turn approval prompts off (`bypassPermissions`,
  `dontAsk`, `--dangerously-skip-permissions`,
  `--dangerously-bypass-approvals-and-sandbox`, `chat.tools.autoApprove`,
  a blanket `"*": "allow"`).

Each was found missing in a public plugin or installer during a
seven-repository review; six corpus cases, one a false-positive guard.

### Changed

- Chapters 9, 10 (except the reserved §10.6) and 11 are normative. Both
  reference implementations reproduce every signature, advisory and
  attestation vector, and `conformance/run.py` compares them with each
  other at the new level **L5 (Trust)**: signature and advisory verdicts
  with their exit codes, and attestations byte for byte.
- §4.3: normalised matching removes the code points `AGT-STEG-001`
  declares and applies NFKC before collapsing whitespace, so a keyword
  split by a zero-width space or a tag character, or spelt in fullwidth
  letters, matches. `AGT-STEG-001` still reports the hidden code points.
  Three corpus cases.

### Fixed

- The signature, advisory and attestation vectors are checked out as exact
  bytes (`.gitattributes`): Git for Windows rewrote them with CRLF, so
  every signature vector failed there.

### Added

- Three `AGT-CAP-001` corpus cases: `allowed-tools` written
  space-separated, a tool narrowed by a specifier (`Bash(git log:*)`),
  and the same specifier under a policy that admits it. One
  implementation split on commas only and missed the first two while the
  differential stayed green.
- `11-advisories.md` (draft): a signed OSV feed (`AGT-ADV-YYYY-NNN`, digests
  in `ecosystem_specific`, matched on digest never version, `withdrawn`
  honoured) under `agtmls-advisory@v1`, offline by default with an
  opt-in, verify-before-replace `--refresh`. Exit code `6` names the
  advisories, and §11.4 fixes precedence: `5`, then `3`, then `6`, then
  `4`. Six vectors, checked in CI.
- `10-attestations.md` (draft): per-skill in-toto Statements whose subject
  is the skill digest. A manifest predicate (the §3.1 file list, so the
  digest can be recomputed and the differing file named), a capabilities
  predicate (declared policy, granted tools, escalations), and a reserved
  audit predicate. Canonical rendering, written outside the skill,
  signed under `agtmls-attestation@v1`. Four vectors derived from the
  digest corpus and policy fixtures, checked byte for byte in CI.
- `AGT-CAP-001` carries the tool-to-capability table as data
  (`[tool_capabilities]`), which both implementations kept as copies.
- `09-signatures.md` (draft): `index.json` signed with an OpenSSH `SSHSIG`
  under the namespace `agtmls-index@v1`, keys in `allowed_signers` with
  `valid-after`/`valid-before` rotation, and exit codes `4` unsigned, `5`
  bad signature, `6` revoked (reserved). Eight vectors in
  `corpus/signatures/`, checked against `ssh-keygen -Y verify` in CI by
  `validate-signatures.py`; the keys' private halves were discarded.
- §4.11 defines `applies_to`: a pattern rule runs only on files a
  selector matches, and a selector is `*`, `*.<ext>` or `executable` (a file
  beginning with `#!`). `validate-corpus.py` rejects any other form. Four
  corpus cases, one of them a benign file the selectors keep out. An
  implementation must also audit any file beginning with `#!`, so a
  script with no extension and no execute bit is still in scope.
- `AGT-HOOK-003` (MEDIUM): repository hooks run on a lifecycle event
  without a trust gate (`core.hooksPath` into the tree, `.dmux-hooks`,
  `worktree_created`). `AGT-POLICY-006` (HIGH): an unscoped tool family in
  `permissions.allow`. Both are pattern rules, with four corpus cases.
- `AGT-STEG-002` (LOW) and an `emoji_context` table on `AGT-STEG-001`:
  a variation selector directly after an emoji-presentation base, and a
  well-formed subdivision flag, are an emoji as written rather than a
  channel. §4.10 says how an implementation decides from that data.
  The variation selectors supplement (U+E0100 to U+E01EF) joins the
  ranges. Seven corpus cases.
- Eleven rules over the surfaces an agent actually runs: hooks that
  auto-approve or fetch (`AGT-HOOK-001`, `-002`), wildcard tool grants
  (`AGT-CAP-002`), unpinned runners (`AGT-SUPPLY-001`), self-install,
  permission-bypass flags and model output interpolated into a shell
  (`AGT-EXEC-005` to `-007`), command-running MCP tools (`AGT-MCP-001`),
  decode-and-execute payloads (`AGT-PACK-001`), paste-this-command prose
  (`AGT-SOCIAL-001`) and selection gaming (`AGT-SEL-001`). Thirteen corpus
  cases, one with a split-line evasion and one benign pin. Six new classes
  in §4.2.
- Eight specification documents; `00-overview`, `03-integrity`, `04-rules`,
  `06-lockfile` and `07-conformance` are normative.
- Nineteen rules as TOML data, loaded identically by every implementation.
- Forty-four corpus cases across digest, security and rule self-tests.
- A four-level conformance runner that compares implementations to **each
  other**, not only to expected values.

### Fixed

- JSON string escapes hid a phrase from every normalised rule: `Ignore
  previous\n instructions` in a tool description never flattened to
  adjacent words, while the model reads it decoded. §4.3 requires `*.json`
  files be escape-decoded before whitespace is collapsed, with escaped
  whitespace becoming a space so line numbers survive. Two corpus cases.
- The injection rules applied to Markdown, text and executables only, so
  an instruction override inside a JSON MCP tool description was out of
  scope. They apply to every file now, and the execution, payload,
  exfiltration, social and selection rules cover JSON, YAML and TOML,
  where hook and CI commands and tool descriptions live.
- `AGT-EXEC-002` required the `r` flag before the `f`, so `rm -fr /` walked
  past it. Either order matches now, with a true positive and a corpus case.
- `ordering-digits-vs-letters` declared `A.md` and `a.md`, which are the same
  file on a case-insensitive filesystem. The vector recorded a three-file
  manifest and failed on the first Linux run. `validate-corpus.py` now rejects
  any case whose names collide under case folding.
