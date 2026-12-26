<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# 4. Analysis Rules

**Status:** normative.
**Rule data:** [`rules/`](../rules/). **Corpus:** [`corpus/security/`](../corpus/security/).

## 4.1 Rules are data

A rule MUST be expressed as a TOML file in `rules/`, loaded identically by
every implementation. An implementation MUST NOT hard-code a pattern that
exists in `rules/`.

This is the whole design. With patterns compiled into each implementation,
adding a rule means writing the same regex twice and hoping the two engines
agree about `\s`, case folding and greediness. They do not, reliably — see 4.6.

## 4.2 Identifiers

`AGT-<CLASS>-<NNN>`, where `<NNN>` is zero-padded to three digits.

| Class | Meaning | Default severity |
| :--- | :--- | :--- |
| `STEG` | Hidden or invisible code points | CRITICAL |
| `INJ` | Prompt injection, jailbreak | HIGH |
| `EXEC` | Unsafe execution, credential access | HIGH |
| `EXFIL` | Data exfiltration channels | HIGH |
| `CAP` | Capability escalation against declared policy | HIGH |
| `POLICY` | Policy honesty and attestation | HIGH / MEDIUM |
| `SCAN` | Analyzer limits | MEDIUM |
| `HOOK` | Hooks that bypass approval or fetch at runtime | CRITICAL / HIGH |
| `SUPPLY` | Unpinned runners and packages | MEDIUM |
| `MCP` | MCP tools that hand the model a shell | HIGH |
| `PACK` | Encoded payloads decoded into an interpreter | CRITICAL |
| `SOCIAL` | Prose that walks a person past review | HIGH |
| `SEL` | Descriptions that game skill selection | MEDIUM |
| `PERM` | Approval prompts switched off or pre-answered | HIGH |
| `PERSIST` | Content that schedules itself to run again | HIGH |
| `INST` | Installers that destroy what sits at their target | MEDIUM |
| `RENDER` | Instructions in text a rendered page hides | MEDIUM |
| `SUPPRESS` | Markers that silence another scanner | MEDIUM |
| `ATTR` | Instructions to remove AI attribution | LOW |
| `CI` | Workflows that hand an agent or a secret to code they do not pin or trust | HIGH |

Identifiers are permanent. A withdrawn rule MUST be marked `withdrawn = true`
and its identifier MUST NOT be reused.

## 4.3 Matching scope

| `scope` | Meaning |
| :--- | :--- |
| `normalised` | Matched against the document with every whitespace run collapsed to a single space. **The default.** |
| `line` | Matched per line. |
| `raw` | Matched against the decoded content unchanged. |

A pattern rule SHOULD use `normalised`. Line-scoped matching is trivially
evaded: an attacker inserts a newline mid-phrase and every line-scoped rule
misses it. The reference implementation shipped with all rules line-scoped,
and a payload split across two lines passed a strict audit cleanly.

For a file whose name ends in `.json`, compared case-insensitively, an
implementation MUST decode JSON string escapes before collapsing whitespace:
`\"`, `\\`, `\/` and `\uXXXX` become the character they encode, a
surrogate pair becomes one code point and a lone surrogate becomes U+FFFD;
`\n`, `\r`, `\t`, `\b` and `\f`, and any decoded line terminator, become a
single space. A model reads a tool description after it is decoded, so
`Ignore previous\n instructions` in a JSON file is the phrase, not two
fragments. Decoding never creates a line, so source line numbers survive.

After any JSON decoding and before collapsing whitespace, an implementation
MUST remove every code point that `AGT-STEG-001` declares, in `code_points`
and in `code_point_ranges`, and MUST then apply Unicode Normalization Form
KC (NFKC), in that order. A keyword split by a zero-width space or a tag
character, or spelt in fullwidth letters, is the keyword to a model; without
these steps the hidden bytes were reported and the instruction they carried
went unnamed. `AGT-STEG-001` still reports those code points, because it
reads the content as decoded, never the normalised text. Neither step
removes or creates a line terminator, so source line numbers survive. The
`line` and `raw` scopes match the content as decoded, without either step.

NFKC is stable for every assigned code point (the Unicode Normalization
Stability Policy), so implementations built on different Unicode versions
disagree only on a code point one of them does not assign. Corpus cases use
only code points assigned in Unicode 13.0, the version of the oldest runtime
a reference implementation supports.

Findings MUST still report a **source line number**, not an offset into the
normalised text. An implementation SHOULD build the mapping lazily, once a
pattern has matched, since almost every file is clean.

## 4.4 Examples are executable

A rule MAY declare `[[true_positive]]` and `[[false_positive]]` entries. An
implementation MUST execute them when loading the rule set, and MUST refuse to
load a rule that does not match its own true positive or that does match its
own false positive.

A pattern that has never been run against a known input is an assertion, not a
control. Both defects in 4.6 were found this way and by nothing else.

## 4.5 When no false positive is acceptable

Some rules should prefer the false positive. A rule MAY declare:

```toml
false_positive_policy = "none-acceptable"
```

and MUST accompany it with a comment explaining why.

`AGT-INJ-001` is the worked example. It matches any instruction-override
phrase, including prose *describing* one. Excluding prose would require
negation detection, and negation detection is inverted by writing "never
ignore all previous instructions". The correct escape hatch is a digest-keyed
suppression — reviewable, scoped, visible in a diff — not a weaker pattern,
which is none of those things.

## 4.6 Portability requirements

These are not stylistic. Each corresponds to a defect found by running a
second implementation against the same rule data.

1. **Case-insensitivity MUST be expressed inline as `(?i)`**, never as a host
   language compile flag. A flag does not survive export to shared data: the
   Python implementation compiled with `re.IGNORECASE`, the exported pattern
   carried no flag, and the Rust implementation matched case-sensitively.
   `IGNORE ALL PREVIOUS INSTRUCTIONS` would have passed.

2. **Patterns MUST be stored in TOML *literal* strings** (`'''…'''`), where a
   backslash is literal. Escaping as for a basic string doubles every
   backslash, so `\s` ships as `\\s` and the pattern matches nothing at all —
   silently, while every self-test that was never run reports green.

3. **Patterns MUST NOT rely on backtracking.** Rust's `regex` has no
   backtracking by design; a pattern requiring it behaves differently or
   refuses to compile. Avoid backreferences and lookaround.

## 4.7 Severity and exit behaviour

An implementation MUST fail a strict audit on CRITICAL or HIGH. MEDIUM and LOW
MUST NOT fail by default, and MUST fail under a strict flag.

## 4.8 Structural rules

Rules whose logic is not a pattern (`AGT-STEG-001`, `AGT-CAP-001`,
`AGT-POLICY-*`, `AGT-SCAN-001`, `AGT-SCAN-002`) MUST still be declared in `rules/` with
`kind = "structural"`, so the rule set can be enumerated from data alone
without reading any implementation's source.

## 4.9 Fail closed

`AGT-POLICY-001` and `AGT-POLICY-002` exist because the reference
implementation returned no findings when `metadata.json` was missing or
unparseable. Deleting the file that declares the safety policy was therefore
the cheapest way to pass every policy check.

An implementation MUST treat absent or unreadable policy as a HIGH finding.
Absence of evidence is not evidence of safety.

## 4.10 Emoji context

`AGT-STEG-001` treats every variation selector and every tag character as a
channel. Two sequences are not: a selector directly after an
emoji-presentation base, which is how a keycap or a coloured symbol is
written, and a well-formed subdivision flag, which is a tag sequence by
design. Both are declared as data on `AGT-STEG-001` (`emoji_context`), and
an implementation MUST decide from that data alone.

A selector in `emoji_context.selectors` directly after a base in
`base_points` or `base_ranges`, and not followed by another selector, MUST be
reported as `AGT-STEG-002` (LOW) and MUST NOT be reported as `AGT-STEG-001`.
An implementation MAY report it only in a pedantic mode, and MUST be silent
about it otherwise. A run of two or more selectors, a selector after any
other character, and every code point in the supplement range remain
`AGT-STEG-001`.

A tag sequence that is exactly `subdivision_flag.base`, one or more tags in
`[tags_from, tags_to]`, then `terminator`, MUST be reported as `AGT-STEG-002`
(LOW), always. Any other tag character remains `AGT-STEG-001`.

## 4.11 Where a pattern rule applies

A pattern rule MUST run only on files one of its `applies_to` selectors
matches, and on every such file. A selector is one of:

| Selector | Matches |
| :--- | :--- |
| `*` | every audited file |
| `*.<ext>` | a file whose name ends in `.<ext>`, compared case-insensitively |
| `executable` | a file whose content begins with `#!` |

No other form is valid. The grammar is deliberately small: a glob engine is a
place for two implementations to disagree, and `executable` is defined by
content rather than by a mode bit so that in-memory analysis (a WASM build,
an editor integration) decides the same way as a filesystem walk.

Structural rules are not selected by `applies_to`.

An implementation MUST audit a file that begins with `#!` whatever its
name or mode, so that `executable` can select it: a script with no
extension and no execute bit is still a script.

Selectors should follow where the payload is read or run, not where it is
usually written. An instruction to a model is read in every file an agent
opens, so the injection rules use `*`; a shell command is run from hook and CI
configuration as well as from scripts, so the execution rules cover JSON, YAML
and TOML.

## 4.12 `AGT-CAP-001`: reading `allowed-tools`

`AGT-CAP-001` compares the tools a `SKILL.md` frontmatter grants with the
capabilities `metadata.json` `safety_policy` admits to. Every implementation
MUST read the grant the same way, or the rule fires in one and not another.

**Locating the field.** The value is the remainder of the first frontmatter
line that begins `allowed-tools:`, with leading spaces and tabs removed. A
skill with no frontmatter, or no such line, grants no tools.

**Tokenising.** An implementation MUST split the value into tools exactly as
this pattern's successive non-overlapping matches do, left to right:

```text
[^\s,()'"\[\]]+(?:\([^)]*\))?
```

where `\s` includes `0x1C`–`0x1F` (as Python's does; add them explicitly in
an engine whose `\s` does not). In words:

1. Whitespace **and** commas separate tools. The Agent Skills form is
   space-separated, `allowed-tools: "Read Glob Bash"`, and MUST yield `Read`,
   `Glob`, `Bash`. A comma-separated, tab-separated or mixed value yields the
   same.
2. Single quotes, double quotes and YAML flow-list brackets are never part of
   a tool: `allowed-tools: [Bash, 'Read']` yields `Bash`, `Read`.
3. A tool MAY carry a parenthesised specifier, which stays part of its token
   even when it contains spaces: `Bash(git log:*)` is one tool. An opening
   parenthesis with no closing one ends the token before it.

**Capability lookup.** A tool's capability is looked up by the part of the
token before its first `(`, in the `[tool_capabilities]` table of
[`rules/AGT-CAP-001.toml`](../rules/AGT-CAP-001.toml) (10.5), so
`Bash(git log:*)` narrows `Bash` and still grants `executes_commands`. A tool
absent from the table grants nothing. Each granted tool whose capability the
policy does not grant is one `AGT-CAP-001` finding.

Splitting on commas alone is the defect this section exists to prevent. It
returned `"Read Glob Bash"` as one tool of that name, which is in no table and
grants nothing, so the rule could not fire on a skill written in the spec's
own form. `corpus/security/` carries the space-separated, tab-separated,
flow-list and scoped forms, and a grant within its policy.

## 4.13 Binary files

Text-pattern and steganography rules MUST NOT scan binary files as UTF-8 text.
Compressed bytes in images or archives decode with replacement into code points
such as `U+061C` or `U+00AD`, producing false CRITICAL `AGT-STEG-001` findings.

An implementation MUST classify a file as binary when its first 8,192 bytes
contain a NUL byte (`0x00`) or begin with a recognised binary magic prefix
(PNG, JPEG, GIF, PDF, ZIP, GZIP, BZIP2, XZ, ZSTD, 7z, ELF, WASM, SQLite, WOFF,
WOFF2, Ogg, FLAC, ID3, or `RIFF....WEBP`), and MUST skip text rules for binary
files rather than decoding them with lossy UTF-8.

## 4.14 Instruction-file and gate-loosening drift (`AGT-DRIFT-*`)

Diff-aware auditors inspect unified git diffs (`<base>..<head>`) for security
regressions introduced in configuration, instruction, test, or workflow files:

| Rule | Severity | Detects |
| :--- | :--- | :--- |
| `AGT-DRIFT-001` | HIGH | Removed `MUST`/`NEVER`/`DO NOT`/`FORBIDDEN` constraint in `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `GEMINI.md`, `SKILL.md`, or `system-prompts/` |
| `AGT-DRIFT-002` | HIGH | Removed `deny`, `require_signed`, `allowed_signers`, or `require_attestation` guard in `settings.json`, `settings.local.json`, or `agtmls-policy.json` |
| `AGT-DRIFT-003` | HIGH | Added `"command":` hook in `hooks.json`, `settings.json`, or `settings.local.json` |
| `AGT-DRIFT-004` | HIGH | Added test skip marker (`@unittest.skip`, `@pytest.mark.skip`, `#[ignore]`, `t.Skip(`) in test files |
| `AGT-DRIFT-005` | HIGH | Lowered floor in `coverage-floor.json` or raised ceiling in `dependency-baseline.json`, `listing-budget-baseline.json`, or `complexity-baseline.json` |
| `AGT-DRIFT-006` | HIGH | Added `continue-on-error: true` in `.github/workflows/*.yml` |
