# TypeScript

## Style guide

- Author `.ts` and `.tsx` as ES modules. JavaScript is generated output when a runtime needs it; do
  not maintain a parallel handwritten JavaScript implementation.
- Use Biome with 4 spaces, 100 columns, double quotes, semicolons, and multiline trailing commas.
  Use `PascalCase` types and `camelCase` values; document public types and error contracts.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Represent closed states with discriminated unions and handle every variant. Require a
  compiler-checked `never` obligation for exhaustive dispatch; no default that silently absorbs a
  new state.
- Validate external data from `unknown`. No `any`, non-null `!`, unchecked assertions, or ignore
  directives; handle absence and expected failure in the result type.
- Check collection access and numeric ranges. Await or handle each promise, propagate cancellation,
  and bound concurrent work and queues.
- Test all union variants, runtime input validation, rejection paths, and generated output where it
  is deployed. Keep `allowJs` false; type checking does not validate external data.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Compiler behavior:
[exhaustiveness checking](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking)
and [allowJs](https://www.typescriptlang.org/tsconfig/allowJs.html).

## Validation status

Recorded checks (24 December 2026): Biome 2.6.8 and the TypeScript compiler 7.0.2. This record
covers the earlier configuration; validate the current settings when adopting them.

## Tooling and checks

- **Tools:** the repository's package manager with its lock file committed. Biome formats and lints;
  `tsc` checks types. New code is TypeScript, as ES modules (`"type": "module"`).
- **Flake packages:** `nodejs`, `biome`, `typescript`.
- **Silencing a rule means:** `// biome-ignore`, `// eslint-disable`, `@ts-ignore`,
  `@ts-expect-error`, `@ts-nocheck`, the type `any`, an `as` cast other than `as const`, the
  non-null `!`.

`biome.json`:

```json
{
    "$schema": "https://biomejs.dev/schemas/2.6.8/schema.json",
    "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
    "formatter": {
        "enabled": true,
        "indentStyle": "space",
        "indentWidth": 4,
        "lineWidth": 100,
        "lineEnding": "lf"
    },
    "javascript": {
        "formatter": { "quoteStyle": "double", "trailingCommas": "all", "semicolons": "always" }
    },
    "linter": {
        "enabled": true,
        "rules": {
            "preset": "all",
            "complexity": {
                "noExcessiveCognitiveComplexity": {
                    "level": "error",
                    "options": { "maxAllowedComplexity": 8 }
                }
            }
        }
    },
    "assist": { "actions": { "source": { "organizeImports": "on" } } }
}
```

Biome 2.6 calls the rule set `preset`; the older `"recommended": true` is deprecated. The `vcs`
block needs a `.gitignore` at the root. The
[`javascript` formatter section](https://biomejs.dev/reference/configuration/#javascript) also
configures TypeScript; it does not permit handwritten JavaScript sources.

`tsconfig.json`:

```json
{
    "compilerOptions": {
        "target": "ES2023",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        "strict": true,
        "allowJs": false,
        "noUncheckedIndexedAccess": true,
        "exactOptionalPropertyTypes": true,
        "noImplicitOverride": true,
        "noImplicitReturns": true,
        "noFallthroughCasesInSwitch": true,
        "noPropertyAccessFromIndexSignature": true,
        "noUnusedLocals": true,
        "noUnusedParameters": true,
        "allowUnreachableCode": false,
        "allowUnusedLabels": false,
        "verbatimModuleSyntax": true,
        "isolatedModules": true,
        "forceConsistentCasingInFileNames": true,
        "noEmit": true
    }
}
```

The configuration above checks types without emitting files. When deployment needs JavaScript, use a
build configuration that emits from these TypeScript sources into the project's output directory.
Generated files are not edited by hand.

`justfile` lines:

```just
check:
    biome check .
    tsc --project tsconfig.json

fix:
    biome check --write .

test:
    node --test
```
