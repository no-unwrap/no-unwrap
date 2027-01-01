# Haskell

## Style guide

- Use Fourmolu with 4 spaces, 100 columns, and leading commas and arrows as configured below.
- Use `UpperCamelCase` for types and constructors and `lowerCamelCase` for functions and values.
  Give exported definitions type signatures and document effects, errors, and evaluation
  assumptions.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Match every constructor explicitly. Treat incomplete patterns, single-pattern bindings, and
  incomplete record updates as build failures; avoid wildcard arms over closed types.
- Use `Maybe` or `Either` for absence and expected failure. No `head`, `tail`, `fromJust`, `!!`,
  `error`, or `undefined`; use total alternatives.
- Separate pure logic from effects and use scoped cleanup for resources. Bound retained data and
  assess strictness where laziness could exceed memory or time limits.
- Test every constructor and error path, empty structures, resource cleanup, and relevant space
  behavior. Do not defer type errors into runtime failures.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Diagnostics:
[GHC pattern warnings](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-warnings.html).

## Validation status

Not yet validated (GHC 9.12, Fourmolu 0.19 and HLint 3.10 are in the pinned nixpkgs).

## Tooling and checks

- **Tools:** Cabal builds, Fourmolu formats, HLint lints, `cabal-fmt` formats the `.cabal` file.
- **Flake packages:** `ghc`, `cabal-install`, `fourmolu`, `hlint`, `haskellPackages.cabal-fmt`,
  `haskell-language-server`.
- **Silencing a rule means:** `{-# OPTIONS_GHC -Wno-... #-}` in a module,
  `{-# ANN ... "HLint: ignore" #-}`, `{- HLINT ignore -}`, `{- FOURMOLU_DISABLE -}`,
  `unsafePerformIO`, `unsafeCoerce`, and the partial functions barred below.

`fourmolu.yaml`:

```yaml
indentation: 4
column-limit: 100
function-arrows: leading
comma-style: leading
import-export-style: leading
```

`.hlint.yaml`:

```yaml
- group: { name: default, enabled: true }
- group: { name: generalise, enabled: true }
- functions:
    - { name: [head, tail, init, last, fromJust, "!!"], within: [] }
    - { name: [error, undefined], within: [] }
    - { name: [unsafePerformIO, unsafeCoerce], within: [] }
```

GHC options, in one `common` stanza of the `.cabal` file that every component imports. The warnings
switched off are named here, once, with the reason:

```cabal
common warnings
    ghc-options:
        -Weverything
        -Werror
        -- A module need not name the Prelude it imports.
        -Wno-implicit-prelude
        -- Safe Haskell is not used.
        -Wno-safe -Wno-unsafe -Wno-missing-safe-haskell-mode
        -- Reports of what the optimiser did not specialise are not faults.
        -Wno-missed-specialisations -Wno-all-missed-specialisations
        -- Imports are written qualified first, as Fourmolu lays them out.
        -Wno-prepositive-qualified-module
```

`justfile` lines:

```just
check:
    fourmolu --mode check .
    cabal-fmt --check *.cabal
    hlint .
    cabal build all

fix:
    fourmolu --mode inplace .
    cabal-fmt --inplace *.cabal

test:
    cabal test all
```
