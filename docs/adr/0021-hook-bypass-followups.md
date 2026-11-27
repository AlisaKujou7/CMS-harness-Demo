# ADR-0021: Close remaining command-parsing bypasses in the git guard hook

## Status

Accepted, pending review by the Tech Lead

## Context

Checking `tools/gates/git-guard.mjs` after T-009 (`0e936bd`) showed three ways a shell command could still slip past the rules added in ADR-0018 and ADR-0019:

1. `readInnerCommands` did not propagate `addsUnstaged`, so `bash -c 'git commit -a -m "green(...)"'` or a file path passed to `git commit` inside `sh -c` or `eval` skipped the staged-only check and could commit unstaged files outside the Contract.
2. `FIRST_MESSAGE` matched only `\s-[a-z]*m\s+`. Writing `git commit --message "feat(...)" -m "red(...)"`, `--message="..."` or `-m"..."` skipped the first ordinary message and read the second `-m` as `red`, bypassing the quality gate.
3. Commands in `SHOWS_TEXT` (`echo`, `printf`, `grep`, `rg`, `git`, `Select-String`) ignored double-quoted strings altogether, even though POSIX shells execute unescaped `$(...)` and backtick substitutions inside double quotes before running the outer program.

08-GIT-WORKFLOW 16.1 makes quality gate changes a Tech Lead decision through an ADR.

## Decision

- `readInnerCommands` propagates `addsUnstaged` from inner commands into `classifyGitCommand`, and `WIDENS` also matches widening short flags with an attached quoted message (`-am"..."`).
- `FIRST_MESSAGE` matches `--message`, `--message=` and attached `-m"..."` in addition to `-m`, so the first message flag of any spelling decides whether a commit is `red`, `green` or ordinary.
- Unescaped `$(...)` and `` `...` `` command substitutions inside double-quoted strings are extracted and classified recursively up to `MAX_DEPTH`, regardless of the outer program. Single-quoted strings and backslash-escaped `\$` or `` \` `` remain untouched.
- Unit tests in `tools/gates/git-guard.test.mjs` and three end-to-end hook scenarios in `tools/gates/self-test.mjs` (35 scenarios in total) verify each refusal.

## Consequences

- Positive: all three bypasses are refused and tested both in unit tests and against the real hook in `gate:self-test`.
- Negative: command-text parsing still cannot inspect commits placed inside separate script files, constructed through shell variables (`CMD=commit; git $CMD`), or paired with forged `reports/gate-pass.json` or `docs/harness/state.json` files. GitHub CI remains the unforgeable check.

## Alternatives Considered

Marking every quoted string that contains `$` or a backtick as `hidden` (`ask`), rejected because single-quoted strings and escaped `\$` appear in harmless search and output commands and do not execute anything.
