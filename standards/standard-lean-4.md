# Lean 4

## Style guide

- Use 4 spaces and 100 columns, descriptive namespaces, and explicit public statement types. Keep
  theorem names and term names consistent with the imported library.
- Keep definitions, lemmas, and their proofs close together. State assumptions in theorem signatures
  and explain proof structure when the strategy is not evident.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Cover every constructor of an inductive type and prove termination for recursive definitions. Do
  not use partial definitions to avoid a missing obligation.
- Use `Option`, `Except`, or proof-carrying values for partial operations. No unchecked `get!`,
  `panic!`, `sorry`, `admit`, or assumed theorem to stand in for a proof.
- Audit theorem axioms and all trusted boundaries. Connect executable functions to their
  specifications explicitly; a theorem about a model does not by itself establish implementation
  behavior.
- Keep proof builds reproducible and test executable boundary cases separately. Resource bounds and
  foreign-code behavior require their own evidence.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated (Lean 4.35 is in the pinned nixpkgs).

## Tooling and checks

- **Tools:** `elan` pins the toolchain in `lean-toolchain`; Lake builds. This profile uses no Lean
  formatter, so `editorconfig-checker` holds the layout: 4 spaces, 100 columns.
- **Flake packages:** `elan`.
- **Warnings are errors:** build with `lake build --wfail`.
- **Silencing a rule means:** `sorry`, `admit`, a new `axiom`, `native_decide`, `unsafe`,
  `implemented_by`, `partial` on a function that could be shown to terminate,
  `set_option linter.<name> false`, and raising `maxHeartbeats` to push a proof through.
- **The axioms a result rests on are checked.** For each main theorem, `#print axioms` may list only
  `propext`, `Classical.choice` and `Quot.sound`.

`lakefile.toml`:

```toml
[leanOptions]
autoImplicit = false
relaxedAutoImplicit = false
linter.all = true
```

`justfile` lines:

```just
check:
    editorconfig-checker
    lake build --wfail

test:
    lake test
```

`.editorconfig`:

```ini
root = true

[*.lean]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 100
```
