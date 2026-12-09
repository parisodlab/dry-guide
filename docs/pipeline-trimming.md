# Trimming

Trimming removes adapter sequence and low-quality bases before alignment. It is
not always required; decide from the read-quality report and the sequencing
library preparation.

The current implementation and Trimmomatic parameters live in
[`snakeGATK4_v2`](https://github.com/parisodlab/snakeGATK4_v2). Use that
repository rather than duplicating a long-lived copy of its rule logic here.

## Inputs

- Paired FASTQ files listed in the sample sheet
- Workflow configuration
- Adapter and trimming settings required by the repository
- Snakemake SLURM profile

## Test first

From the workflow root, inspect the proposed jobs:

```bash
mkdir -p logs
snakemake -s workflow/trim.rules \
  --profile slurm \
  --dry-run \
  2>&1 | tee logs/trim-dry-run.log
```

## Execute

After checking the dry run:

```bash
snakemake -s workflow/trim.rules \
  --profile slurm \
  2>&1 | tee logs/trim.log
```

Verify a subset of trimmed reads and the trimming report before proceeding to
[mapping](pipeline-mapping.md). Keep original FASTQ files unchanged.
