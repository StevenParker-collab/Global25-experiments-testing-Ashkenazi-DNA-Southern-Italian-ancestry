# GitHub Repository Setup Instructions

These instructions create a new repository. If the repository already exists, use `UPDATE_EXISTING_REPOSITORY.md` instead; it preserves the existing `.git` history and applies the expanded Experiment 1 update on a branch.

## Recommended repository name

`ashkenazi-southern-italy-g25-reproduction`

## Recommended description

Reproducible Global25 experiments testing Ashkenazi, Italki, Southern Italian, Aegean and Northern/Eastern European source models.

## Create the repository in the GitHub website

1. Sign in to GitHub.
2. Select the plus sign in the upper-right corner.
3. Select **New repository**.
4. Enter the recommended repository name above.
5. Add the recommended description.
6. Select **Public** so readers of the article can open the files.
7. Do not select “Add a README file.” The package already contains one.
8. Do not add a `.gitignore` or license through GitHub. The package already contains a `.gitignore` and a licensing note.
9. Select **Create repository**.

## Upload the package contents in a web browser

1. Open the ZIP file on your computer.
2. Extract it before uploading. Do not upload only the ZIP if you want GitHub to display the folders and README.
3. Open the extracted repository folder in Finder.
5. Open the new empty repository page on GitHub.
6. Select **Add file**, then **Upload files**.
7. Select every file and folder inside the extracted repository folder. Do not select only the enclosing folder and do not upload only the ZIP.
8. Drag the selected contents into GitHub’s upload area.
9. Wait until GitHub lists the files and nested folders.
10. In the commit-message box enter: `Initial reproducibility package`
11. Select **Commit changes**.

GitHub’s web uploader preserves nested folders when folders are dragged into a supported browser. If the browser flattens or rejects the folders, use GitHub Desktop instead.

## GitHub Desktop method

1. Install and open GitHub Desktop.
2. Select **File → Add local repository**.
3. Select the extracted repository folder.
4. If GitHub Desktop reports that the folder is not yet a Git repository, select **create a repository** for that folder.
5. Confirm the repository name.
6. Commit all files with the message `Initial reproducibility package`.
7. Select **Publish repository**.
8. Clear “Keep this code private.”
9. Publish the repository.

## Required edits after upload

1. Open `CITATION.cff` in GitHub.
2. Select the pencil icon.
3. Replace `REPLACE_WITH_USERNAME` with your GitHub username.
4. Commit the edit with the message `Add final repository URL`.
5. Confirm that GitHub displays a “Cite this repository” option on the repository page.

## Add repository topics

Select the gear icon beside “About” and add:

- `ashkenazi-jews`
- `italki-jews`
- `southern-italy`
- `global25`
- `population-genetics`
- `reproducible-research`

## Create the complete release

1. Open the repository’s **Releases** section.
2. Select **Draft a new release**.
3. Create the tag `v1.2.0`.
4. Set the title to `Expanded Experiment 1 and complete article revision`.
5. State that all seven declared experiments are included, Experiment 1 now contains the complete 196-target controlled panel, and the release includes the full raw TSV, regional summaries, contextual Reddit transcription, pooled matched result, checksums, and complete WordPress article source.
6. Attach the final repository ZIP if desired.
7. Publish the release.

## Verify the public repository

Confirm that:

- `README.md` renders on the front page;
- the seven files appear under `experiments/`;
- the expanded Experiment 1 TSV and current Experiment 2–7 CSV outputs appear under `results/raw/`;
- screenshots open under `figures/`;
- `CITATION.cff` contains the correct repository URL;
- `MANIFEST.csv` shows the correct status for every experiment;
- `SHA256SUMS` is present;
- the ZIP was extracted before the repository upload.

## Official GitHub help

- Creating a repository: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository
- Uploading files and folders: https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- Publishing with GitHub Desktop: https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-an-existing-project-to-github-using-github-desktop
