# TLA+

## Style guide

- Use 4 spaces, 100 columns, and ASCII operators. Use descriptive state variables and operator
  names, with aligned conjunctions and disjunctions.
- Keep `Name.tla` and its `Name.cfg` together. State constants, domains, model bounds, invariants,
  and temporal properties explicitly.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Cover every intended state transition and branch domain. Guard function application by its domain;
  do not leave a `CASE` or partial operation undefined for reachable states.
- Model failure, timeout, cancellation, and recovery alongside success. Preserve every variable
  explicitly when an action leaves it unchanged.
- Separate safety from liveness, justify fairness and environment assumptions, and keep deadlock
  checking enabled. Do not constrain away a counterexample.
- Record model bounds and configuration with results. Checking a finite model is not an unbounded
  proof; relate the specification to implementation and use proofs for the claims that need them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated (the TLA+ tools 1.7.4 are in the pinned nixpkgs).

## Tooling and checks

- **Tools:** SANY parses, TLC checks the model, TLAPS checks any written proofs. There is no
  formatter: 4 spaces, 100 columns, ASCII operators, held by `editorconfig-checker`.
- **Flake packages:** `tlaplus`.
- **Every specification has its model beside it:** `Name.tla` and `Name.cfg`. The configuration
  names the constants, every invariant and every temporal property. The bounds the model was checked
  at are stated in a comment at the top of the specification.
- **A PlusCal algorithm's translation is committed** and is the one the current source produces.
- **Silencing a rule means:** switching deadlock checking off, a `CONSTRAINT` that hides states
  without saying so, an invariant commented out, an `ASSUME` that asserts what the model should
  check.

`justfile` lines:

```just
check:
    editorconfig-checker
    for spec in $(git ls-files '*.tla'); do \
        tlc -workers auto -config "${spec%.tla}.cfg" "$spec" || exit "$?"; \
    done
```

`.editorconfig`:

```ini
root = true

[*.{tla,cfg}]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 100
```
