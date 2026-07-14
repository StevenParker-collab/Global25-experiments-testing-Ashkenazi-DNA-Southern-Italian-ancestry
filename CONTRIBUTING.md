# Contributing

Contributions should improve reproducibility without silently changing the declared experiment design.

## Reporting an error

Open a GitHub issue and include:

- experiment number and filename;
- exact population label;
- whether the problem concerns an input coordinate, calculator output, screenshot or interpretation;
- the expected value and observed value;
- supporting source or screenshot.

## Submitting a correction

1. Create a branch.
2. Make the smallest necessary correction.
3. Re-run every experiment affected by the change.
4. Add or replace the corresponding raw output and figure.
5. Update `RESULTS.md` and `CHANGELOG.md`.
6. Regenerate `SHA256SUMS`.
7. Run `python scripts/validate_repository.py`.
8. Open a pull request explaining the reason for the change.

Do not replace exact named sources with synthetic composites.
