# Org

## Style guide

- Use Emacs Org indentation, 100-column prose, descriptive headings, and consistent property names.
  Keep tables aligned and source blocks tagged with their language.
- Keep citations and links beside the claims they support. Mark generated files clearly and edit
  their maintained sources.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Check links, citations, properties, and block boundaries. Validate each supported export backend
  and review its rendered result.
- Do not execute source blocks implicitly during a content check. When execution is required, make
  inputs and dependencies explicit and preserve failures.
- Check publication scope, private paths, and excluded headings before export. Missing content or
  failed execution must not become a successful export silently.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

No Org-specific formatter or export checks were recorded.

## Tooling and checks

Edit maintained `.org` sources in Emacs. For generated Org files, edit the source that produces
them. Structural indentation follows Org's headings, lists, and blocks; prose wraps at 100 columns.

Use Emacs Org mode to check heading structure and edit tables. Export with the project's chosen
backend, then inspect its diagnostics, links, citations, and rendered output. A content-only
notebook does not need a flake, task runner, or executable test harness.
