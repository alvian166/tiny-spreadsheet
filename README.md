# Tiny Spreadsheet

A spreadsheet formula evaluator for the make.fun SPEC v1 subset, small enough to fit the bounty cap: the whole repository is under 8,192 bytes.

## What it does

`main.ts` reads every workbook in `/input/<id>/workbook.txt`, evaluates each formula cell, and writes `/output/<id>/values.txt` in the required answer format.

## How it works

- One sticky-regex tokenizer and a precedence-climbing parser build tuple ASTs.
- The evaluator implements the SPEC's coercions (text, booleans, blanks, percents), its error values and first-error propagation, case-folded text comparison, and the Excel serial-date functions.
- Circular references are caught by in-progress marking during evaluation; every cell on a cycle reports #CIRC!.

## Verification

Against the kit's own sheet.mjs oracle, all 10 practice workbooks match exactly, cell for cell, plus adversarial suites for cycles, lookups, dates and coercions.
