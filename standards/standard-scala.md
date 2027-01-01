# Scala

## Style guide

- Use scalafmt with 4 spaces, 100 columns, trailing commas, and 80-column Scaladoc as configured
  below.
- Use `UpperCamelCase` for types and `lowerCamelCase` for values and methods. Prefer immutable
  values and small sealed hierarchies; give public interfaces explicit types.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Use enums or sealed hierarchies for closed states and name every case in matches. Exhaustiveness
  warnings are fatal; no wildcard hiding new cases or `@unchecked` bypass.
- Use `Option` and typed errors such as `Either`. No unchecked `Option.get`, `Try.get`, partial
  collection access, `asInstanceOf`, or null-based success assumptions.
- Handle asynchronous failures and cancellation, bound concurrent work, and close resources on all
  paths. Check conversion ranges and externally supplied collection indices.
- Test all variants, missing values, malformed data, and asynchronous failures. Adding a state must
  expose incomplete handlers.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Language behavior: [Scala pattern matching](https://docs.scala-lang.org/tour/pattern-matching.html).

## Validation status

Not yet validated (Scala 3.9, scalafmt 3.11.5 and Scalafix 0.12 are in the pinned nixpkgs).

## Tooling and checks

- **Tools:** sbt builds, scalafmt formats, Scalafix lints and sorts imports, the Scala 3 compiler
  does the rest.
- **Flake packages:** `scala_3`, `sbt`, `scalafmt`, `scalafix`.
- **Silencing a rule means:** `@nowarn`, `// scalafix:off`, `// scalafix:ok`, `// format: off`,
  `asInstanceOf`, `isInstanceOf`, `null`, `var`, `return`, a thrown exception where a typed error
  would do.

`.scalafmt.conf`:

```hocon
version = "3.11.5"
runner.dialect = scala3
maxColumn = 100
indent.main = 4
indent.callSite = 4
indent.defnSite = 4
indent.ctorSite = 4
indent.extendSite = 4
trailingCommas = always
docstrings.style = Asterisk
docstrings.wrap = yes
docstrings.wrapMaxColumn = 80
rewrite.rules = [Imports, SortModifiers]
rewrite.imports.expand = true
rewrite.imports.sort = ascii
```

`.scalafix.conf`:

```hocon
rules = [OrganizeImports, DisableSyntax, RemoveUnused]
DisableSyntax {
    noVars = true
    noNulls = true
    noReturns = true
    noThrows = true
    noAsInstanceOf = true
    noIsInstanceOf = true
    noXml = true
    noFinalize = true
}
```

Compiler options in `build.sbt`:

```scala
scalacOptions ++= Seq(
    "-Werror",
    "-Wunused:all",
    "-Wvalue-discard",
    "-Wnonunit-statement",
    "-Wsafe-init",
    "-Yexplicit-nulls",
    "-language:strictEquality",
    "-deprecation",
    "-feature",
    "-unchecked",
)
```

`justfile` lines:

```just
check:
    scalafmt --check
    sbt "scalafixAll --check" compile

fix:
    scalafmt
    sbt scalafixAll

test:
    sbt test
```
