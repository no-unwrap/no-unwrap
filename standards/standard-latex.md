# LaTeX

## Style guide

- Use latexindent with 4-space environment indentation and 100-column prose. Use descriptive labels
  with consistent prefixes for sections, figures, tables, and equations.
- Keep reusable macros small, cite claims at their point of use, and keep source order aligned with
  document structure.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Treat missing files, unresolved references and citations, and compilation errors as failed checks.
  Never hide them through diagnostic suppression or a success-only build wrapper.
- Validate every supported document variant and conditional branch, including generated tables and
  figures. No silent placeholder for required content.
- Keep generated outputs traceable to their inputs and tool versions. Review equations, units,
  labels, and figures in the rendered document.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Recorded checks (24 December 2026): latexindent 3.24.7, ChkTeX and latexmk. This record covers the
earlier configuration; validate the current settings when adopting them.

## Tooling and checks

- **Tools:** `latexmk` builds, `latexindent` formats, ChkTeX lints.
- **Flake packages:** a TeX Live set with `latexmk`, `latexindent` and `chktex`.
- **Layout:** prose wraps at 100 columns. Environments indent by 4 spaces.
- **Silencing a rule means:** `% chktex` comments that switch a warning off, `\nonstopmode` tricks
  that hide errors, an undefined reference or citation left in the build.
- **I review drawn figures visually.** Automated checks do not replace that review.

`latexindent.yaml`:

```yaml
defaultIndent: "    "
```

`justfile` lines (`main.tex` stands for the document):

```just
check:
    latexindent -l=latexindent.yaml -k main.tex
    chktex -q main.tex
    latexmk -pdf -interaction=nonstopmode -halt-on-error -Werror main.tex

fix:
    latexindent -l=latexindent.yaml -w -s main.tex
```

A repository with its own document engine uses that instead.
