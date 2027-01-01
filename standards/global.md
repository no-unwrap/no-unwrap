# The rules in every language

These are the shared defaults and the fallback when a language has no more specific rule. Each
language standard includes its own style, assurance requirements, tools, and validation status so it
can be used on its own. Language-specific differences are stated explicitly; they do not silently
weaken the common requirements.

## Style guide

### Layout

| Rule                                    | Value                                                                |
| --------------------------------------- | -------------------------------------------------------------------- |
| Indentation                             | 4 spaces, no tabs                                                    |
| Line length, code                       | 100 columns                                                          |
| Line length, comments and documentation | 100 columns                                                          |
| Line endings, encoding                  | LF, UTF-8, one newline at the end of the file, no trailing spaces    |
| A list that wraps                       | One item a line, with a trailing comma where the language allows one |
| Imports                                 | One name an import line, where the language allows it                |

The language's formatter decides everything else, and its output is final. Nobody formats by hand
against it.

**These hold in every language**, including those whose community indents differently (Nix, Ruby,
Ada, Lean) and those with no formatter at all. The only exceptions are the places where there is no
choice to make:

- **Two formatters fix the indentation and have no setting for it.** Go's `gofmt` writes tabs and
  Elixir's `mix format` writes 2 spaces. There the formatter wins. Both still keep to 100 columns.
- **Four kinds of file are indented by their own syntax.** A Makefile recipe starts with a tab. Lisp
  lines up under the code above it. In YAML and in Markdown the text of a list item starts two
  columns after its dash, so both nest by 2.

### Names

- Follow the language's own idiom for case (`snake_case` in Python and Rust, `camelCase` in Swift,
  and so on). The linter for each language enforces it.
- Names are whole words that say what the thing is. No one-letter names, and no abbreviations a
  newcomer would have to look up.
- A file is named for what it holds, in the form the language can import.

## Every warning is an error, and nothing is silenced

- **Turn on every rule the tool has.** That is `select = ["ALL"]` in Ruff, every lint group in
  Clippy, `-Weverything` in Clang and GHC, every check in clang-tidy. The list starts full.
- **A rule leaves the list for one of three reasons only:** it contradicts another rule that stays
  on, it contradicts the formatter or this file, or it checks the use of a library or platform the
  project does not have. Each one is named in the configuration file with its reason beside it.
- **A rule that only asks for more work stays on.**
- The compiler and the type checker run in their strictest mode, with warnings as errors.
- **No suppression comments and no escape hatches.** The language standards list what counts as one
  in each language (`# noqa`, `#[allow]`, `// NOLINT`, `!`, `unsafe`, `sorry` and their kin). Fix
  the code or the types instead.
- **Where a rule truly cannot be met**, the exception is made once, in one place, naming the one
  rule, with the reason on the same line. A test or a check in `just check` then fails if an
  unapproved exception appears elsewhere. The project records the exact scope and number of its
  approved exceptions.
- A setting that would switch a rule off for a whole folder of maintained code is a suppression.
  Tools skip only material outside the project's maintained sources.

## Types

- Use static types wherever the language has them: every parameter, every return value, every field.
- No "anything goes" type: `Any` in Python, `any` in TypeScript, `interface{}` in Go, `void *` in C,
  `Obj.magic`, `dynamic`.
- No unchecked conversion: casts that can lose data, forced downcasts, `unsafe` blocks,
  reinterpreting memory.
- At the edge of a library that gives loose types, say the precise type once, at that edge, and keep
  everything inside typed.

## Errors

- No panics, aborts or forced unwraps in code that ships. Handle the error or hand it to the caller
  in the type.
- Never catch everything and carry on in silence. Catch the errors you mean to handle.
- A failure says what failed and on what input.

## Exhaustive state handling

- Model closed states explicitly and handle every defined variant. A wildcard or default must not
  hide a new variant. Reject unknown external values at the boundary.
- Use compiler exhaustiveness checks where available. Otherwise check a declared set of states
  against the handlers and test every state; dynamic matching alone is not evidence of completeness.
- Never extract an optional or successful result without establishing its state. Validate inputs
  before conversions, arithmetic, indexing, or dereferencing.
- An error path remains an error path. Cleanup, retries, and fallbacks must not turn a failed
  required operation into apparent success.

## Assurance evidence

- State requirements, contracts, invariants, and failure behavior before relying on an
  implementation. Link each requirement to the code and evidence that establishes it.
- Establish resource bounds where required: memory, stack, input size, work, time, concurrency, and
  retries. State ownership, synchronization, and cleanup obligations.
- Verify normal behavior, every state and error variant, boundary values, malformed inputs,
  exhaustion, and cancellation. Use analysis, tests, and proofs appropriate to the claim; record
  what each check covers and what it leaves unestablished.
- Keep tool versions, settings, inputs, and results reproducible. A recorded check applies to the
  configuration that was run, not automatically to a later revision.
- Certification-oriented discipline requires traceable evidence and reviewed exceptions; formatting,
  linting, and a passing test suite are parts of that evidence.

## Size

Where the linter can measure them, these limits are set:

| Limit                                                | Value |
| ---------------------------------------------------- | ----- |
| Complexity of one function (cyclomatic or cognitive) | 8     |
| Parameters of one function                           | 5     |
| Statements in one function                           | 30    |
| Branches in one function                             | 8     |
| Return points in one function                        | 3     |

When a function is over a limit, split it into named helpers or gather related values into one small
record. Do not raise the limit.

## Comments and documentation

- Every public module, type and function says what it is for, in the form the language's
  documentation tool reads.
- A comment says why, not what. No commented-out code.
- No copyright line on every file. The licence, if there is one, is one file at the root.
- A repository's own rule on comments holds.

## Tests

- Executable projects have tests and one documented command runs them, such as `just test`.
  Content-only repositories use relevant content checks.
- Tests need no private data, no network and no model. They use made-up data.
- A test that cannot fail proves nothing: when a test is written for a fault, check that it fails on
  the faulty code.

## Project files and checks

Executable projects add the files needed to enforce their requirements and keep their checks
reproducible. The examples below are a starting point for that work. They do not require a Markdown
archive or a plain static website to add a build environment, task runner, hooks, or a test harness.

| File                                | Purpose                                                                                                                            |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `.editorconfig`                     | The [layout rules](#layout), read by editors, by `shfmt`, and by `editorconfig-checker`                                            |
| `justfile`                          | The one way to run the checks: `check`, `fix`, `test`, `all`, `hooks`                                                              |
| `.githooks/pre-push`                | Optional hook to run the project's checks before a push                                                                            |
| `flake.nix`, `flake.lock`, `.envrc` | The tools, pinned. In a repository that holds private data they live in `nix/` ([tools and dependencies](#tools-and-dependencies)) |
| `.gitignore`                        | Caches, build output, environments, and any private data                                                                           |
| The language's own files            | From the matching language standard                                                                                                |

`.editorconfig`:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 100

[*.{yaml,yml}]
indent_size = 2

[*.{md,org}]
indent_size = unset
max_line_length = off
trim_trailing_whitespace = false

[*.{ex,exs}]
indent_size = 2

[*.go]
indent_style = tab

[{Makefile,*.mk}]
indent_style = tab

[*.{el,lisp,scm}]
indent_size = unset

[*.{sh,bash,zsh}]
switch_case_indent = true
binary_next_line = true
space_redirects = true
```

`editorconfig-checker` holds every file to it, whatever the language, so the layout is enforced even
where no formatter exists. Markdown and Org are indented relative to their list markers, so their
indentation is left to Prettier and to the writer. Paths that are outside the maintained sources are
named in `.editorconfig-checker.json`:

```json
{
    "Exclude": ["vendor/", "\\.lock$"]
}
```

`justfile`. Each language adds its lines from its language standard to `check`, `fix` and `test`:

```just
# The checks every change has to pass. `just` lists them.

# List the recipes.
default:
    @just --list

# Everything: layout, format, lint, types, then the tests.
all: check test

# Say whether anything fails the standard, without changing a file.
check:
    editorconfig-checker
    just --fmt --check

# Format the code and apply the fixes that are safe.
fix:
    just --fmt

# Run the tests.
test:
    @echo "configure the project test command before using this recipe"
    @exit 1

# Have git run the checks before every push. Once in each clone.
hooks:
    git config core.hooksPath .githooks
```

`.githooks/pre-push` (executable):

```sh
#!/bin/sh
# Run the checks before anything is pushed. Turn this on once in each clone
# with `just hooks`. To push once without it: `git push --no-verify`.
set -e
cd "$(git rev-parse --show-toplevel)"
just all
```

## Tools and dependencies

- **Executable projects own their tool environment.** Where Nix is used, tools come from the
  repository's flake, optionally entered with direnv. Do not install project runtimes globally.
  Content-only repositories do not need a flake.
- **The language's own package manager stays** and its lock file is committed (`uv.lock`,
  `Cargo.lock`, and so on). Nix supplies the tools; it does not replace the package manager.
- **Where the same tool is also a project dependency** (Ruff in a Python `dev` group, for example),
  pin it there to the version the flake provides, so both give the same answer.
- **A repository that holds private data keeps its flake in `nix/`**, with `.envrc` reading
  `use flake path:./nix`. Only that folder is then copied into the Nix store. Such a flake has no
  `checks` output, because Nix cannot see the code; the checks are the `justfile` recipes.

The shell every flake starts from:

```nix
{
    description = "What this repository is";

    inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixpkgs-26.11";

    outputs =
        { nixpkgs, ... }:
        let
            systems = [
                "aarch64-darwin"
                "x86_64-linux"
            ];
            forSystems = nixpkgs.lib.genAttrs systems;
        in
        {
            devShells = forSystems (
                system:
                let
                    pkgs = import nixpkgs { inherit system; };
                in
                {
                    default = pkgs.mkShellNoCC {
                        packages = [
                            pkgs.just
                            pkgs.editorconfig-checker
                            pkgs.nixfmt
                            pkgs.statix
                            pkgs.deadnix
                        ];
                    };
                }
            );
        };
}
```

## Git

- I decide when changes are committed or pushed. Commits carry no co-author or "generated with"
  attribution.
- A commit message is a short imperative subject, a blank line, then plain sentences saying what
  changed and why.
- Before any push, check that nothing private is staged.
- Follow the repository's own rule on branches and on the tool (`git` or `jj`).

## Believe the exit code, and read what the tool said

Two real cases from this standard's first use:

- **basedpyright printed "0 errors" and exited 3**, because the configuration named a setting it
  does not know. The check had failed.
- **`rustfmt` on the stable toolchain printed a warning and exited 0** for settings that only the
  nightly formatter applies. The check had passed while doing nothing.

So a check passes only when the command exits 0 **and** prints no warning about its own
configuration. When adding a setting, run the tool once and read its output.

## Adding a language

These defaults apply from the first file. A new language standard is self-contained: include its
style, error and state handling, tool configuration, commands, and validation status. To add it:

1. **Find the formatter the language's community uses.** Give it 4 spaces and 100 columns if it has
   settings. If it has none, its style wins ([layout](#layout)).
2. **Find the strictest linter and turn every rule on.** Then switch off only the rules that
   contradict another rule or the formatter, each with its reason beside it.
3. **Put the compiler or type checker in its strictest mode**, with warnings as errors.
4. **List what counts as silencing a rule** in that language: the comment forms, the attributes, and
   the escape hatches of its type system.
5. **Apply the [size limits](#size)** wherever the linter can measure them.
6. **Pin the tools in the project's environment** and add the language's checks to its documented
   commands. Where Nix and just are used, update the flake and `justfile`.
7. **Run each tool once on a small file and read what it says**
   ([diagnostic checks](#believe-the-exit-code-and-read-what-the-tool-said)). A setting the tool
   does not know is the commonest mistake.
8. **Define complete state handling and safe result access** in the language's own terms. Explain
   the checks used when the compiler cannot establish exhaustiveness.
9. **Review the new entry** against the existing language standards before adding it to this
   directory.
