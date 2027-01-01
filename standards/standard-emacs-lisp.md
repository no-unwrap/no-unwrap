# Emacs Lisp

## Style guide

- Use Emacs structural indentation and a 100-column line limit. Use descriptive, package-prefixed
  `kebab-case` symbols.
- Enable lexical binding, keep file commentary and code sections, and give functions docstrings
  describing arguments, return values, and interactive behavior.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Enumerate all supported state symbols in `pcase` or dispatch tables. Verify the complete state set
  with tests; do not treat a catch-all as evidence of exhaustiveness.
- Distinguish absent values from valid nil results where the contract needs both. Use
  `condition-case` for named recoverable errors; no `ignore-errors` hiding a required operation.
- Validate buffer, marker, and process state before use. Use `unwind-protect` for cleanup and
  preserve buffers and dynamic bindings across failure.
- Exercise each state, cancellation, process errors, and cleanup with ERT. Byte compilation and
  checkdoc do not replace behavioral tests.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded checks (24 December 2026): Emacs (byte compilation and checkdoc). This record covers the
earlier configuration; validate the current settings when adopting them.

## Tooling and checks

- **Layout:** Lisp is indented by Emacs itself, which aligns to the code and not to a fixed width.
  Lines stay within 100 columns.
- **Every file** starts with the `lexical-binding: t` header line and has the standard
  `;;; Commentary:` and `;;; Code:` sections. Every function has a docstring.
- **Warnings are errors:** the byte compiler runs with `byte-compile-error-on-warn`.
- **Silencing a rule means:** `with-no-warnings`, `with-suppressed-warnings`, a file-local
  `byte-compile-warnings` setting.

`justfile` lines:

```just
check:
    emacs -Q --batch --eval '(setq byte-compile-error-on-warn t)' \
        -f batch-byte-compile $(git ls-files '*.el')
    find . -name '*.elc' -delete
```

`checkdoc` (`M-x checkdoc`) reports on docstring style; it prints its findings without failing, so
read its output.
