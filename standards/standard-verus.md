# Verus

## Style guide

- Use Rust's 4-space, 100-column layout and naming: `snake_case` functions, `UpperCamelCase` types,
  uppercase constants. Use verusfmt inside proof blocks.
- Keep executable code, specifications, and proof helpers visibly distinct. Place contracts beside
  the function and document the meaning of ghost state.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Match every closed enum variant explicitly in both specifications and executable code. No wildcard
  concealing a new state, unwrap, expect, panic, or assumed-success extraction.
- Prove each call's preconditions, postconditions, bounds, overflow conditions, and loop invariants.
  Specifications must express the required behavior, not merely restate the implementation.
- No `assume`, `admit`, external-body escape, or skipped verification to close an obligation. List
  each unavoidable trusted dependency and its exact scope.
- Verify every relevant target and configuration and test the compiled implementation at unproved
  boundaries. Solver success covers the encoded specification and trusted assumptions.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated, and not packaged in the pinned nixpkgs: pin a release in the flake by its hash.

## Tooling and checks

Executable code uses Rust types and ownership. Proof code adds explicit specifications and
obligations:

- **Tools:** `verus` verifies; `verusfmt` formats what is inside `verus! { ... }`, which `rustfmt`
  does not touch.
- **Verification passes with no errors** before the work is shown.
- **Silencing a rule means:** `assume(...)`, `admit()`, `#[verifier::external_body]`,
  `#[verifier::external]`, `assume_specification`, verifying with `--no-verify`, and a raised
  resource limit used to push a proof through.
- **What is trusted rather than proved is listed in one place.** Each entry there names the item and
  says why it cannot be proved. A check holds the list to what the source actually contains, as the
  exception policy in this file asks.

`justfile` lines:

```just
check:
    verusfmt --check $(git ls-files '*.rs')
    cargo verus verify

fix:
    verusfmt $(git ls-files '*.rs')
```

Host-code lint settings in `Cargo.toml`:

```toml
[lints.rust]
unsafe_code = "forbid"
unused_must_use = "deny"

[lints.clippy]
unwrap_used = "forbid"
expect_used = "forbid"
panic = "forbid"
indexing_slicing = "forbid"
wildcard_enum_match_arm = "forbid"
```

Run Rust lint checks on supported executable targets as well as Verus verification. Do not treat
lint coverage of proof macros as equivalent to checking their generated or executable behavior.
