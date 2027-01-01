# JSON

## Style guide

- Use strict JSON with 4 spaces and 100 columns. Quote keys and strings with double quotes; no
  comments, trailing commas, or non-JSON numeric values.
- Use descriptive keys and a stable, intentional property order. Keep schema versions and units
  explicit.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Validate the parsed value against the consumer's schema: required keys, types, ranges, enums, and
  allowed extra properties. Reject duplicate keys before a parser can silently overwrite them.
- Distinguish absent fields, null, and empty values. A default must be part of the contract; it must
  not hide malformed or missing required input.
- Bound input size, nesting, and numeric ranges. Test each schema variant and invalid case, and
  ensure validation failure reaches the caller.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded check: Prettier 3.9.10, 24 December 2026. Schema and project-specific content checks were
not part of that record. This record covers the earlier configuration; validate the current settings
when adopting them.

## Tooling and checks

`.prettierrc.json`:

```json
{
    "printWidth": 100,
    "tabWidth": 4,
    "useTabs": false,
    "endOfLine": "lf"
}
```

`justfile` lines:

```just
check:
    prettier --check "**/*.json"

fix:
    prettier --write "**/*.json"
```
