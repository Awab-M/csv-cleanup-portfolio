# QA Case Study — CSV Cleanup and Read-Only Intake Validation

**Author:** Muhammad Awab  
**Project:** [csv-cleanup-portfolio](https://github.com/Awab-M/csv-cleanup-portfolio)  
**Evidence type:** Self-directed synthetic demonstration. No customer data, paid client claim, or testimonial is implied.

## Objective

Demonstrate how I test a small data-processing workflow beyond its happy path: preserve source data, apply only defined transformations, retain uncertain values for human review, and verify that the output and audit record agree.

## System under test

The repository contains:
- A deterministic CSV cleanup demonstration with a row-level provenance and change record.
- An independent semantic validator that checks the delivered output against the source.
- A read-only intake checker for one CSV or XLSX file, intended to identify scope and data-quality questions before a buyer order begins.

## Test coverage evidenced in the repository

| Area | Checks represented in automated tests |
|---|---|
| Output correctness | Golden-output comparison of every cell and row order; expected input/output counts and review flags |
| Duplicate handling | Exact duplicates and fully blank rows removed only under defined rules; near-duplicates retained and flagged |
| Data preservation | Leading-zero identifiers, internal note spacing, blank values and numeric zero remain distinct |
| Ambiguous data | Ambiguous or invalid dates remain unchanged; unknown categories are not guessed |
| Numeric boundaries | Unsupported numeric formats and precision are preserved; very long numeric values have an explicit limit |
| Input validation | Wrong headers, ragged rows, malformed CSV, non-UTF-8 input and row-count boundary |
| Encoding | UTF-8 BOM, Unicode text, quoted commas and embedded newlines round-trip |
| Determinism | Repeated rebuild produces identical outputs and does not alter the original input |
| Audit integrity | Source/output hashes, row provenance, cell-change receipts and review flags are checked |
| Adversarial validator checks | Validator rejects invented missing values, altered prices, dropped near-duplicates, missing review receipts and unlogged changes even when the output hash is recalculated |
| Intake safety | Read-only input inspection; scope limits; delimiter, encoding, blank/duplicate, date, leading-zero, formula-like and ambiguous-value flags; no cell values echoed in the report |

The repository README reports 21 automated tests for the cleanup demonstration and 16 for the intake check. The test source includes the cases above. This document is a coverage map, not a claim that a new test run was executed during this review.

## Example defect / risk observations

1. **Data loss through over-aggressive deduplication:** treating normalized matches as duplicates can erase legitimate records. Expected behaviour: retain uncertain near-matches and flag them for owner review.
2. **Identifier corruption:** converting an ID such as `0001` to `1` changes its meaning. Expected behaviour: preserve leading zeros where the field is an identifier.
3. **Invented values:** filling blanks with inferred values creates false data. Expected behaviour: preserve missing values and ask the data owner.
4. **Date ambiguity:** `11/04/2026` can represent different dates. Expected behaviour: do not guess the locale.
5. **Audit drift:** a cleaned file can look plausible while its provenance or change log is incomplete. Expected behaviour: independently reconcile hashes, row mappings and cell-level receipts.

## What is not claimed

- No client engagement or production deployment.
- No security, penetration, performance or load testing.
- No proof of native Excel desktop compatibility; the README states XLSX reading was tested with openpyxl.
- No proof that the test suite has been rerun in this session.

## How to review

Start with the [README](README.md), then inspect:
- [Cleanup tests](test_cleanup.py)
- [Read-only intake checker](intake/intake_check.py)
- [Sample intake report](intake/sample_intake_report.md)
- [Independent semantic validator](validate.py)

## Engagement fit

I can apply the same disciplined approach to a bounded manual QA cycle: agree the scope and acceptance criteria first, execute role- and journey-based scenarios, record reproducible defects with expected/actual results and evidence, and retest agreed fixes. Scope, rate, schedule and payment terms are confirmed before work begins.
