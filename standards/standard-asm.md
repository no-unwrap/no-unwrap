# asm (x86-64 and ARM64)

## Style guide

- Use Intel syntax for handwritten x86-64 and the target assembler's AArch64 syntax. Labels start in
  column 1; instructions indent 4 spaces, with one instruction per line.
- Keep code within 100 columns and comments within 80. Use descriptive routine and local-label
  names; document the ABI, argument and result registers, clobbers, stack layout, and alignment.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Account for every branch and dispatch-table entry, including invalid external selectors. The
  assembler does not prove exhaustiveness; check the finite dispatch set and test each path.
- Check status registers and system-call results before using outputs. Establish pointer ranges,
  overflow behavior, and alignment before loads, stores, or arithmetic-dependent addressing.
- Preserve callee-saved registers and stack discipline on every exit. Bound loops and stack usage;
  make ordering and atomicity assumptions explicit.
- Compare routines against a reference implementation and inspect disassembly. Sanitizers in a C
  harness do not instrument handwritten assembly, so test the assembly's memory boundaries directly.

Function limits, where applicable: complexity 8, parameters 5, statements 30, branches 8, return
points 3. Check limits in review when tooling cannot measure them.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated. No formatter is selected; `editorconfig-checker` holds the layout.

## Tooling and checks

- **Tools:** Clang's assembler for files that sit beside C (`.S`), NASM 3.02 for free-standing
  x86-64.
- **Syntax:** Intel syntax for x86-64 written by hand (`.intel_syntax noprefix` in a `.S` file).
  ARM64 has one syntax.
- **Layout:** labels start in column 1. Instructions are indented 4 spaces, with one space between
  the instruction and its operands. A comment explains a block, not each line, and stays within 80
  columns.
- **Every routine begins with its contract:** what each argument register holds, what it returns and
  where, which registers it changes, and what it needs of the stack. State the calling convention it
  follows (System V or Windows for x86-64; AAPCS64, or Apple's variant, for ARM64).
- **Warnings are errors:** `clang -c -Wall -Werror file.S`; `nasm -w+all -w+error`; GNU
  `as --fatal-warnings`.
- **Silencing a rule means:** a `-w-...` switch, an executable stack, a relocation in read-only code
  that the linker had to be told to allow.
- **Tests:** each routine is called from a C harness and compared with a plain C version over
  made-up inputs, with the sanitizers on in the harness.

`.editorconfig`:

```ini
root = true

[*.{S,s,asm}]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 100
```

Run `editorconfig-checker` before assembling or running the harness.
