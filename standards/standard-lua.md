# Lua

## Style guide

- Use StyLua with 4 spaces, 100-column code, and preferred double quotes; comments fit 80 columns.
  Keep declarations local and modules explicit.
- Use descriptive `snake_case` names and document each function's input shape, return values, nil
  behavior, and resource ownership.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Use explicit tags for finite states. Check dispatch-table keys against the allowed tag set and
  test every tag; Lua has no static exhaustiveness guarantee.
- Handle missing values and failure returns explicitly. Check the status from `pcall` or `xpcall`;
  no assert-based extraction of an expected result or ignored error return.
- Validate table shape, indices, numeric ranges, and input sizes. Bound loops and retained state,
  and release host resources on every exit.
- Test all result shapes, missing keys, malformed input, and cleanup using the same Lua runtime as
  the deployed host.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Protected calls: [Lua reference manual](https://www.lua.org/manual/5.4/manual.html#pdf-pcall).

## Validation status

Recorded checks (24 December 2026): StyLua 2.6.0 and Luacheck 1.2.0. This record covers the earlier
configuration; validate the current settings when adopting them.

## Tooling and checks

- **Tools:** StyLua formats, Luacheck lints.
- **Flake packages:** `stylua`, `lua54Packages.luacheck`.
- **Silencing a rule means:** `-- luacheck: ignore`, `-- stylua: ignore`, `---@diagnostic disable`.

`stylua.toml`:

```toml
column_width = 100
line_endings = "Unix"
indent_type = "Spaces"
indent_width = 4
quote_style = "AutoPreferDouble"
call_parentheses = "Always"
collapse_simple_statement = "Never"

[sort_requires]
enabled = true
```

`.luacheckrc`. In an editor's configuration, name the global the editor provides (for Neovim,
`globals = { "vim" }`):

```lua
std = "luajit"
max_line_length = 100
max_comment_line_length = 80
max_cyclomatic_complexity = 8
```

`justfile` lines:

```just
check:
    stylua --check .
    luacheck .

fix:
    stylua .
```
