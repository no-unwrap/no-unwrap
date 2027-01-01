# GLSL

## Style guide

- Use clang-format with 4 spaces and 100 columns. Use descriptive `lower_case` names, uppercase
  constants, and stage-specific file extensions.
- Keep interface layouts explicit, put declarations before the functions that use them, and document
  coordinate systems, units, precision, and host-visible buffer layout.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- List every supported dispatch or mode value. GLSL does not provide a closed-enum completeness
  proof; verify the allowed value set and reject invalid host input before dispatch.
- Check buffer indices and arithmetic ranges before use. Bound loops and workgroup sizes; document
  the behavior required for NaNs, infinities, and reduced precision.
- Keep barriers and memory ordering valid for every participating invocation. A path that skips
  required synchronization is a correctness failure.
- Compile and validate every stage and specialization. Compare output against a reference with
  stated tolerances, including boundary sizes and invalid inputs.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated. The earlier tool list named shaderc 2026.1, glslang 16.6, SPIRV-Tools, and
clang-format.

## Tooling and checks

- **Tools:** `glslc` compiles to SPIR-V, `spirv-val` validates it, and `clang-format` formats shader
  sources.
- **Files:** `.vert`, `.frag`, `.comp`, `.geom`, `.tesc`, and `.tese` identify stages.
- **Interfaces:** start with `#version 460`; explicitly assign each input, output, descriptor
  binding, and workgroup layout.
- **Silencing a rule means:** a diagnostic disabled with `#pragma`, a skipped SPIR-V validation
  failure, or an unchecked host-to-shader interface assumption.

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

For each maintained shader, run these commands with its source and output paths:

```sh
clang-format --dry-run --Werror "$shader"
glslc -Werror --target-env=vulkan1.3 "$shader" -o "$output"
spirv-val --target-env vulkan1.3 "$output"
```

The build creates output directories and propagates every command's failure. Compile every
maintained shader stage and supported specialization.
