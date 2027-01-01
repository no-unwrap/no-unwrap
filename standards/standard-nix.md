# Nix

## Style guide

- Use nixfmt with 4 spaces and 100 columns. Use descriptive `camelCase` local bindings and retain
  established upstream attribute names.
- Keep argument sets explicit, imports local, and recursive attribute sets limited to cases that
  need them. Explain overrides and dependency choices beside the expression.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Define and validate the complete set of supported modes, systems, and required attributes. Nix has
  no closed-state exhaustiveness checker; check dispatch keys against that set.
- Do not silently replace a missing required attribute with a fallback. Validate types and values
  before use; invalid configuration must fail with a specific diagnostic.
- Account for lazy evaluation: shallow `tryEval` success does not validate nested values. Force the
  values covered by a check and test unsupported inputs.
- Pin sources and hashes, keep evaluation pure, and exclude private material from store inputs.
  Evaluation checks and actual builds establish different obligations.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Evaluation behavior: [Nix built-ins](https://nix.dev/manual/nix/stable/language/builtins.html).

## Validation status

Recorded checks (24 December 2026): nixfmt 1.5.0, statix and deadnix 1.3.2. This record covers the
earlier configuration; validate the current settings when adopting them.

## Tooling and checks

- **Tools:** `nixfmt` formats, `statix` lints, `deadnix` finds what is unused.
- **Flake packages:** `nixfmt`, `statix`, `deadnix`.
- **Layout:** `nixfmt` defaults to 2 spaces; pass `--indent=4 --width=100` every time. A flake's
  `formatter` output would format at 2 spaces, so the `justfile` is used instead.
- **Inputs are pinned** in `flake.lock`, which is committed. Nothing is fetched without a hash.
- **Take only the arguments you use:** write `{ nixpkgs, ... }:`, not `{ self, nixpkgs }:` with
  `self` unused.
- **Silencing a rule means:** a rule named under `disabled` in `statix.toml`, a `# deadnix: skip`
  comment, `builtins.trace` left in, `--impure`.

`justfile` lines:

```just
check:
    git ls-files '*.nix' | xargs nixfmt --indent=4 --width=100 --check
    statix check .
    deadnix --fail .

fix:
    git ls-files '*.nix' | xargs nixfmt --indent=4 --width=100
```

A flake that sits at the root of a repository with no private data also gets a `checks` output that
runs the same commands, so that `nix flake check` is a second way in.
