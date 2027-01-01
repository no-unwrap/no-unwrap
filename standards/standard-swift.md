# Swift

## Style guide

- Use swift-format with 4 spaces and 100 columns. Keep multiline trailing commas and let the
  formatter order imports.
- Use `UpperCamelCase` for types and `lowerCamelCase` for functions, properties, and enum cases.
  State public contracts in documentation comments; keep access as narrow as possible.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Name every case of an owned enum in `switch`; no blanket `default` hiding future cases. Handle
  unknown cases of externally evolving enums explicitly at the boundary.
- Use optional binding and typed error handling. No forced unwraps, `try!`, `as!`, implicitly
  unwrapped optionals, or discarded errors via `try?`.
- Check indices and conversions before use. Preserve actor isolation and checked `Sendable`
  conformance; propagate cancellation and release resources on every path.
- Test every case, absent values, failures, cancellation, and concurrency boundaries. Strict
  concurrency and compiler warnings must fail the build.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Language behavior:
[switch exhaustiveness](https://docs.swift.org/swift-book/LanguageGuide/ControlFlow.html).

## Validation status

Recorded checks (24 December 2026): swift-format 6.4.4 and SwiftLint 0.65.1. The compiler settings
have not been validated. `swiftlint analyze` was not run. This record covers the earlier
configuration; validate the current settings when adopting them.

## Tooling and checks

- **Tools:** Xcode's toolchain or SwiftPM builds. `swift-format` formats and lints, SwiftLint adds
  the rules swift-format lacks.
- **Flake packages:** `swiftlint`, `xcodegen` where the project file is generated. `swift-format`
  comes with the toolchain (`xcrun swift-format`).
- **Silencing a rule means:** `// swiftlint:disable`, `// swift-format-ignore`, a force unwrap `!`,
  `try!`, `as!`, an implicitly unwrapped optional, `@unchecked Sendable`, `nonisolated(unsafe)`,
  `fatalError` in code that ships.

`.swift-format` is the tool's own default configuration with the 4-space, 100-column layout rules
and every rule switched on. Generate it, so that it matches the installed version:

```sh
xcrun swift-format dump-configuration | python3 -c '
import json, sys
config = json.load(sys.stdin)
config.update({
    "indentation": {"spaces": 4},
    "tabWidth": 4,
    "lineLength": 100,
    "lineBreakBeforeEachArgument": True,
    "lineBreakBeforeEachGenericRequirement": True,
    "multilineTrailingCommaBehavior": "alwaysUsed",
})
config["rules"] = {name: True for name in config["rules"]}
json.dump(config, sys.stdout, indent=4, sort_keys=True)
' > .swift-format
```

Twelve rules are off by default and this turns them on, among them `NeverForceUnwrap`,
`NeverUseForceTry`, `NeverUseImplicitlyUnwrappedOptionals`, `AllPublicDeclarationsHaveDocumentation`
and `ValidateDocumentationComments`.

`.swiftlint.yml` switches on every rule SwiftLint has, the ones that need a full build included:

```yaml
strict: true
opt_in_rules:
  - all
analyzer_rules:
  - all
disabled_rules:
  # Each asks for the opposite of the rule or setting named beside it.
  - contrasted_opening_brace # opening_brace
  - explicit_enum_raw_value # redundant_string_enum_value
  - explicit_self # redundant_self_in_closure
  - extension_access_modifier # swift-format: NoAccessLevelOnExtensionDeclaration
  - object_literal # discouraged_object_literal
  - redundant_type_annotation # explicit_type_interface
  - sorted_imports # swift-format orders the imports
  # Asks for a `k` in front of every constant, against the naming rules above.
  - prefixed_toplevel_constant
  # Asks for a test library the project does not use.
  - prefer_nimble
line_length:
  warning: 100
  error: 100
cyclomatic_complexity:
  warning: 8
  error: 8
function_parameter_count:
  warning: 5
  error: 5
identifier_name:
  min_length: 2
trailing_comma:
  mandatory_comma: true
```

`swiftlint analyze` runs the rules that need a build. It reads the compiler's log
(`--compiler-log-path`), which the repository's build script saves.

Compiler settings, in `project.yml` for XcodeGen or the Xcode build settings:

```yaml
settings:
  base:
    SWIFT_VERSION: "6.0"
    SWIFT_STRICT_CONCURRENCY: complete
    SWIFT_TREAT_WARNINGS_AS_ERRORS: YES
    GCC_TREAT_WARNINGS_AS_ERRORS: YES
```

With SwiftPM alone, build and test with `-Xswiftc -warnings-as-errors`.

`justfile` lines:

```just
check:
    xcrun swift-format lint --strict --recursive --configuration .swift-format .
    swiftlint lint --strict
    swiftlint analyze --strict --compiler-log-path build/xcodebuild.log

fix:
    xcrun swift-format format --in-place --recursive --configuration .swift-format .

test:
    swift test -Xswiftc -warnings-as-errors
```

For an app built with Xcode, `test` is the repository's own script that runs `xcodebuild test`.
