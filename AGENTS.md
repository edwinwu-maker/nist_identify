# Repository Guidelines

## Project Structure & Module Organization

This repository currently stores reference material for a NIST wireless dataset. Keep dataset-related files under `data/nist/`:

- `data/nist/README.txt` contains the upstream dataset description.
- `data/nist/2_4ghz_bluetooth.csv` contains Bluetooth capture metadata.

There is no application source tree, test suite, or generated asset directory. Add new files only when they belong to the same dataset; create a clearly named sibling directory under `data/` for unrelated datasets.

## Build, Test, and Development Commands

No build system or runtime dependencies are configured. Use lightweight checks before submitting changes:

```bash
source ~/venv-3.10/bin/activate
python --version
find data -maxdepth 3 -type f | sort
file data/nist/*
wc -l data/nist/README.txt data/nist/2_4ghz_bluetooth.csv
sha256sum data/nist/*
```

Use the existing `~/venv-3.10` environment for all Python commands and dependency installation; do not create a repository-local virtual environment unless the project requirements change. The remaining commands review the layout, confirm file formats, count records, and help detect unintended content changes. Open CSV files with a parser or spreadsheet application when changing metadata; do not rely only on visual inspection.

## Data Style & Naming Conventions

Preserve upstream filenames, encodings, delimiters, units, and line endings unless a task explicitly requires conversion. Use lowercase directory names and descriptive snake_case filenames, following `2_4ghz_bluetooth.csv`. Do not reformat vendor-provided text or CSV files as incidental cleanup. Avoid committing temporary exports, editor backups, or derived binary data.

## Testing Guidelines

There is no automated test framework or coverage requirement. Validate that CSV headers and row widths remain consistent and that documentation is readable after every change. For moves or reorganizations, compare checksums before and after the operation. If executable code is introduced later, add its tests and document the exact test command here.

## Commit & Pull Request Guidelines

No repository Git history is available to infer an established convention. Use short, imperative commit subjects such as `Add NIST Bluetooth metadata` or `Organize NIST dataset files`. Keep each commit focused.

Pull requests should explain the data source, list affected paths, describe validation performed, and link any relevant NIST publication or issue. Call out intentional filename, encoding, schema, or checksum changes explicitly. Screenshots are unnecessary unless a rendered document or visualization changes.
