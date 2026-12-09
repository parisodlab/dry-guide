![Parisod Lab](img/welcome.png)

# Parisod Lab Dry Guide

The Dry Guide is the entry point for computational work in the Parisod Lab. It
documents the lab's shared practices and the infrastructure and workflows
currently used for reproducible analysis.

## Start here

1. Read the [computational best practices](best_practices.md).
2. Review the [data organization rules](data-organization.md).
3. Follow [IBU access and setup](ibu-intro.md) if you need cluster access.
4. Use the relevant [sequencing workflow](pipeline-overview.md) and keep its
   commands, software, and parameters in version control.

## Common tasks

| I want to... | Start with |
| --- | --- |
| Organize a project or prepare data for backup | [Data organization](data-organization.md) |
| Connect to IBU or submit a job | [IBU](ibu-intro.md) |
| Create a reproducible software environment | [Conda](ibu-conda.md) |
| Run a Snakemake workflow on IBU | [Snakemake on IBU](ibu-snakemake.md) |
| Prepare sequencing metadata | [Sequencing sample sheets](pipeline-sample-sheets.md) |
| Use Git and GitHub for lab work | [Source control](github.md) |
| Submit raw sequencing data | [ENA submission](ena.md) |

## Scope

This guide records lab-specific decisions and links to authoritative
documentation for software details. When a workflow repository and this guide
disagree, check the repository's current `README` and configuration, then update
the guide.

Additional coding material is maintained in the
[Parisod Lab code club](https://github.com/parisodlab/code_club). The public
lab site is available at the
[University of Fribourg](https://www.unifr.ch/bio/en/research/genetics/parisod-group.html).
