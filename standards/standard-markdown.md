# Markdown

## Style guide

- Use GitHub-Flavored Markdown, 100-column prose, and 2-space list nesting. Use sentence-case
  headings, descriptive links, and language-tagged fenced code.
- Keep code examples in their own language's layout. Keep filenames lowercase except conventional
  names such as `README.md`; comments explain non-obvious intent.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Check local links, anchors, referenced assets, and code fences. Every supported rendering or
  export path must preserve the intended structure.
- Keep executable examples accurate and distinguish examples from measured results. Do not replace
  missing evidence with an unsupported success claim.
- Review rendered tables, equations, and images, and check publishable content for private paths or
  data. Formatting does not establish technical correctness.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded checks: Prettier 3.9.10 and markdownlint-cli2, 24 December 2026. This record covers the
earlier configuration; validate the current settings when adopting them.

## Tooling and checks

Prose wraps at 100 columns. Embedded code keeps the layout of the language it shows.

`.prettierrc.json`:

```json
{
    "printWidth": 100,
    "tabWidth": 2,
    "useTabs": false,
    "endOfLine": "lf",
    "proseWrap": "preserve",
    "embeddedLanguageFormatting": "off"
}
```

`.markdownlint-cli2.jsonc`:

```jsonc
{
    "config": {
        "default": true,
        "MD013": { "line_length": 100, "code_block_line_length": 100, "tables": false },
        "MD033": false
    }
}
```

`justfile` lines:

```just
check:
    prettier --check "**/*.md"
    markdownlint-cli2 "**/*.md"

fix:
    prettier --write "**/*.md"
```
