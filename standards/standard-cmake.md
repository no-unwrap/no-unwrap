# CMake

## Style guide

- Use gersemi with 4 spaces and 100 columns. Use lowercase commands, descriptive target and function
  names, and uppercase only for established CMake or public cache variables.
- Quote path arguments and attach includes, definitions, options, and dependencies to targets. Keep
  generated output in the build directory.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Validate the complete set of build modes and option combinations. Unsupported selections or
  missing required dependencies must fail configuration.
- Keep dependency and generated-file relationships explicit. Check subprocess results, propagate
  failures, and never label a skipped build or empty test suite as passing.
- Pin the required toolchain and dependency inputs. Configure and test every supported compiler,
  platform, and feature combination with requirements-linked evidence.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated with gersemi or a project build.

## Tooling and checks

`.gersemirc`:

```yaml
line_length: 100
indent: 4
```

`justfile` lines:

```just
check:
    gersemi --check CMakeLists.txt cmake
    cmake --preset default

fix:
    gersemi --in-place CMakeLists.txt cmake

test:
    cmake --build build
    ctest --test-dir build --output-on-failure
```

Name only maintained CMake paths in these commands; omit `cmake/` when it is absent. The project
defines its own preset and build directory.
