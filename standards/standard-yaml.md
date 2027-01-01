# YAML

## Style guide

- Use 2-space nesting, 100 columns, and spaces only. Keep mappings and sequences readable; quote
  strings whose spelling could trigger unintended type conversion.
- Use descriptive keys and consistent scalar styles. Avoid aliases and merges when they obscure the
  effective configuration.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Pin the parser's YAML version and loading mode. Validate required keys, value types, allowed
  modes, and unknown fields against the consuming application's schema.
- Reject duplicate keys and unsupported tags. Limit document size, nesting, and alias expansion; do
  not construct arbitrary objects from configuration.
- Check every supported configuration variant and reject unsupported combinations. Distinguish
  absent, null, and empty values, with documented defaults and visible parse failures.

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
    "tabWidth": 2,
    "useTabs": false,
    "endOfLine": "lf"
}
```

`justfile` lines:

```just
check:
    prettier --check "**/*.{yaml,yml}"

fix:
    prettier --write "**/*.{yaml,yml}"
```
