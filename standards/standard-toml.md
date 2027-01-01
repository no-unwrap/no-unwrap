# TOML

## Style guide

- Use Taplo with 4-space multiline indentation and a 100-column limit. Preserve intentional key
  order, group related keys in named tables, and use descriptive names.
- Write expanded arrays one item per line with trailing commas. Keep numeric units and date/time
  expectations explicit.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Parse with the consumer's supported TOML version and validate its schema. Reject duplicate or
  conflicting definitions, unknown options, and invalid ranges.
- Check every supported enum value and option combination. Missing required settings are errors;
  documented defaults must not hide invalid values.
- Test dates, numeric boundaries, nested tables, and unsupported options with the actual consumer.
  Formatting success is not evidence that the application accepted the configuration.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded check: Taplo 0.10.0, 24 December 2026. Consumer-specific schema checks were not part of
that record. This record covers the earlier configuration; validate the current settings when
adopting them.

## Tooling and checks

`taplo.toml`:

```toml
[formatting]
column_width = 100
indent_string = "    "
array_auto_expand = true
array_auto_collapse = false
array_trailing_comma = true
allowed_blank_lines = 1
trailing_newline = true
reorder_keys = false
```

`justfile` lines:

```just
check:
    taplo fmt --check

fix:
    taplo fmt
```
