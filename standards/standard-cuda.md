# CUDA

## Style guide

- Use clang-format with 4 spaces and 100 columns for `.cu` and `.cuh`. Use `CamelCase` types,
  `lower_case` functions and variables, and uppercase constants.
- Document kernel launch dimensions, memory layout, ownership, synchronization, and numerical
  tolerances. Keep host and device responsibilities explicit.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Name all closed-state cases in host and device dispatch. Check every CUDA status, immediate launch
  errors, and asynchronous errors at the required completion boundary.
- Validate launch dimensions and arithmetic before indexing. All participating threads must satisfy
  the barrier contract; no out-of-range access or assumed-success result extraction.
- Bound device memory and work, state stream and event dependencies, and release resources after
  their last use. Do not rely on timing to synchronize.
- Compare GPU results with a CPU reference on actual supported hardware. Run device memory and race
  checks; CPU-only tests cannot validate kernel execution.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated with a CUDA toolchain or supported GPU.

## Tooling and checks

CUDA sources use C++23. Host and device checks:

- **Format** `.cu` and `.cuh` with the configuration below.
- **Compile** with `nvcc -Werror all-warnings` and the C++ flags passed through with `-Xcompiler`.
- **Check host code** with `clang-tidy`. A kernel it cannot parse is checked by the compiler alone;
  say which files those are in the `justfile`, beside the command.
- **Every kernel has a plain CPU reference** for comparison on synthetic inputs. GPU comparisons
  require a GPU; running only the CPU reference is not a kernel test.
- **Silencing a rule means:** `NOLINT`, diagnostic suppression, unchecked casts, unchecked result
  extraction, raw owning `new`/`delete`, or ignored `cudaError_t`.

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

Enable every applicable host-code check apart from the excluded dependency-specific groups. The
groups taken out each check the use of one library or platform (Abseil, Boost, MPI, OpenMP,
Objective-C, Darwin, Android, the Linux kernel, Zircon, Altera's compiler for FPGAs), or are one
project's house rules for its own source (LLVM, its C library, Fuchsia). A project that uses one of
them switches that group back on. Two consequences worth knowing: every function is written
`auto name() -> type`, and headers use an include guard, because `#pragma once` is reported.

Host compiler flags for Clang, applied to host targets in `CMakeLists.txt` and passed through `nvcc`
with `-Xcompiler` as appropriate. Other host compilers need their own validated equivalents; do not
pass these flags blindly:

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

Host tests add `-fsanitize=address,undefined -fno-sanitize-recover=all` where supported. These do
not instrument device code. Also set `CMAKE_EXPORT_COMPILE_COMMANDS` to `ON`, so that `clang-tidy`
sees how each file is compiled.

`justfile` lines:

```just
check:
    git ls-files '*.cu' '*.cuh' | xargs clang-format --dry-run --Werror
    cmake --preset default
    git ls-files '*.cu' | xargs clang-tidy -p build

fix:
    git ls-files '*.cu' '*.cuh' | xargs clang-format -i

test:
    cmake --build build
    ctest --test-dir build --output-on-failure
```
