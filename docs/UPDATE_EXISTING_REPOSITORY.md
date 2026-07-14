# Add This Update to an Existing Git Repository

The safest method is to overlay the updated package onto a new branch of your existing local clone. Do not replace the existing repository folder itself, and do not copy over or delete its `.git` directory.

## 1. Extract the update beside the repository

Download and extract the updated ZIP to a separate folder. Confirm that the extracted folder directly contains `README.md`, `experiments/`, `results/`, `scripts/`, and `article/`.

Your folders should look conceptually like this:

```text
parent-folder/
  your-existing-repository/       <- contains .git
  updated-package/                 <- extracted update
```

## 2. Protect any unfinished work

Open a terminal in the existing repository and run:

```bash
git status --short
```

If this prints changes you still need, commit them on their current branch or otherwise save them before continuing. The update intentionally replaces the full article and several Experiment 1 files.

## 3. Update the current base branch

Use the actual name of your default branch if it is not `main`:

```bash
git switch main
git pull --ff-only
git switch -c update/expanded-experiment-1
```

`--ff-only` prevents Git from silently creating a merge commit during the pull.

## 4. Copy the package contents into the existing clone

From inside the existing repository, use one of these methods.

### macOS or Linux with rsync

Replace the example source path with the real extracted package path. The trailing slash is important.

```bash
rsync -av --exclude='.git/' /absolute/path/to/updated-package/ ./
```

Do not add `--delete`. Files in your repository that are unrelated to this package should remain untouched.

### Finder or File Explorer

Open the extracted update and select everything inside it, not the enclosing folder. Copy those contents into the root of the existing repository and allow matching package files to be replaced. Confirm afterward that the existing `.git` directory is still present.

## 5. Remove the three superseded Experiment 1 artifacts

An overlay copy cannot remove old files. Run this in the existing repository:

```bash
git rm --ignore-unmatch \
  results/raw/01_controlled_prehistoric_results.csv \
  results/context/01_article_screenshot_13_southern_italians.csv \
  figures/article_context/controlled_prehistoric_13_southern_italians.png
```

Their replacements are the 196-row TSV, the fourteen-row Reddit transcription, the pooled matched-result context file, and the locally preserved Reddit screenshot.

## 6. Inspect the update before committing

```bash
git status --short
git diff --stat
git diff -- MANIFEST.csv README.md RESULTS.md METHODS.md DATA_PROVENANCE.md
```

Confirm especially that:

- `experiments/01_NATUFIAN_PREHISTORIC_CONTROLLED_PANEL.txt` now has 196 targets;
- `results/raw/01_controlled_prehistoric_expanded_results.tsv` exists;
- the complete article under `article/` was replaced;
- your unrelated repository files were not removed.

## 7. Validate

```bash
python3 scripts/derive_natufian_math.py --check
python3 scripts/summarize_experiment_07.py --check
python3 scripts/validate_repository.py
```

The final command should print `Validation passed.`

## 8. Commit and push the update branch

```bash
git add -A
git commit -m "Expand controlled Natufian comparison and revise article"
git push -u origin update/expanded-experiment-1
```

Open a pull request on GitHub, review the rendered tables and article source, and merge the branch when satisfied. If you work alone and intentionally commit directly to `main`, you can omit the branch and pull-request steps, but the review branch is safer.

## 9. Create the release

After merging, tag the repository as `v1.2.0` and describe the update as the expanded 196-target Experiment 1 reproduction, complete Gutenberg article revision, contextual Reddit transcription, pooled matched result, and reproducible regional range tables.

## Files that deserve manual review

- `article/ashkenazi-dna-southern-italy-or-northern-europe.wordpress.html`
- `experiments/01_NATUFIAN_PREHISTORIC_CONTROLLED_PANEL.txt`
- `results/raw/01_controlled_prehistoric_expanded_results.tsv`
- `results/derived/01_natufian_regional_summary.csv`
- `results/derived/01_natufian_method_comparison.csv`
- `NATUFIAN_RANGE_ANALYSIS.md`
- `DATA_PROVENANCE.md`
- `SHA256SUMS`
