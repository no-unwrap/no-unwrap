# Ruby

## Style guide

- Use RuboCop with 4 spaces, 100 columns, double quotes, and multiline trailing commas. Keep the
  frozen-string header.
- Use `snake_case` methods and variables, `CamelCase` classes and modules, and uppercase constants.
  Document public contracts, nil semantics, and expected exceptions.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Name each variant in finite-state pattern matches and test against the complete declared set. A
  runtime `NoMatchingPatternError` is not a compile-time completeness proof.
- Check nil and fallible results explicitly. No success-only destructuring, silent rescue, or
  default value that turns failure into success; rescue only errors the boundary can handle.
- Validate collection access and external data before use. Bound work and use block-scoped resources
  or `ensure` for cleanup.
- Test every result variant, missing keys, malformed input, exceptions, and cleanup. Preserve the
  original failure when cleanup also fails.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Match behavior:
[Ruby pattern matching](https://ruby-doc.org/3.3.0/syntax/pattern_matching_rdoc.html).

## Validation status

Recorded checks (24 December 2026): RuboCop 1.80.2. This record covers the earlier configuration;
validate the current settings when adopting them.

## Tooling and checks

- **Tools:** Bundler with `Gemfile.lock` committed; RuboCop formats and lints, with every cop on
  (`EnabledByDefault`), the ones it ships switched off included.
- **Flake packages:** `ruby`, `rubocop`.
- **Every file** starts with `# frozen_string_literal: true`.
- **Silencing a rule means:** `# rubocop:disable`, `rescue Exception`, a bare `rescue` that carries
  on, `send` used to reach a private method, `eval`.

`.rubocop.yml`:

```yaml
AllCops:
  NewCops: enable
  EnabledByDefault: true
  TargetRubyVersion: 3.3
  SuggestExtensions: false

# No copyright line on every file (No per-file copyright headers).
Style/Copyright:
  Enabled: false

Layout/IndentationWidth:
  Width: 4
Layout/LineLength:
  Max: 100
Style/StringLiterals:
  EnforcedStyle: double_quotes
Style/TrailingCommaInArguments:
  EnforcedStyleForMultiline: comma
Style/TrailingCommaInArrayLiteral:
  EnforcedStyleForMultiline: comma
Style/TrailingCommaInHashLiteral:
  EnforcedStyleForMultiline: comma
Metrics/CyclomaticComplexity:
  Max: 8
Metrics/ParameterLists:
  Max: 5
```

`justfile` lines:

```just
check:
    rubocop

fix:
    rubocop --autocorrect
```
