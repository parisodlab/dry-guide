# Computational Best Practices

These rules make analyses easier to reproduce, review, and hand over. They
apply unless a project has a documented reason to do something differently.

## Project organization

Every active project should have a clear owner, a `README`, and a structure that
separates raw data, code, configuration, and generated output. A minimal layout
is:

```text
project/
├── README.md
├── data/
│   ├── raw/
│   └── metadata/
├── workflow/
├── config/
├── results/
└── reports/
```

- Keep raw data unchanged and read-only.
- Write code that reconstructs derived data instead of editing outputs manually.
- Document input locations, required software, commands, and expected outputs in
  the project `README`.
- Add a short README to important output directories so another person can
  identify how the files were produced.
- Remove obsolete intermediate files after preserving the inputs, code, and
  final results needed to reproduce the analysis.

## Naming

- Do not use spaces in file or directory names.
- Use stable, descriptive names: `sample_id`, `population`, `collection_date`.
- Prefer ISO dates (`YYYY-MM-DD` or `YYYYMMDD`).
- Use extensions that match the file contents.
- Never use names such as `final_final2.tsv`; version code and configuration with
  Git instead.

## Data tables

Use plain-text tables where practical. Keep data rectangular and consistent:

- each variable has one column;
- each observation has one row;
- each value has one cell;
- missing values are represented consistently, usually as `NA`;
- column names contain no spaces; and
- data values do not contain formatting or calculations.

Use `.csv` or `.tsv` for exchange and analysis. Spreadsheets are suitable for data
entry, but should be exported to a stable text format before analysis. Opening
and re-saving a text table in spreadsheet software can silently change sample
identifiers, dates, and numeric values.

## Reproducibility

- Store scripts and small configuration files in the
  [ParisodLab GitHub organization](https://github.com/parisodlab).
- Commit meaningful changes rather than waiting until a project is complete.
- Record environment dependencies in a lock file or environment specification.
- Record the workflow repository and commit used for publication analyses.
- Keep the exact commands or workflow configuration used to generate important
  results.
- Generate figures and tables from scripts rather than editing them by hand.

Before handing over a project, confirm that a new user can follow the README
from a clean checkout to the final results.

## IBU

Run analysis in `/data/projects/<project>/<user_id>` or the assigned user
workspace, not in the home directory. Do not use BigData as a compute filesystem.

Keep temporary Snakemake working files in IBU scratch storage. Scratch is not a
backup: permanent inputs and outputs belong on the lab's designated storage
according to the [data organization guide](data-organization.md).

Request resources deliberately:

- start with a dry run and test data;
- use the smallest useful test job;
- record the cores, memory, and runtime needed;
- avoid loading modules and activating Conda environments at the same time; and
- monitor jobs with SLURM rather than running heavy commands on a login node.

## R and Python

Use explicit namespaces for R functions when it improves clarity, for example
`dplyr::filter()` instead of relying on the current package load order. Manage
project dependencies with `renv` and keep generated `renv` files under version
control as appropriate.

For Python, use a project-specific environment and record direct dependencies.
Keep analysis code in scripts or notebooks that can be run from the top of the
project, and move reusable functions into modules rather than copying them
between notebooks.

## Before archiving

- [ ] Raw inputs are complete, checksummed where appropriate, and stored on BigData.
- [ ] Metadata and sample identifiers match the submitted sequencing data.
- [ ] The project README describes the current workflow and storage locations.
- [ ] Code and configuration are committed to GitHub.
- [ ] Final results are copied to their permanent location.
- [ ] Temporary and duplicate files have been removed.
- [ ] A repository or archive release identifies the version used for outputs.
