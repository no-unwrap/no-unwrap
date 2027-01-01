# Go

## Style guide

- Use gofmt-compatible tabs and the configured gofumpt, goimports, and golines tools; keep lines
  within 100 columns.
- Use `MixedCaps` names with capitalization determining export, lowercase package names, and
  descriptive receiver names. Document exported contracts and error behavior.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Enumerate every project-defined state in switches and use exhaustiveness linting plus tests over
  the declared set. The compiler does not require complete enum-like switches.
- Check every returned error. Use comma-ok assertions and map lookups when absence matters; no
  panic, unchecked type assertion, or `Must` helper for fallible runtime work.
- Check slice bounds and conversion ranges, close resources, and propagate cancellation. Bound
  goroutines and channels; state which goroutine owns closure.
- Test all states, errors, timeouts, and cleanup. Run race checks, and make an added state fail the
  completeness checks.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Checked assertions: [Go specification](https://go.dev/ref/spec#Type_assertions).

## Validation status

Recorded checks (24 December 2026): golangci-lint 2.16.0 (`golangci-lint config verify`). `go test`
and govulncheck were not run. This record covers the earlier configuration; validate the current
settings when adopting them.

## Tooling and checks

- **Tools:** the Go toolchain; golangci-lint runs the formatters and every linter.
- **Flake packages:** `go`, `golangci-lint`, `govulncheck`.
- **Layout:** `gofmt` uses tabs and has no setting, so tabs it is. Lines are held to 100 columns by
  `golines`.
- **Silencing a rule means:** `//nolint`, an error assigned to `_`, `panic` in code that ships,
  `any` or `interface{}` away from the edge of a library, the `unsafe` package, `//go:linkname`.

`.golangci.yml`:

```yaml
version: "2"
run:
  tests: true
linters:
  default: all
  disable:
    # Needs a list of allowed packages for each project to mean anything.
    - depguard
    # Asks for every field at every struct literal, against Go's zero values.
    - exhaustruct
  settings:
    cyclop:
      max-complexity: 8
    funlen:
      statements: 30
      lines: -1
    lll:
      line-length: 100
formatters:
  enable:
    - gofumpt
    - goimports
    - golines
  settings:
    golines:
      max-len: 100
    gofumpt:
      extra-rules: true
issues:
  max-issues-per-linter: 0
  max-same-issues: 0
```

`justfile` lines:

```just
check:
    golangci-lint run
    govulncheck ./...

fix:
    golangci-lint fmt

test:
    go test -race -shuffle=on ./...
```
