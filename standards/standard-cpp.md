# C++

## Style guide

- Use clang-format with 4 spaces, 100 columns, braces, and include guards. Use `.cpp` sources and
  `.hpp` headers.
- Use `CamelCase` types, `lower_case` functions and variables, uppercase constants, and trailing
  return types. Keep ownership in types, interfaces narrow, and headers independently includable.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Name every scoped-enum case. Visit each `std::variant` alternative explicitly; generic catch-all
  visitors must not accept an added alternative unnoticed.
- Use typed results such as `std::expected` for expected failure. Check state before accessing
  optional or expected values; no unchecked `.value()`, dereference, `std::get`, or indexing.
- Use RAII for cleanup, checked conversions and arithmetic, and explicit lifetime bounds. No raw
  owning `new`/`delete`; control allocation and exception behavior at subsystem boundaries.
- Exercise all alternatives and failures, including allocation and cleanup. Run sanitizer checks and
  verify that adding a variant breaks incomplete handling.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Access behavior: [std::expected::value](https://en.cppreference.com/cpp/utility/expected/value).

## Validation status

Recorded checks (24 December 2026): clang-format and clang-tidy 21.1.8, and the compiler flags with
Apple Clang 21.0.0. CMake integration was not checked. This record covers the earlier configuration;
validate the current settings when adopting them.

## Tooling and checks

- **Tools:** CMake with Ninja, building with Clang. `clang-format` formats, `clang-tidy` lints
  against the compile commands, the sanitizers run under the tests.
- **Flake packages:** `clang-tools`, `cmake`, `ninja`, the compiler.
- **Standard:** C++23.
- **Silencing a rule means:** `// NOLINT`, `// NOLINTNEXTLINE`, `// clang-format off`,
  `#pragma ... diagnostic ignored`, a `-Wno-...` flag, a C-style cast or `reinterpret_cast`,
  `const_cast`, a `(void)` cast to drop a result, raw `new` and `delete`, `goto`.

`.clang-format`:

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
TabWidth: 4
UseTab: Never
ColumnLimit: 100
AccessModifierOffset: -4
AlignAfterOpenBracket: BlockIndent
BinPackArguments: false
BinPackParameters: OnePerLine
PackConstructorInitializers: NextLineOnly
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
  readability-identifier-naming.ClassCase: CamelCase
  readability-identifier-naming.StructCase: CamelCase
  readability-identifier-naming.EnumCase: CamelCase
  readability-identifier-naming.FunctionCase: lower_case
  readability-identifier-naming.VariableCase: lower_case
  readability-identifier-naming.ParameterCase: lower_case
  readability-identifier-naming.NamespaceCase: lower_case
  readability-identifier-naming.MacroDefinitionCase: UPPER_CASE
  readability-identifier-naming.ConstexprVariableCase: UPPER_CASE
```

Enable every applicable C++ check apart from the excluded dependency-specific groups. The groups
taken out each check the use of one library or platform (Abseil, Boost, MPI, OpenMP, Objective-C,
Darwin, Android, the Linux kernel, Zircon, Altera's compiler for FPGAs), or are one project's house
rules for its own source (LLVM, its C library, Fuchsia). A project that uses one of them switches
that group back on. Two consequences worth knowing: every function is written `auto name() -> type`,
and headers use an include guard, because `#pragma once` is reported.

Compiler flags, set once in `CMakeLists.txt` for project targets. Clang has one flag for every
warning it knows, so the list starts full:

```text
-Weverything -Werror -Wswitch-enum -Wcovered-switch-default
-Wno-c++98-compat -Wno-c++98-compat-pedantic
-Wno-pre-c++14-compat -Wno-pre-c++14-compat-pedantic
-Wno-pre-c++17-compat -Wno-pre-c++17-compat-pedantic
-Wno-pre-c++20-compat -Wno-pre-c++20-compat-pedantic
-Wno-pre-c++23-compat -Wno-pre-c++23-compat-pedantic
-Wno-padded
-Wno-switch-default
-Wno-poison-system-directories
```

| Switched off                     | Why                                                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------------------------------- |
| The C++ `compat` flags           | They report every feature newer than an older standard. The standard here is C++23                       |
| `-Wno-padded`                    | The padding a structure needs differs from one machine to the next                                       |
| `-Wno-switch-default`            | Asks for a `default` in every `switch`. `-Wcovered-switch-default` forbids one where every case is named |
| `-Wno-poison-system-directories` | Is about where the machine keeps its own headers, not about the code                                     |

Tests add `-fsanitize=address,undefined -fno-sanitize-recover=all`. Also set
`CMAKE_EXPORT_COMPILE_COMMANDS` to `ON`, so that `clang-tidy` sees how each file is compiled.

`justfile` lines:

```just
check:
    git ls-files '*.cpp' '*.hpp' | xargs clang-format --dry-run --Werror
    cmake --preset default
    git ls-files '*.cpp' | xargs clang-tidy -p build

fix:
    git ls-files '*.cpp' '*.hpp' | xargs clang-format -i

test:
    cmake --build build
    ctest --test-dir build --output-on-failure
```
