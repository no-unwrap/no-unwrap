# Python

## Style guide

- Use Ruff's 4-space indentation, 100-column code, double quotes, and one imported name per line.
- Use `snake_case` for modules, functions, and variables; `CapWords` for classes; uppercase
  constants. Public APIs have typed parameters and returns, with imperative docstrings that fit 80
  columns.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Represent closed states with enums or discriminated unions and name every case. Set
  `reportMatchNotExhaustive = "error"`; a wildcard must not hide an added variant.
- Handle `None` and expected exceptions explicitly. An `assert`, cast, or type-ignore is not input
  validation; validate external values before treating them as typed data.
- Check indexing, numeric ranges, and array shapes before use. Bound work queues and input sizes;
  use context managers for resources.
- Tests cover every result variant, malformed data, empty inputs, and cleanup on failure. Keep stubs
  consistent with the runtime libraries they describe.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Exhaustiveness diagnostics:
[basedpyright configuration](https://docs.basedpyright.com/latest/configuration/config-files/).

## Validation status

Recorded checks (24 December 2026): Ruff 0.17.4, basedpyright 1.40.2 and pytest 9.2. This record
covers the earlier configuration; validate the current settings when adopting them.

## Tooling and checks

- **Tools:** `uv` manages the project (`pyproject.toml`, `uv.lock` committed). Ruff formats and
  lints, basedpyright checks types, pytest runs the tests. All three are in the `dev` dependency
  group, pinned to the versions the flake provides.
- **Flake packages:** `python312`, `uv`, `ruff`, `basedpyright`.
- **Silencing a rule means:** `# noqa`, `# type: ignore`, `# pyright: ignore`, `# fmt: off`,
  `# fmt: skip`, a per-file ignore for project code other than the one for tests below, the type
  `Any`, or a `cast` used to hide a wrong type.

`pyproject.toml`:

```toml
[dependency-groups]
dev = ["basedpyright==1.40.2", "pytest>=9.2", "ruff==0.17.4"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 100
indent-width = 4
target-version = "py312"
# With a src/ layout, name it, so that project imports sort last:
# src = ["src"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "lf"
docstring-code-format = true
docstring-code-line-length = 80

[tool.ruff.lint]
select = ["ALL"]
ignore = [
    "D203",   # Conflicts with D211
    "D213",   # Conflicts with D212
    "COM812", # Conflicts with Ruff formatter trailing commas
    "ISC001", # Conflicts with Ruff formatter implicit string concat
    "CPY001", # No copyright line on every file (No per-file copyright headers)
]
external = []

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["S101", "ANN", "D"]

[tool.ruff.lint.isort]
force-single-line = true

[tool.ruff.lint.pycodestyle]
max-doc-length = 80

[tool.ruff.lint.flake8-annotations]
allow-star-arg-any = false
suppress-none-returning = false

[tool.ruff.lint.mccabe]
max-complexity = 8

[tool.ruff.lint.pylint]
max-args = 5
max-branches = 8
max-returns = 3
max-statements = 30

[tool.basedpyright]
typeCheckingMode = "all"
pythonVersion = "3.12"
pythonPlatform = "All"
reportAny = "error"
reportExplicitAny = "error"
reportUnreachable = "error"
reportMatchNotExhaustive = "error"
reportImplicitRelativeImport = "error"
reportIgnoreCommentWithoutRule = "error"
reportUnnecessaryTypeIgnoreComment = "error"
reportUninitializedInstanceVariable = "error"
reportCallInDefaultInitializer = "error"
reportPropertyTypeMismatch = "error"
```

Two settings from the first draft of this standard are deliberately absent, because basedpyright
1.40 does not know them and exits 3 when it meets a setting it does not know:
`reportShadowedImports` (Ruff's A005 makes that check) and `reportCallInDefaultArgument` (its real
name is `reportCallInDefaultInitializer`, above).

`justfile` lines:

```just
check:
    uv run ruff format --check .
    uv run ruff check .
    uv run basedpyright

fix:
    uv run ruff format .
    uv run ruff check --fix .

test:
    uv run pytest
```

What these rules lead to, so that nobody has to find it out twice:

| The rule                                                                                             | What to write                                                                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A long string. Ruff forbids `+` between two literals; basedpyright forbids two literals side by side | Build it from named parts with an f-string, or use one triple-quoted string with a backslash at each line end                                                                                              |
| No `print` (T201)                                                                                    | One small function that writes a line to standard output; everything calls that                                                                                                                            |
| Imports only at the top of the file (PLC0415)                                                        | For a package that may not be installed: `importlib.import_module` where it is used, cast to a `Protocol` that names what is called                                                                        |
| Starting another program (S603, S606) cannot pass for a command built at run time                    | One module starts every program. It holds the only suppressions in the repository, one line each, naming its rule, and a test holds the count                                                              |
| Every folder is a package and every file name a valid module name (INP001, N999)                     | Add `__init__.py`. A notebook kept as a `.py` file is `nb01_subject.py`, not `01_subject.py`                                                                                                               |
| A library hands back `Any` (numpy reductions, torch calls, OpenCV)                                   | Keep the expression and wrap it once in `cast("the precise type", ...)`, or use a typed call that gives the same value                                                                                     |
| A library has no usable types                                                                        | A small stub package in `typings/` that declares only what is called. A type that exists only in the stub is named `_Like` and marked `@type_check_only`. A test compares every stub with the real library |
| The project package is not seen as typed                                                             | Add an empty `py.typed` file to it                                                                                                                                                                         |
| Data shaped like JSON                                                                                | A `TypedDict`, read once at the edge with `TypeAdapter(...).validate_json`                                                                                                                                 |
| Command-line arguments                                                                               | A subclass of `argparse.Namespace` with typed fields                                                                                                                                                       |
| A loop that must survive one item failing (BLE001 forbids a bare catch-all)                          | Submit the items to an executor and read `Future.exception()`, or catch the named errors                                                                                                                   |
| Numbers in test assertions (PLR2004)                                                                 | Compare whole values: a list, a tuple, a `Decimal("12.50")`                                                                                                                                                |
| Docstrings                                                                                           | First line is an order ("Return ...", "Say whether ..."), ends with a period, fits in 80 columns                                                                                                           |

Notebooks are kept as plain Python files in jupytext's percent format, so they are formatted, linted
and type-checked like any other file.
