# HTML

## Style guide

- Use Prettier with 4 spaces and 100 columns. Write lowercase elements and attributes with quoted
  values and meaningful semantic structure.
- Keep heading order coherent, use unique descriptive identifiers, and associate controls with
  labels. Use links for navigation and buttons for actions.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Validate structure, required attributes, identifiers, and references. Cover success, empty,
  loading, and failure content states explicitly.
- Escape dynamic content for its context; do not insert unvalidated markup. Validate URLs and form
  input at the boundary that consumes them.
- Test keyboard operation, accessible names, focus order, and missing assets in supported browsers.
  A formatter cannot establish valid semantics or accessibility.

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
    prettier --check "**/*.html"

fix:
    prettier --write "**/*.html"
```
