# just

## Style guide

- Use `just --fmt` with its fixed 4-space indentation and keep lines within 100 columns. Use
  lowercase, descriptive recipe names and comments that state each recipe's purpose.
- Keep arguments explicit, quote them for the selected shell, and use dependencies to express order.
  Separate checks from commands that modify files.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Validate recipe arguments and supported modes before side effects. Reject unknown values; do not
  silently choose a success path.
- Propagate every command's failure. No ignored-error recipe prefix, `|| true`, or placeholder test
  that reports success without checking behavior.
- Declare the shell and required tools, keep temporary resources scoped, and test failure
  propagation and cleanup. A formatter check does not validate what a recipe does.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded check: just 1.59.0, 24 December 2026. This record covers the earlier configuration;
validate the current settings when adopting them.

## Tooling and checks

`just --fmt` controls layout and uses 4 spaces. Keep recipe names lowercase and descriptive.
Comments immediately above recipes explain their purpose.

`justfile` lines:

```just
check:
    just --fmt --check

fix:
    just --fmt
```
