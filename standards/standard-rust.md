# Rust

## Style guide

- Use rustfmt with 4 spaces and 100-column code; the configured nightly formatter wraps comments at
  80 columns.
- Use `snake_case` for modules, functions, and variables, `UpperCamelCase` for types and variants,
  and uppercase constants. Document public contracts and errors; use `name.rs` beside `name/` for
  modules.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Match every variant of owned enums explicitly, including `Some`/`None` and `Ok`/`Err`. Do not use
  wildcard enum arms that conceal an added variant.
- No `unwrap`, `expect`, `panic!`, `unreachable!`, or unchecked indexing, including in tests.
  Propagate errors with `Result` and `?`; branch explicitly when absence is meaningful.
- Use checked arithmetic and fallible conversions. Keep ownership and borrowing explicit; bound
  allocations, queues, and concurrent work according to the requirements.
- Test error paths, boundary values, exhaustion, and cancellation. Compile-time checks must reject
  an unhandled added variant; tests must remain capable of failing.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

Language behavior: [exhaustive matches](https://doc.rust-lang.org/book/ch06-02-match.html).

## Validation status

Recorded checks (24 December 2026): rustfmt 1.10.0. The lint names are the ones Rust 1.99.1 and its
Clippy print (`rustc -W help` and `clippy-driver -W help`). The lint tables as a whole were not run
on a crate: the first repository to adopt them should expect a clash or two that this entry missed,
and adds each one to the list below with its reason. This record covers the earlier configuration;
validate the current settings when adopting them.

## Tooling and checks

- **Tools:** `cargo`; the toolchain is pinned in `rust-toolchain.toml`. `rustfmt` formats, Clippy
  lints, `cargo-nextest` runs tests, `cargo-deny` checks dependencies. `Cargo.lock` is committed.
- **Flake packages:** the pinned toolchain with `clippy` and `rustfmt`, `cargo-nextest`,
  `cargo-deny`.
- **Every lint is on:** each one the compiler leaves off by default, and all of Clippy's groups,
  `restriction` and `nursery` included. A lint leaves the list only under the exception policy
  below, and is named below with its reason.
- **Tests get no exemption.** Clippy can excuse `unwrap`, `expect`, `panic!` and indexing inside
  tests. Those settings stay off.
- **A crate that is not published** says `publish = false` in `Cargo.toml`.
- **Silencing a rule means:** `#[allow(...)]`, `#[expect(...)]`, `#![allow(...)]`, `unsafe`,
  `.unwrap()`, `.expect()`, `panic!`, `todo!`, `unimplemented!`, `unreachable!`, `dbg!`, an `as`
  conversion, indexing with `[]`, `_ =>` in a match over an enum. `#[expect]` with a reason passes
  every lint, so `just check` searches for these attributes and fails if it finds one.

`rustfmt.toml`:

```toml
max_width = 100
tab_spaces = 4
newline_style = "Unix"
comment_width = 80
wrap_comments = true
imports_granularity = "Item"
```

**`comment_width`, `wrap_comments` and `imports_granularity` are applied only by the nightly
formatter.** On a stable toolchain `rustfmt` prints "unstable features are only available in nightly
channel", ignores them and exits 0. So format with a pinned nightly `rustfmt` while still compiling
on the pinned stable toolchain, and treat that warning as a failure. A repository that formats with
stable must drop those three lines rather than leave them doing nothing.

`Cargo.toml`. In a workspace, put the tables under `[workspace.lints]` and write
`lints.workspace = true` in each member:

```toml
[lints.rust]
# The groups that hold lints which are off by default.
let_underscore = { level = "deny", priority = -1 }
rust_2018_compatibility = { level = "deny", priority = -1 }
rust_2018_idioms = { level = "deny", priority = -1 }
rust_2021_compatibility = { level = "deny", priority = -1 }
rust_2024_compatibility = { level = "deny", priority = -1 }
unused = { level = "deny", priority = -1 }

# Every other lint that is off by default.
ambiguous_negative_literals = "deny"
closure_returning_async_block = "deny"
dead_code_pub_in_binary = "deny"
deprecated_in_future = "deny"
deref_into_dyn_supertrait = "deny"
ffi_unwind_calls = "deny"
impl_trait_redundant_captures = "deny"
macro_use_extern_crate = "deny"
meta_variable_misuse = "deny"
missing_copy_implementations = "deny"
missing_debug_implementations = "deny"
missing_docs = "deny"
non_ascii_idents = "deny"
raw_borrows_via_references = "deny"
redundant_imports = "deny"
redundant_lifetimes = "deny"
single_use_lifetimes = "deny"
trivial_casts = "deny"
trivial_numeric_casts = "deny"
unit_bindings = "deny"
unnameable_types = "deny"
unstable_features = "deny"
unused_crate_dependencies = "deny"
unused_import_braces = "deny"
unused_lifetimes = "deny"
unused_qualifications = "deny"
unused_results = "deny"
variant_size_differences = "deny"

# Forbidden: no attribute further down can relax these.
non_camel_case_types = "forbid"
non_snake_case = "forbid"
non_upper_case_globals = "forbid"
unreachable_pub = "forbid"
unsafe_code = "forbid"

[lints.clippy]
all = { level = "deny", priority = -1 }
cargo = { level = "deny", priority = -1 }
nursery = { level = "deny", priority = -1 }
pedantic = { level = "deny", priority = -1 }
restriction = { level = "deny", priority = -1 }

# Forbidden: no attribute further down can relax these.
as_conversions = "forbid"
expect_used = "forbid"
indexing_slicing = "forbid"
min_ident_chars = "forbid"
panic = "forbid"
unwrap_used = "forbid"
upper_case_acronyms = "forbid"
wildcard_enum_match_arm = "forbid"

# Switched off: each asks for the opposite of the lint named beside it, which
# stays on.
implicit_return = "allow" # needless_return
missing_trait_methods = "allow" # partialeq_ne_impl
pattern_type_mismatch = "allow" # ref_patterns
question_mark_used = "allow" # question_mark
redundant_pub_crate = "allow" # unreachable_pub, the compiler's
semicolon_outside_block = "allow" # semicolon_inside_block
# `pub(crate)` is the form used.
pub_with_shorthand = "allow" # pub_without_shorthand
# `1_u32` is the form used.
separated_literal_suffix = "allow" # unseparated_literal_suffix
# `name.rs` beside the folder `name/` is the form used.
self_named_module_files = "allow" # mod_module_files
# Intel syntax is the form used.
inline_asm_x86_intel_syntax = "allow" # inline_asm_x86_att_syntax
# `host_endian_bytes` stays on, so the byte order is always named.
big_endian_bytes = "allow"
little_endian_bytes = "allow"

# Switched off: each works against another rule of this standard.
# The size limits ask for small helpers, and a helper is often called once.
single_call_fn = "allow"
# Sorting fields and variants by name changes the order in which values are
# dropped and compared.
arbitrary_source_item_ordering = "allow"
# These mark every public type as open to change. A match on one in another
# crate must then carry a catch-all arm, so a new variant no longer
# breaks the build where it is not handled. Nor can such a struct be built
# with a literal outside its crate.
exhaustive_enums = "allow"
exhaustive_structs = "allow"
# Bans all arithmetic on floating-point numbers.
float_arithmetic = "allow"
# Asks for `#[inline]` on every public function. Whether to inline is
# settled by measuring.
missing_inline_in_public_items = "allow"
# Objects to switching the whole `restriction` group on.
blanket_clippy_restriction_lints = "allow"
```

Nine of the compiler's off-by-default lints are left out. `linker_info` passes on the linker's own
remarks, which are not about the code. The other eight belong, as far as is known, to features of
the nightly compiler, which `unstable_features` bans: `deprecated_llvm_intrinsic`,
`implicit_provenance_casts`, `multiple_supertrait_upcastable`, `must_not_suspend`,
`non_exhaustive_omitted_patterns`, `resolving_to_items_shadowing_supertrait_items`,
`shadowing_supertrait_items` and `unqualified_local_imports`. The compiler says "the lint is
unstable" when given one it will not take. Add any of the eight that it accepts, and compare the
table with `rustc -W help` again after each change of toolchain.

`clippy.toml` holds the settings that make lints stricter:

```toml
# Function limits: complexity 8, parameters 5.
cognitive-complexity-threshold = 8
too-many-arguments-threshold = 5

# No short name is excused, and an acronym is written as a word.
allowed-idents-below-min-chars = []
upper-case-acronyms-aggressive = true

# Lints also judge the public interface and private items.
avoid-breaking-exported-api = false
check-private-items = true

# No wildcard import is excused, not even `use super::*` in tests.
warn-on-all-wildcard-imports = true
allow-mixed-uninlined-format-args = false

# Only a published crate is asked for the fields crates.io shows.
cargo-ignore-publish = true
```

Clippy measures the length of a function in lines, not statements, so the limit of 30 statements has
no setting here.

`justfile` lines:

```just
check:
    cargo fmt --check
    cargo clippy --all-targets --all-features --locked -- --deny warnings
    ! git grep -n -E '#!?\[(allow|expect)\(' -- '*.rs'
    RUSTDOCFLAGS="--deny warnings" cargo doc --no-deps --locked
    cargo deny check

fix:
    cargo fmt

test:
    cargo nextest run --all-features --locked
```
