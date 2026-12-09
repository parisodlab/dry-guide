# snakeGATK Sequencing Workflow

The Parisod Lab uses [`snakeGATK4_v2`](https://github.com/parisodlab/snakeGATK4_v2)
for its DNA sequencing workflow. The repository is the authoritative source for
current rules, dependencies, and configuration fields.

## Workflow stages

1. Prepare raw reads, metadata, and a [sequencing sample sheet](pipeline-sample-sheets.md).
2. Review read quality.
3. [Trim reads](pipeline-trimming.md) when the data requires it.
4. [Map reads](pipeline-mapping.md) to the reference genome.
5. Run variant calling and project-specific downstream analyses using the
   configuration documented in the workflow repository.

## Before starting

- Clone or update the workflow repository.
- Read its current README and release or commit history.
- Create the documented Conda environment.
- Populate the sample sheet and check every FASTQ path.
- Set the reference genome, scaffold file, and other project values in the
  workflow configuration.
- Run a [Snakemake dry run](ibu-snakemake.md).

## Reproducibility

For each production run, retain:

- the workflow repository commit;
- the configuration and sample-sheet versions;
- software environment specifications;
- the exact Snakemake command; and
- logs and benchmark summaries needed to interpret the run.

Do not copy commands from old projects without checking them against the current
repository. Paths, rule names, profiles, and parameters are expected to change
between workflow versions.
