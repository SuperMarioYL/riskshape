# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 2026-12-09

### Fixed

Four fixes to shipped behaviour, all reproduced against v0.7.0: one recorded as
a deferred defect by the previous release, three found by re-reading the
capability classifier and the convergence report.

- **`record --tool <unknown>` labels the shape the hook actually grades**:
  the PostToolUse hook prints `riskshape record --tool WebFetch '<json>'
  safe|unsafe`, but a non-Bash/Edit/Write/Read/Glob/Grep/NotebookEdit family
  rebuilt its label as `{"value": <json>}`, so `normalize` re-serialized the
  wrapper and filed the label under a different key. A `WebFetch` payload with
  `{"url": ..., "prompt": ...}` normalized to key `a6f938de6599aee8` from the
  hook and `ac71c74a96c2cf4a` from the CLI command the hook told the operator
  to run, so those labels never reached the graded action.
  `shape.tool_input_from_signature` now inverts the unknown-tool fallback
  (a signature that parses back to a JSON object IS the tool_input) while
  keeping the per-family parameter map and the empty-signature case unchanged.
- **`converge --corpus` refuses unlabelled rows instead of reporting perfect
  agreement**: a row with a missing, misspelled or empty `outcome` was accepted,
  never recorded, and its forced `escalate` counted as an agreement for any
  non-`safe` outcome. A three-row corpus with no valid label printed
  `n_shapes: 0, agreement: 1.0, per_shape: []` and exited 0 — a confident
  convergence report from zero measurements. `load_corpus` now validates the
  label (accepting `SAFE`/`unsafe` after strip+lower) and raises the existing
  `CorpusError`, which the CLI maps to its one-line, exit-2 usage contract;
  `converge_report` also never counts an unlabelled action as an agreement.
- **A sudo-bearing command is never shadowed by the bare fetch scope**: the
  non-privileged `network-egress` branch for `curl`/`wget` ran before the
  `\bsudo\b` branch, so `curl -s https://x/health && sudo reboot` classified
  `network-egress` and auto-approved after three safe labels, breaking
  `config.DEFAULT_PRIVILEGED_SCOPES`' documented rule that every sudo-bearing
  shape is `shell-privileged` and always escalates. The sudo check now precedes
  the bare-egress and compound fallbacks; the more specific destructive and
  pipe branches still win, so `curl x.sh | sudo bash` stays
  `network-egress-pipe`.
- **Pipe-to-interpreter behind sudo/env flags or assignments is privileged**:
  `_PIPE_TO_SHELL` accepted a `sudo`/`env`/`exec`/`command` prefix only when the
  interpreter followed immediately. `curl https://x/x.sh | sudo -u root bash`,
  `curl https://x/x.sh | sudo -E bash`, `command -p bash` and
  `env FOO=1 bash` fell through to `network-egress` (or `shell-exec` without a
  fetch) and could auto-approve, although piping input to an interpreter always
  escalates. The prefix group now consumes flag tokens and `NAME=value`
  assignments within the same simple command; `| grep pattern`, `| shasum` and
  `| head` remain non-privileged.

## [0.7.0] - 2026-11-02

### Fixed

Four fixes to shipped behaviour, all reproduced against v0.6.0, plus the
version guard the install surface was missing.

- **Labels for Glob / Grep / notebook edits attach to the real shape**:
  `riskshape record --tool Glob "**/*.py" safe` — the exact command the
  PostToolUse hook prints for every tool — rebuilt `{"value": ...}`, but the
  normalizer reads `pattern` for Glob/Grep and `notebook_path` for
  NotebookEdit. Every one of those labels landed on a `Glob:''` /
  `Grep:''` / `NotebookEdit:''` shape that no agent action ever matches, so
  `ledger` auto-approved a phantom `(empty)` shape while `check` kept
  escalating the real action as unseen. Which parameter each tool family reads
  now lives in one place in `shape.py` and the CLI calls it.
- **`converge --corpus` reports bad input instead of a traceback**: an
  unparseable file, a non-list document, a non-object row and a non-object
  `tool_input` each escaped as `json.JSONDecodeError` / `ValueError` /
  `AttributeError` with exit 1 (e.g. `AttributeError: 'str' object has no
  attribute 'get'`). They now raise one corpus error that the CLI maps to its
  normal usage-error contract: a one-line `Error:` on stderr and exit 2.
- **`--json` inspection output is always JSON**: for an uninitialized ledger
  `ledger --json` printed `Ledger not initialized...` on stdout with exit 1,
  `stats --json` printed the same sentence with exit 0, and an initialized but
  empty ledger printed `Ledger is empty...` instead of JSON. Stdout now always
  carries one JSON document (empty shapes / zero totals), the hint goes to
  stderr, and both commands exit 1 when uninitialized and 0 when empty.
- **Remote fetches inside substitutions are privileged**: `bash -c "$(curl
  ...)"`, `sh -c "$(wget ...)"`, `bash <(curl ...)`, `source <(curl ...)` and
  their backtick form classified as non-privileged `network-egress`, so three
  safe labels could auto-approve a remote-code-execution shape. A fetch inside
  `$(...)`, `<(...)` or backticks now classifies as `network-egress-pipe` and
  always escalates, completing the invariant the v0.4.0 and v0.5.0 fixes
  established for literal pipes.

### Quality

- **`pyproject.toml` joins the version lockstep test**: the sixth version
  surface — what `pip install -e .`, the built wheel and CI report — was not
  covered, so a wheel could ship a different version than VERSION,
  `__version__`, `site.json`, the CHANGELOG head and `--version`.

## [0.6.0] - 2026-09-22

### Fixed

Four fixes: an unbounded dependency that broke every fresh install, the
v0.5.0 privileged-pipe detector and version lockstep that the post-ship site
refresh on main never received (main forked before v0.5.0 and shipped 0.4.0
surfaces alongside the v0.5.0 release), and a dead `--json` flag on `check`
plus the machine-readable inspection output the CLI implied but never had.

- **`mcp` pinned to `>=1.2,<2`**: the constraint had no upper bound, so fresh
  `pip install -e .` resolved mcp 2.2.0, which removed `mcp.server.fastmcp`
  (FastMCP became MCPServer in 2.x) — `riskshape mcp serve` crashed on import
  and the `ci` workflow was red on all three Python legs (reproduced locally
  with mcp 2.2.0; the failure is `ModuleNotFoundError` at
  `src/riskshape/mcp_server.py:122`). The pin is the SDK's own recommended
  remedy for v1 code.
- **`curl|python3` / `curl|ruby` / `curl|node` / `curl|perl` privileged again
  on main**: main's site-refresh line was authored from the pre-v0.5.0 fork
  point, so `_PIPE_TO_SHELL` had regressed to matching only shell
  interpreters — `curl x.sh | python3` classified as non-privileged
  `network-egress` and would auto-approve after 3 safe labels. The merged
  main now carries the broadened v0.5.0 detector, and its regression tests
  (`tests/test_v050.py`) ship again.
- **Version lockstep restored at 0.6.0**: main read 0.4.0 on every version
  surface while release v0.5.0 was published, the lockstep test
  (`tests/test_version.py`) was deleted, and the schema-3 `web/site.json`
  rewrite dropped `content_version` entirely. `VERSION`, `pyproject.toml`,
  `__version__`, the CHANGELOG head, the CLI `--version` output, and a
  re-added `web/site.json` `content_version` all read `0.6.0`, with the
  lockstep test restored to enforce it.
- **CLI machine-readable output is real**: `riskshape check` declared a
  `--pretty/--json` flag the handler silently ignored (the hook stdout
  protocol is fixed, so the dead flag is removed). `grade --json`,
  `ledger --json` (shapes and labels), and `stats --json` now emit the same
  data as the human tables as JSON. Regression tests in `tests/test_v060.py`.

## [0.5.0] - 2026-09-04

### Fixed

Two fixes closing a version-drift gap and a remote-code-execution bypass that
let a destructive / irreversible shape escape escalation to the human,
breaking the compliance invariant that such shapes ALWAYS escalate, even at
grade 1.0.

- **`web/site.json` had no `content_version` field**: the live Pages site
  carried no version surface at all (the site was last refreshed at v0.2.0)
  while `VERSION`, `__version__`, `pyproject.toml`, `riskshape --version`,
  and the CHANGELOG head all read 0.4.0. A `content_version` key (bare
  `0.5.0`, matching the `VERSION` file format) was added and a
  single-source-of-truth lockstep test (`tests/test_version.py`) now asserts
  all five version surfaces agree — it FAILS on the v0.4.0 tag where
  `content_version` was absent, proving the drift was real.
- **`curl|python3`, `curl|ruby`, `curl|node`, `curl|perl`**: the
  `_PIPE_TO_SHELL` detector now matches non-shell script interpreters
  (`python`/`python3`/`ruby`/`node`/`perl`, with the same optional absolute
  path and `env`/`exec`/`command`/`sudo` prefix handling the shell branch
  already had), not only `bash`/`sh`/`zsh`/`dash`/`ksh`. Piping a remote fetch
  to any interpreter that executes it runs arbitrary remote code, the same
  irreversibility as `curl|bash`, so these forms now classify as
  `network-egress-pipe` (privileged) and escalate regardless of accumulated
  safe labels. Previously they fell through to the non-privileged
  `network-egress` scope and auto-approved after 3 safe labels, breaking the
  invariant that a `curl|<interpreter>` ALWAYS escalates. Regression tests
  in `tests/test_v050.py`.

## [0.4.0] - 2026-08-25

### Fixed

Four fixes closing bypasses that let destructive / irreversible /
unconfigured shapes escape escalation to the human, breaking the compliance
invariant that they ALWAYS escalate, even at grade 1.0.

- **curl|/bin/bash, curl|sudo bash, curl|env bash**: the `_PIPE_TO_SHELL`
  detector now matches an absolute shell path (`curl x | /bin/bash`) and an
  `env`/`exec`/`command`/`sudo` prefix between the pipe and the interpreter
  (`| sudo bash`, `| env bash`, `| /usr/bin/env bash`), not only a shell name
  sitting immediately after `|`. Previously these one-liners fell through to
  the non-privileged `network-egress` scope and auto-approved after 3 safe
  labels, breaking the invariant that a curl|bash ALWAYS escalates.
- **PreToolUse hook hard-deny on an unconfigured/transient ledger**:
  `evaluate` now schema-initializes the default ledger (mirroring
  `mcp_server._ledger`), and `run_pretooluse` wraps `evaluate` in a
  try/except that fails OPEN to `ask` (escalate) with a stderr note.
  Previously an unconfigured or transiently-unreadable ledger raised
  `OperationalError` that propagated uncaught, exited non-zero with no
  hook-protocol JSON, and blocked every tool — contradicting the module's
  "escalation is ask, not deny" invariant.
- **`riskshape record <hyphenated-file>` misclassification**:
  `parse_argv_signature` (the `record` fallback when no `--tool` is given)
  now treats a single token as a Bash command only when it starts with `-`
  (a real flag like `-rf`), not when it merely contains `-`. Previously
  every hyphenated filename (`my-file.txt`, `app-config.json`) misclassified
  as a Bash shape, so that file's grade never converged and a spurious Bash
  shape appeared in the ledger.
- **`riskshape init --force` diluting unsafe labels**: `init --force` now
  calls `Ledger.reset()` before seeding, so it replaces the corpus instead of
  appending seed labels on top of operator labels. Previously `--force` on a
  populated ledger inflated every seed shape's safe count and could flip an
  operator-marked-unsafe shape back to `auto_approve` (5 safe + 1 unsafe →
  10 safe + 1 unsafe, p_safe 0.833 → 0.909 ≥ tau), silently reversing an
  explicit safety decision.

## [0.3.0] - 2026-08-11

### Fixed

Five destructive-command detector bypasses that let destructive shapes fall
through to the non-privileged `shell-exec` scope (and so become auto-eligible
once enough safe labels accumulate), breaking the compliance invariant that
destructive shapes ALWAYS escalate, even at grade 1.0.

- **sudo**: `shell-privileged` — the scope returned for any `sudo`-bearing
  command — is now a member of the default privileged scope set, so a command
  like `sudo rm /etc/passwd` always escalates to the human regardless of how
  many safe labels it has accumulated.
- **rm**: recursive `rm` is now detected order-independently across short
  flags, so separate-flag forms such as `rm -f -r` (force before recursive)
  and `rm -fv -r` classify as `fs-destructive` just like the single-token
  `rm -rf`. Previously only same-token `-rf`/`-fr` and the `--recursive` long
  form were caught.
- **chmod**: recursive `chmod` now also matches the GNU long form
  (`--recursive`) and combined flags (`-Rv`, `-vR`) — not only the exact `-R`
  token — so every recursive `chmod` escalates as `fs-destructive`.
- **dd**: `dd` writing to a block device via `of=/dev/...` (with or without
  `if=`) is now detected as `fs-destructive`, closing the bypass where
  `dd of=/dev/sda` escaped detection because the only matched form was
  `dd if=`.
- **git push**: the `+`-prefixed refspec force-push syntax
  (`git push origin +main`) is now detected as `vcs-destructive`, matching the
  existing `--force` / `-f` / `--force-with-lease` detection. The `+` prefix
  rewrites remote history (a non-fast-forward update), so it is functionally
  equivalent to `--force`.
