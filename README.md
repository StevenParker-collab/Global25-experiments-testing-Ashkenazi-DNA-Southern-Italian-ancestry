# Ashkenazi DNA: Southern Italy or Northern Europe?

This repository contains seven reproducible Global25 experiments testing whether later Northern/Eastern European ancestry creates an apparent Ashkenazi affinity to Southern Italy, or instead shifts Ashkenazi populations away from an older Italki and Greco-Roman central Mediterranean position.

The July 14 update replaces the restricted Experiment 1 comparison with the complete declared individual cohorts and preserves the full 196-row calculator output. It also replaces the complete Gutenberg article, records the separate pooled Ashkenazi matched run, and derives clean regional range tables from the row-level data.

## What changed in Experiment 1

Every target is modeled against the same seven explicit ancient sources. The expanded target block contains:

| Target set | Rows | Coordinate level |
|---|---:|---|
| Italki Jews plus ten regional Ashkenazi populations | 11 | Population averages |
| Calabria | 8 | All individuals under the declared label |
| Eastern Sicily | 3 | All individuals under the declared label |
| Western Sicily | 3 | All individuals under the declared label |
| Campania | 26 | All individuals under the declared label |
| Malta | 8 | All individuals under the declared label |
| Crete | 111 | All individuals under the four declared Cretan labels |
| Dodecanese, Rhodes, and Kos | 26 | All individuals under the three declared labels |
| **Total** | **196** | Mixed only as documented |

The pooled Ashkenazi target was run separately with the same seven-source file. It is stored under `results/context/` and is not falsely counted among the 196 raw rows.

## Main Experiment 1 findings

| Comparison set | n | Mean Natufian | Observed range |
|---|---:|---:|---:|
| Reddit screenshot: selected Calabria and Sicily | 14 | 7.04% | 4.6%–9.8% |
| Controlled rerun: identical fourteen targets | 14 | 8.39% | 6.2%–12.2% |
| Southern Italy: Campania, Calabria, and Sicily | 40 | 7.57% | 2.4%–12.2% |
| Malta | 8 | 9.30% | 4.0%–16.4% |
| Crete | 111 | 7.24% | 0.0%–13.4% |
| Dodecanese, Rhodes, and Kos | 26 | 7.72% | 0.4%–12.0% |
| Ten regional Ashkenazi averages | 10 | 13.24% | 11.4%–15.0% |
| Pooled Ashkenazi Jews | pooled n=1209 | 12.8% | Pooled result |
| Italki Jews | pooled n=9 | 16.2% | Pooled result |

The same fourteen Calabrian and Sicilian targets average 7.04% in the Reddit screenshot but 8.39% in the controlled replication: twelve rise, two remain unchanged, and none falls. This is evidence that the hidden source construction and unequal panels materially affected the displayed coefficients. It is not evidence that individual rows were secretly removed from the three labels shown in the screenshot.

The complete Southern Italian set spans 2.4%–12.2%, a 9.8-point internal range. That is 2.45 times the 4.0-point gap from the Southern Italian high end to Italki Jews. These are descriptive, source-panel-dependent Global25 outputs, not confidence intervals, formal significance tests, or literal historical ancestry percentages.

## Repository map

```text
experiments/       Exact paste-ready source and target coordinates
results/raw/       Canonical calculator exports
results/context/   Reddit transcription and separate pooled matched result
results/derived/   Reproducible regional, method-comparison, and arithmetic tables
figures/           Experiment screenshots and article-context images
scripts/           Derivation and repository validation
article/           Complete WordPress Gutenberg article
docs/              Existing-repository update, GitHub, and WordPress instructions
MANIFEST.csv       Experiment-to-input/result/figure map
SHA256SUMS         File-integrity hashes
```

## Reproduce Experiment 1

1. Open `experiments/01_NATUFIAN_PREHISTORIC_CONTROLLED_PANEL.txt`.
2. Paste the seven coordinate rows under `SOURCES` into the Source box.
3. Paste the 196 coordinate rows under `TARGETS` into the Target box.
4. Use Cycles 0.25X, Add distance column No, Print zeroes No, Fast mode No, Aggregate Yes.
5. Export the full table as TSV without renaming targets.
6. Compare it with `results/raw/01_controlled_prehistoric_expanded_results.tsv`.

For a readable publication summary, use `results/derived/01_natufian_regional_summary.csv`. Do not use the calculator's final all-target `Average` row as a population-weighted regional estimate.

## Validate the repository

Run:

```bash
python3 scripts/derive_natufian_math.py --check
python3 scripts/summarize_experiment_07.py --check
python3 scripts/validate_repository.py
```

The validator checks the seven experiment files, 25-dimensional coordinates, mixture totals, exact 196-row Experiment 1 input/output alignment, derived tables, manifest paths, and SHA-256 hashes.

## Install this update into an existing repository

Follow `docs/UPDATE_EXISTING_REPOSITORY.md`. The update is an overlay: copy the contents of this package into the root of the existing clone while preserving its `.git` directory, inspect `git diff`, validate, commit on a branch, and push.

## Article

`article/ashkenazi-dna-southern-italy-or-northern-europe.wordpress.html` is the entire revised article, not an insertion fragment. Paste it into the WordPress Code editor so Gutenberg recognizes its block comments.

## Provenance and interpretation

See `DATA_PROVENANCE.md`, `METHODS.md`, and `LICENSE_NOTE.md`. The repository distinguishes population averages from individual coordinates, raw calculator output from contextual transcriptions, and descriptive Global25 coefficients from formal population-genetic inference.

Related project: https://ashkenaziresearch.org/
