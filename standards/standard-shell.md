# Shell

## Style guide

- Use Bash, shfmt with 4 spaces, and a 100-column limit. Use descriptive `snake_case` functions and
  local variables; uppercase names are reserved for exported configuration.
- Quote expansions, use arrays for argument lists, keep parsing separate from actions, and end
  scripts with `main "$@"`.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- List every supported mode in `case`; a final branch rejects unknown input with a nonzero status.
  Test the declared mode set so added modes cannot bypass handling.
- Check failures at their call sites, including command substitutions and pipelines.
  `set -euo pipefail` is a baseline, not proof that every failure propagates.
- Never use `eval`, unquoted splitting, or `|| true` to fabricate success. Validate paths and
  options before mutation; register cleanup traps for temporary resources.
- Test failures, signals, empty arguments, spaces in paths, and pipeline errors. Bound retries and
  waits, and preserve the original failure status through cleanup.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded checks (24 December 2026): shfmt 3.14.1 and ShellCheck 0.11.0. This record covers the
earlier configuration; validate the current settings when adopting them.

## Tooling and checks

- **Scripts are Bash**, start with `#!/usr/bin/env bash` and `set -euo pipefail`, quote every
  expansion, keep their variables `local`, and end by calling `main "$@"`.
- **Tools:** `shfmt` formats, taking its settings from `.editorconfig` (configuration below);
  ShellCheck lints with every optional check on.
- **Flake packages:** `shfmt`, `shellcheck`.
- **Silencing a rule means:** `# shellcheck disable=...`, `|| true` to hide a failure, `set +e`.

`.shellcheckrc`. The file takes no `severity` line; ShellCheck already reports every level:

```text
enable=all
external-sources=true
source-path=SCRIPTDIR
```

`justfile` lines:

```just
check:
    git ls-files '*.sh' | xargs shfmt --diff
    git ls-files '*.sh' | xargs shellcheck

fix:
    git ls-files '*.sh' | xargs shfmt --write
```

`.editorconfig`:

```ini
root = true

[*.{sh,bash}]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 100
switch_case_indent = true
binary_next_line = true
space_redirects = true
```
