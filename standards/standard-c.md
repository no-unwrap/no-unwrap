# C

## Style guide

- Use clang-format with 4 spaces, 100 columns, braces for control flow, and include guards. Use `.c`
  sources and `.h` headers.
- Use `lower_case` functions, variables, and parameters; `CamelCase` structure and enum tags;
  uppercase macros. Prefix exported symbols by module, and document ownership, lengths, and error
  statuses.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Name every enumerator in a closed-state `switch`; keep `-Wswitch-enum` and
  `-Wcovered-switch-default` fatal. Validate external integers before converting them to enums.
- Return and check explicit status values. Never dereference a pointer or consume an output
  parameter before establishing its validity; no abort or assertion as expected-error handling.
- Check lengths and arithmetic before access or allocation; use C23 checked integer operations where
  appropriate. State aliasing, lifetime, alignment, and resource bounds.
- Test every status and boundary, malformed inputs, resource exhaustion, and concurrency behavior.
  Run sanitizer tests and retain requirements-linked coverage evidence.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Diagnostics:
[Clang switch warnings](https://clang.llvm.org/docs/DiagnosticsReference.html#wswitch-enum).

## Validation status

Recorded checks (24 December 2026): clang-format and clang-tidy 21.1.8, and the compiler flags with
Apple Clang 21.0.0. CMake integration was not checked. This record covers the earlier configuration;
validate the current settings when adopting them.

## Tooling and checks

- **Tools:** CMake with Ninja, building with Clang. `clang-format` formats, `clang-tidy` lints
  against the compile commands, the sanitizers run under the tests.
- **Flake packages:** `clang-tools`, `cmake`, `ninja`, the compiler.
- **Standard:** C23.
- **Silencing a rule means:** `// NOLINT`, `// NOLINTNEXTLINE`, `// clang-format off`,
  `#pragma ... diagnostic ignored`, a `-Wno-...` flag, an unchecked narrowing or pointer cast, a
  `(void)` cast to drop a result, `goto`, ignoring an error status.

`.clang-format`:

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
TabWidth: 4
UseTab: Never
ColumnLimit: 100
AlignAfterOpenBracket: BlockIndent
BinPackArguments: false
BinPackParameters: OnePerLine
AllowShortFunctionsOnASingleLine: Empty
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
InsertBraces: true
InsertNewlineAtEOF: true
LineEnding: LF
PointerAlignment: Left
ReflowComments: true
SortIncludes: CaseSensitive
IncludeBlocks: Regroup
```

`.clang-tidy`:

```yaml
Checks: >
  *,
  -abseil-*,
  -altera-*,
  -android-*,
  -boost-*,
  -darwin-*,
  -fuchsia-*,
  -linuxkernel-*,
  -llvm-*,
  -llvmlibc-*,
  -mpi-*,
  -objc-*,
  -openmp-*,
  -zircon-*
WarningsAsErrors: '*'
HeaderFilterRegex: '.*'
FormatStyle: file
CheckOptions:
  readability-function-cognitive-complexity.Threshold: 8
  readability-function-size.StatementThreshold: 30
  readability-function-size.ParameterThreshold: 5
  readability-function-size.BranchThreshold: 8
  readability-identifier-length.MinimumVariableNameLength: 2
  readability-identifier-length.MinimumParameterNameLength: 2
  readability-identifier-naming.StructCase: CamelCase
  readability-identifier-naming.EnumCase: CamelCase
  readability-identifier-naming.FunctionCase: lower_case
  readability-identifier-naming.VariableCase: lower_case
  readability-identifier-naming.ParameterCase: lower_case
  readability-identifier-naming.MacroDefinitionCase: UPPER_CASE
```

Enable the checks applicable to C. The excluded groups concern other libraries, platforms, or
project-specific conventions; enable a group when its dependency is used. Headers use include
guards. C++-only naming and trailing-return rules do not apply to C.

Compiler flags, set once in `CMakeLists.txt` for project targets. Clang has one flag for every
warning it knows, so the list starts full:

```text
-Weverything -Werror -Wswitch-enum -Wcovered-switch-default
-Wno-pre-c23-compat -Wno-declaration-after-statement
-Wno-padded
-Wno-switch-default
-Wno-poison-system-directories
```

| Switched off                                                 | Why                                                                                                      |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `-Wno-pre-c23-compat` and `-Wno-declaration-after-statement` | They report every feature newer than an older standard. The standard here is C23                         |
| `-Wno-padded`                                                | The padding a structure needs differs from one machine to the next                                       |
| `-Wno-switch-default`                                        | Asks for a `default` in every `switch`. `-Wcovered-switch-default` forbids one where every case is named |
| `-Wno-poison-system-directories`                             | Is about where the machine keeps its own headers, not about the code                                     |

Tests add `-fsanitize=address,undefined -fno-sanitize-recover=all`. Also set
`CMAKE_EXPORT_COMPILE_COMMANDS` to `ON`, so that `clang-tidy` sees how each file is compiled.

`justfile` lines:

```just
check:
    git ls-files '*.c' '*.h' | xargs clang-format --dry-run --Werror
    cmake --preset default
    git ls-files '*.c' | xargs clang-tidy -p build

fix:
    git ls-files '*.c' '*.h' | xargs clang-format -i

test:
    cmake --build build
    ctest --test-dir build --output-on-failure
```
