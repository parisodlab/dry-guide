# Running Snakemake on IBU

Snakemake coordinates pipeline execution and can submit individual rules to
SLURM. Install Snakemake in a project or workflow environment and keep the
version in that environment's specification.

## Before running

1. Work from the workflow directory.
2. Activate the workflow's Conda environment.
3. Confirm that the sample sheet and configuration files are complete.
4. Ensure the SLURM profile supplied by the repository is present.
5. Create any log directory expected by the profile or command.
6. Run a dry run before submitting jobs.

See [Conda on IBU](ibu-conda.md) for environment management and
[IBU access](ibu-intro.md) for interactive and batch-job basics.

## Dry run

A dry run checks workflow syntax, inputs, and the planned job graph without
executing rules:

```bash
snakemake --snakefile Snakefile --profile slurm --dry-run
```

If the repository uses a different entry point, replace `Snakefile` with the
documented workflow file.

## Execute on IBU

Use the repository's profile:

```bash
mkdir -p logs
snakemake --snakefile Snakefile \
  --profile slurm \
  2>&1 | tee logs/snakemake.log
```

Run the command from `screen` or `tmux` only when needed for the coordinator
process. The profile should submit computational work through SLURM; do not run
workflow rules directly on a login node.

## Troubleshooting

### Re-run after a failure

Fix the reported cause, then run the same command again. Completed outputs are
reused by Snakemake.

### Inspect a rule

Use the dry-run output to identify the failing rule and check:

- whether every input path exists;
- whether the sample identifiers in the sample sheet match configuration;
- whether the rule's environment is available;
- whether the SLURM log records insufficient memory or time; and
- whether a partially written output must be removed before retrying.

### Unlock a workflow

Only after confirming that no Snakemake process from the workflow is still
running:

```bash
snakemake --snakefile Snakefile --unlock
```

Do not unlock an active workflow because doing so permits concurrent processes
to modify the same outputs.
