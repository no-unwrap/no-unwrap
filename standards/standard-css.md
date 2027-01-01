# CSS

## Style guide

- Use Prettier with 4 spaces and 100 columns. Use lowercase property names and descriptive
  kebab-case classes and custom properties.
- Keep one declaration per line and preserve meaningful cascade order. Keep selectors and
  specificity simple, and document any necessary override.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Define and test every supported component state, including focus, disabled, loading, and failure
  states. A broad selector must not silently erase a required state.
- Make required custom properties and supported fallbacks explicit. Check layout across the
  supported viewport, theme, reduced-motion, and browser combinations.
- Treat invalid declarations and missing assets as defects. Check keyboard focus, contrast, reflow,
  and content visibility in rendered pages.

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
    prettier --check "**/*.css"

fix:
    prettier --write "**/*.css"
```
