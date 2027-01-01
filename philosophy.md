# Engineering philosophy

I want software to have an understandable purpose, explicit limits, and evidence
for its claims. My aim is to understand the model, the data, the systems that
execute it, and the assurance of the complete result. I learn by deriving an idea,
building it, inspecting how it behaves, and revising it when the evidence requires it.

These principles are the shared baseline. Language and project standards inherit
that baseline and may only tighten it. Develop each standard alongside the project,
adding rules as their purpose and trade-offs become clear through the work.

## Shared rules

### Layout and names

| Rule                 | Baseline                                              |
| -------------------- | ----------------------------------------------------- |
| Line length          | 100 columns for code, comments, and documentation     |
| Indentation          | 4 spaces, no tabs, subject to the fixed rules below   |
| Encoding and endings | UTF-8, LF, one final newline, no trailing whitespace  |
| Wrapped lists        | One item per line; trailing commas where allowed      |
| Imports              | One name per import line where the language allows it |

Use the language's formatter. The fixed exceptions are Go's tabs, Elixir's
2-space formatting, Makefile recipe tabs, Lisp's structural alignment, and
2-space nesting for YAML and Markdown lists. The 100-column limit still applies.

- Use descriptive whole-word names and the language's normal casing. No one-letter
  names or opaque abbreviations. Name files for their contents in an importable form.
- Document every public module, type, and function. Comments explain why; remove
  commented-out code. Keep the licence at the root, without per-file copyright lines.

### Types, errors, and state

- Type every parameter, return value, and field where the language supports it.
  Validate loosely typed external data at the boundary and keep internal values typed.
- No catch-all types or unchecked conversions that bypass the type system. Check
  arithmetic, bounds, indexing, and result state before using a value.
- No panics, aborts, or forced unwraps in shipping code. Handle failures or propagate
  them explicitly, preserving the failed operation and relevant input context.
- Name every variant of a closed state. A wildcard must not hide a new case. Use
  compiler exhaustiveness checks or check the declared state set with tests.

### Diagnostics and verification

- Enable every available rule and use strict compiler and type-checker settings.
  Warnings are errors; fix their causes.
- Exclude a rule only when it conflicts with a retained rule, the formatter, or this
  baseline, or concerns a library or platform the project does not use. Name the rule
  and reason in the configuration. No blanket suppressions over maintained code.
- Other exceptions require changing the rule at the level that defines it. State the
  exact scope and reason, and enforce that scope with a check.
- A check must succeed and apply its configuration without warnings. Unknown settings,
  ignored rules, and suppressed diagnostics do not establish compliance.
- Use one documented command for project checks. Ordinary tests use synthetic inputs
  without private data, network access, or a model. A regression check must detect the
  faulty behavior it targets.

### Function limits

Apply these limits wherever tooling can measure them. Refactor functions that exceed
them; language and project rules may lower the limits.

| Measure                            | Maximum |
| ---------------------------------- | ------- |
| Cyclomatic or cognitive complexity | 8       |
| Parameters                         | 5       |
| Statements                         | 30      |
| Branches                           | 8       |
| Return points                      | 3       |

### Tools and commits

- Keep executable projects' tools in their project environment. Pin versions, commit
  package-manager lock files, and keep duplicate tool versions consistent. The native
  package manager remains responsible for language dependencies.
- Scope build inputs so private material stays out of generated artifacts and tool
  stores. Review staged paths and contents before publishing.
- Use a short imperative commit subject, with a blank line before any explanatory
  body. Follow the project's Git or Jujutsu workflow. Commits carry no co-author or
  tool-generated attribution.

## Engineering principles

### Understand the problem before choosing the mechanism

Start with the behavior that is needed and the conditions in which it must hold.
Name the assumptions, inputs, units, operating limits, and consequences of failure.
Separate requirements from preferences and from claims that have not been checked.
A prototype answers a question; record which question it answered and what it left
open. Familiarity with a tool is not evidence that it fits the problem.

Work from first principles where understanding is missing. Read the specification,
derive the relevant relationships, inspect the generated code, and measure actual
behavior. Preserve useful failed experiments and their conclusions in the existing
research record so the same mistake need not be rediscovered.

### Make the contract explicit

An implementation should have a small, inspectable account of what it promises.
For substantial projects, use stable requirement identifiers such as `[REQ-*]` and
connect each requirement to its implementation and verification. State preconditions,
postconditions, invariants, and failure behavior at the boundary that owns them.
Record what is outside the supported scope without pretending it has been verified.

Choose architecture against those requirements. Explain viable alternatives and
the reasons for rejecting them. Use an RFD for decisions whose rationale needs to
outlive a particular implementation; keep routine changes in their commit history.
Neither a proposal nor an accepted design is evidence of completed implementation.

### Own the model, the data, and the execution

For perception and learned systems, the model is only one part of correctness.
Dataset provenance, annotation quality, preprocessing, splits, calibration, and
evaluation conditions belong in the account of the result. Track the assumptions
that connect model outputs to downstream decisions and inspect failure cases as
carefully as aggregate scores.

Carry that discipline into loading, storage, numerical representation, memory
ownership, scheduling, and interfaces. A model's evaluation does not establish
that its surrounding system is dependable. A claim about the complete system
needs evidence at the boundaries where those parts interact.

### Design for reasoning and isolation

Prefer explicit state and small interfaces. Make ownership, lifetimes, mutation,
and concurrency visible in the design. Use types and construction rules to prevent
invalid states where the language permits it; enforce the remaining invariants at
their boundaries. Keep project build graphs and dependencies independently usable.

Account for every supported state and outcome. Changes to that set must make
incomplete handling visible. Reject unsupported states explicitly.

Introduce an abstraction when it expresses a stable concept or removes a concrete
source of error. Keep mechanisms understandable enough to inspect and change.
Additional layers, shared frameworks, and services need a demonstrated purpose.
Simplicity is a constraint on the implementation, not permission to weaken a
requirement or conceal an unsupported case.

Consistent names, structure, and presentation make intent easier to review. Use
conventions that reduce the effort needed to understand the work, and automate
mechanical checks so review can focus on behavior and design.

### Account for resources and failure

Memory, stack space, time, queue capacity, I/O, and concurrency are design inputs.
State bounds where the requirements call for them and define what happens when a
bound is reached. Justify allocation and scheduling choices against the workload.
Measure performance with representative inputs and a stated environment before
accepting an optimization; retain the same correctness contract afterward.

Failures must remain visible. Validate untrusted inputs, preserve useful error
context, and handle a recoverable failure or return it through the interface.
Do not convert a failure into apparent success through silent catches, unchecked
conversions, forced unwraps, or ignored return values. A deliberate response to an
unrecoverable condition must be part of the system's specified behavior. Cleanup,
cancellation, and recovery are part of correctness and must preserve the failure
information needed to act.

### Build evidence alongside the implementation

Verification is part of the work that establishes a requirement. Exercise normal
behavior, boundaries, invalid inputs, resource exhaustion, and relevant concurrent
interactions. When fixing a defect, demonstrate that the regression check detects
the defect. Tests should be repeatable and ordinary test runs should not depend on
private datasets or access to outside services.

Use type checking, static analysis, sanitizers, coverage, property-based tests,
fuzzing, model checking, or proofs where they establish something the project needs.
Use strict compiler and analysis settings, and treat warnings as errors.
State the property each check supports and its assumptions. Coverage is a measure
of execution, not a complete correctness argument. A proof applies to its model
and obligations; tests establish behavior for the cases actually exercised.

Distinguish proposed, implemented, tested, and established claims. Record the
configuration and environment needed to reproduce important results. Revisit the
evidence when the implementation, configuration, or its assumptions change. Read the
diagnostics as well as the exit status. Describe remaining uncertainty directly;
an assurance or certification claim needs its own stated basis.

### Keep tools and documentation proportional to the work

Use native project tools and a small set of repeatable commands. Pin runtimes and
dependencies when executable work depends on their versions. A task runner can
make those commands convenient without becoming another build system. Verification
starts locally; remote CI is added only for an identified need.

A Markdown archive or a plain static website does not need a flake, Justfile, hook
suite, or generated test harness merely to hold content. Check the changed content
and its links. Add infrastructure when the work actually requires it.

Give each maintained document a clear purpose and one home. Update the existing
document instead of creating parallel summaries, inventories, or audit files that
will drift. Keep requirement text, design rationale, usage, and evidence connected
without repeating the same account in every repository.

### Preserve ownership, privacy, and maintainability

I apply these standards to work I maintain, with adoption scoped to the project
being changed. I respect upstream sources, generated files, and the project's
existing rules. A technical debt item names the affected behavior and the evidence or work
needed to resolve it; a suppressed diagnostic does not resolve the underlying issue.
Changes to an inherited requirement belong at the level that defines it.

I keep private project names, designs, inventories, and research records in their
private repositories. An ignored directory inside a public repository is not an
appropriate home for another project's private material. Review the actual staged
paths and content before publishing.

I keep changes small enough to inspect, preserve unrelated work, and connect each
commit to a concrete purpose. I review changes before publishing. Maintenance
includes removing obsolete files and dependencies when their purpose has ended.
