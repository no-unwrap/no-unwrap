# Elixir

## Style guide

- Use `mix format` with its fixed 2-space indentation and a 100-column line limit. Use `snake_case`
  functions and variables and `CamelCase` modules.
- Document public functions with `@spec` and `@doc`, modules with `@moduledoc`, and result tuples
  with a consistent shape.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Handle every documented tagged result in `case` and `with`. Test the complete tag set; Dialyzer
  success is not proof that every runtime input is covered.
- Use `{:ok, value}` and `{:error, reason}` for expected failures. No bang calls or success-only `=`
  matches on fallible results; a `with` must propagate or handle each failure shape.
- Reject unknown external messages explicitly. Bound mailboxes and worker concurrency, set timeouts,
  and document ownership and cleanup of external resources.
- Test failure replies, timeouts, cancellation, and supervisor restart limits. Supervision must not
  substitute for handling ordinary invalid input.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Failure matching: [Elixir with](https://hexdocs.pm/elixir/Kernel.SpecialForms.html#with/1).

## Validation status

Not yet validated (Elixir 1.18.6 is in the pinned nixpkgs).

## Tooling and checks

- **Tools:** Mix builds and formats, Credo lints, Dialyzer (through Dialyxir) checks types.
- **Flake packages:** `elixir`, `erlang`.
- **Layout:** `mix format` fixes indentation at 2 spaces and has no setting for it, so 2 it is. The
  line length is set to 100.
- **Every public function** has a `@spec` and a `@doc`; every module a `@moduledoc`.
- **Silencing a rule means:** `# credo:disable-for-...`, `@dialyzer {:nowarn_function, ...}`,
  `@moduledoc false` on a public module, a bare `rescue` that catches everything, a `try`/`catch`
  that discards a failure or fabricates success.

`.formatter.exs`:

```elixir
[
    inputs: ["{mix,.formatter}.exs", "{config,lib,test}/**/*.{ex,exs}"],
    line_length: 100
]
```

`.credo.exs` is the file that `mix credo gen.config` writes, with every check moved from its
`disabled` list to its `enabled` list and these settings given:

```elixir
{Credo.Check.Readability.MaxLineLength, [max_length: 100]},
{Credo.Check.Readability.Specs, []},
{Credo.Check.Refactor.CyclomaticComplexity, [max_complexity: 8]},
{Credo.Check.Refactor.FunctionArity, [max_arity: 5]},
{Credo.Check.Refactor.Nesting, [max_nesting: 2]},
```

Dialyzer flags in `mix.exs`:

```elixir
dialyzer: [flags: [:error_handling, :extra_return, :missing_return, :unmatched_returns]]
```

`justfile` lines:

```just
check:
    mix format --check-formatted
    mix compile --warnings-as-errors --force
    mix credo --strict
    mix dialyzer
    mix deps.unlock --check-unused

fix:
    mix format

test:
    mix test --warnings-as-errors
```
