# Submitting Sequence Data to ENA

Submit raw sequencing data and complete metadata promptly to the European
Nucleotide Archive (ENA) or the agreed project repository. Coordinate with the
lab data manager before creating a study because an existing project or study
may already be appropriate.

## Before submission

Collect:

- project and study information;
- a stable, unique identifier for every biological sample;
- collection, taxonomy, tissue, preservation, and experimental metadata;
- library and sequencing metadata;
- final compressed FASTQ names; and
- MD5 checksums for every submitted file.

Use the ENA checklist that matches the organism and study. Do not copy values
from an older spreadsheet without checking current permitted values.

## Lab workflow

1. Check whether the project already has a study or BioProject accession.
2. Register the study using the
   [ENA Webin portal](https://www.ebi.ac.uk/ena/submit/webin/).
3. Register samples with the appropriate ENA checklist.
4. Upload read files using ENA's current Webin-CLI or Aspera/FTP instructions.
5. Register experiments and runs, linking each library to the correct sample.
6. Verify file names and MD5 checksums in the submission.
7. Record study, sample, experiment, run, and submission accessions in the
   project's metadata table.
8. Set and document any required release or embargo date.

Account credentials must not be stored in this guide, project code, shell
history, or Git repositories. Ask the lab administrator for the designated
submission account and approved credential-handling method.

## Naming and checksums

- Use one biological sample identifier consistently across collection metadata,
  sequencing metadata, sample sheets, and publications.
- Use distinct library and run identifiers when one sample is sequenced multiple
  times.
- Keep FASTQ filenames unique and unchanged after checksum calculation.
- Generate checksums only after file transfer is complete:

```bash
md5sum path/to/*.fastq.gz > md5sums.txt
md5sum --check md5sums.txt
```

If a file must be replaced, recalculate its checksum and update the submission
before releasing the study.

## Minimum metadata to retain locally

| Field | Example |
| --- | --- |
| `sample_id` | `BL001` |
| `study_id` | ENA study or project accession |
| `species` | `Biscutella laevigata` |
| `collection_date` | `2024-07-15` |
| `collection_location` | location and coordinates in the required format |
| `tissue` | `leaf` |
| `library_id` | `BL001_LIB02` |
| `instrument_model` | current ENA permitted value |
| `fq1` | R1 FASTQ filename |
| `fq2` | R2 FASTQ filename |
| `fq1_md5` | MD5 for R1 |
| `fq2_md5` | MD5 for R2 |
| `sample_accession` | ENA sample accession after registration |
| `run_accession` | ENA run accession after submission |

Add organism- and experiment-specific fields required by the selected ENA
checklist. Follow the latest
[ENA submission documentation](https://ena-docs.readthedocs.io/en/latest/submit/general-guide.html)
if portal wording or upload methods differ from this guide.
