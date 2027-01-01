# Zig

## Style guide

- Use `zig fmt` with its fixed 4-space layout; wrap code manually at 100 columns.
- Use `TitleCase` for types, `camelCase` for ordinary functions, and `snake_case` for variables and
  fields. Document error sets, allocator ownership, and slice lifetimes.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Name every case in a closed enum switch. Use `else` only to reject values from an open external
  domain, not to absorb new owned variants.
- Propagate error unions with `try` or handle each error deliberately. Unwrap optionals through
  checked branches; no `.?`, `catch unreachable`, `orelse unreachable`, or panic-based failure
  handling.
- Prove bounds and conversion ranges before access. Keep runtime safety enabled, pass allocators
  explicitly, and use `defer`/`errdefer` for cleanup.
- Test allocation failure, empty slices, boundaries, every error path, and both debug and
  ReleaseSafe builds.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Language behavior: [Zig language reference](https://ziglang.org/documentation/master/).

## Validation status

Not yet validated (Zig 0.17.1 is the version in the pinned nixpkgs).

## Tooling and checks

- **Tools:** `zig` builds, formats and tests. There is no separate linter; the compiler refuses
  unused variables, unreachable code and ignored results, and it has no warnings, only errors.
- **Flake packages:** `zig`, `zls`.
- **Layout:** `zig fmt` has no settings and uses 4 spaces. It does not wrap lines, so the 100-column
  limit is held by `editorconfig-checker`.
- **Silencing a rule means:** `_ = value;` to discard a result that matters, `catch unreachable`,
  `orelse unreachable`, `unreachable` and `@panic` in code that ships, `@ptrCast` and `@intCast`
  without the range being proved just above, `anytype` where a concrete type would do,
  `@setRuntimeSafety(false)`.
- **Memory:** tests allocate through `std.testing.allocator`, which fails the test on a leak. Every
  function that allocates takes its allocator as a parameter.

`justfile` lines:

```just
check:
    editorconfig-checker
    zig fmt --check .
    zig build

fix:
    zig fmt .

test:
    zig build test
    zig build test -Doptimize=ReleaseSafe
```

`.editorconfig`:

```ini
root = true

[*.zig]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 100
```
