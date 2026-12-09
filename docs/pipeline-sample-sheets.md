# Sequencing Sample Sheets

`snakeGATK4_v2` reads its sequencing metadata from the tab-separated file
configured as `META` in `config.yaml`. Each row describes one FASTQ read pair.
If a biological sample was sequenced in multiple lanes or runs, use one row for
each read group and repeat the same `sample` value.

## Required format

The file must have a header and these columns, in any order:

| Column | Description |
| --- | --- |
| `sample` | Biological sample identifier. Rows with the same value are merged after alignment. |
| `prefix` | Unique identifier for this read group. It must occur only once in the file and is used in output filenames. |
| `sample_barcode` | Sample barcode used in the Picard read-group fields. |
| `flowcell_barcode` | Flow-cell identifier. |
| `lane` | Lane identifier, for example `L001`. |
| `pop` | Population or analysis group. Currently retained as metadata for downstream use. |
| `ploidy` | Number of chromosome copies passed to GATK. Keep the value consistent across all rows for a sample. |
| `fq1` | Path to the first read (`R1`) FASTQ. |
| `fq2` | Path to the second read (`R2`) FASTQ. |
| `flow_cell_type` | Optical duplicate pixel distance passed to Picard (`2500` for patterned flow cells or `100` for non-patterned data). |
| `pcr_indel_model` | GATK PCR indel model, usually `NONE` for PCR-free libraries or `CONSERVATIVE` otherwise. |

!!! Important
    Values are tab-separated. Do not use a comma-separated file, and do not add
    extra spaces before or after values. FASTQ paths are interpreted relative to
    the directory from which Snakemake is launched unless absolute paths are
    provided.

## Example

```text
sample	prefix	sample_barcode	flowcell_barcode	lane	pop	ploidy	fq1	fq2	flow_cell_type	pcr_indel_model
PLANT01	PLANT01_run1_L1	PLANT01	H7TYWDRXX	L001	PopulationA	2	data/fastq/PLANT01_run1_L1_R1_001.fastq.gz	data/fastq/PLANT01_run1_L1_R2_001.fastq.gz	2500	NONE
PLANT01	PLANT01_run1_L2	PLANT01	H7TYWDRXX	L002	PopulationA	2	data/fastq/PLANT01_run1_L2_R1_001.fastq.gz	data/fastq/PLANT01_run1_L2_R2_001.fastq.gz	2500	NONE
PLANT02	PLANT02_run1_L1	PLANT02	H7TYWDRXX	L001	PopulationA	4	data/fastq/PLANT02_run1_L1_R1_001.fastq.gz	data/fastq/PLANT02_run1_L1_R2_001.fastq.gz	2500	NONE
```

In this example, both `PLANT01` read groups are processed separately and then
combined under the same sample name.

## Before running the workflow

1. Set `META` in `config.yaml` to the sample-sheet path.
2. Check that every `prefix` is unique.
3. Check that paired `fq1` and `fq2` files exist and are the expected mate pair.
4. Confirm that `sample`, `ploidy`, and `pcr_indel_model` are consistent for
   every row belonging to the same biological sample.
5. Confirm `flow_cell_type` with the sequencing provider.
6. Use `NA` for metadata that is unavailable to downstream analyses, not an
   empty cell. The workflow still requires real values for fields it passes to
   Picard or GATK.
7. Run a dry run before submitting jobs:

```bash
snakemake --profile slurm --dry-run
```

## Common problems

- **The workflow skips or duplicates samples:** `prefix` is not unique.
- **Picard creates ambiguous read groups:** `flowcell_barcode`, `lane`, or
  `sample_barcode` is missing or incorrect.
- **A sample is called with the wrong ploidy:** rows sharing a `sample` value
  have inconsistent `ploidy` values.
- **Both columns point to R1:** verify the `fq2` paths; `fq1` and `fq2` must refer
  to different members of the read pair.
- **Input files cannot be found:** paths are incorrect relative to the
  Snakemake launch directory.
