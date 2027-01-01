# Ada

## Style guide

- Use gnatformat and the GNAT style profile below with 4 spaces and 100 columns. Keep package
  specifications separate from bodies.
- Use descriptive Ada identifiers with underscore-separated words; keep keyword and identifier
  casing consistent with the selected style switches. Document ranges, ownership, and contracts in
  the specification.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Enumerate every value of closed discrete types in `case`; do not conceal added values with
  `when others`. Keep subtypes and ranges as narrow as the contract permits.
- Keep range, validity, and contract checks enabled. Model expected failure explicitly; catch only
  the exceptions a boundary can handle, with no unchecked conversions or suppressed checks.
- For SPARK units, discharge range, overflow, initialization, and contract obligations. State data
  flow and loop invariants; do not replace missing proofs with assumptions.
- Test boundary ranges, every result state, exception cleanup, and resource bounds. Record which
  units were proved and which were only tested.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated (GNAT 16.2 and Alire 2.1.1 are the versions in the pinned nixpkgs).

## Tooling and checks

- **Tools:** Alire manages the project, GPRbuild builds with GNAT, `gnatformat` formats, and SPARK's
  `gnatprove` proves the units written in SPARK.
- **Flake packages:** `gnat`, `gprbuild`, `alire`.
- **Layout:** 4 spaces and 100 columns, set in the style switches below. Ada's customary 3 spaces is
  not used.
- **Silencing a rule means:** `pragma Suppress`, `pragma Warnings (Off)`,
  `pragma Style_Checks (Off)`, `Unchecked_Conversion`, `Unchecked_Deallocation`, an `'Address`
  clause, `pragma Assume` in SPARK, a `-gnatw` switch that turns a warning off.

Compiler switches in the project file:

| Switch                            | Meaning                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `-gnat2022`                       | The 2022 language                                                                                                   |
| `-gnatwa -gnatwe`                 | Every warning, and warnings are errors                                                                              |
| `-gnatVa`                         | Every validity check                                                                                                |
| `-gnata`                          | Assertions, preconditions and postconditions are checked                                                            |
| `-gnaty4aAbBcdefhiklM100nOprStux` | Style: 4-space indentation, lines to 100 columns, casing, layout, no tabs or trailing blanks, overriding indicators |

`justfile` lines:

```just
check:
    gnatformat --check
    alr build -- -cargs -gnatwe
    gnatprove --level=2 --warnings=error

fix:
    gnatformat

test:
    alr exec -- gprbuild -P tests/tests.gpr
    ./tests/bin/tests
```
