# nf-core/eupathpopgen: Usage

## Introduction

This page explains how to prepare the inputs and run the pipeline. For an overview of what the pipeline does, see the [introduction](https://nf-co.re/eupathpopgen). For what it produces, see the [output documentation](https://nf-co.re/eupathpopgen/output). Every parameter is listed in the [parameter documentation](https://nf-co.re/eupathpopgen/parameters).

## Inputs overview

Required:

- Microhaplotype calls, in one of two forms (provide exactly one):
  - a [PMO file](#pmo-input), or
  - an [allele table](#allele-table-input)

Optional:

- [Population grouping](#population-grouping-optional), to generate estimates separately for each population group

> **Terminology note: “population”**
>
> In this pipeline, **population** means a group of samples for which estimates are calculated separately.
> Estimates are calculated within each group. The pipeline does not compare populations with each other.
> See [Population grouping (optional)](#population-grouping-optional) for how to set populations via `--population_assignment`, `--pmo_population_fields`, or `--population_label`.
> A population can represent any grouping level you care about, e.g. **country**, **health_facility**, **year**, or any combination.
> If you don’t set any population parameters, the pipeline treats all samples as a single group (labelled by `--population_label`, default `pop1`).

## PMO input

The simplest way to run this pipeline is with a [Portable Microhaplotype Object (PMO)](https://plasmogenepi.github.io/PMO_Docs/) JSON file (`.json`). This allows populations to be defined from metadata already in the PMO. Generate a PMO using [this documentation](https://plasmogenepi.github.io/PMO_Docs/).

For population grouping with PMO runs, see [Population grouping (optional)](#population-grouping-optional).

The extracted population lookup table is published under `pipeline_info/pmo/` when `--pmo_population_fields` is set. The extracted allele table is not published.

## Allele table Input

If you are not using a PMO, you will need to create an allele table file that includes your genomic data. It has to be a tab-separated file with 4 columns, and a header row as shown in the examples below.

```bash
--allele_table '[path to allele table file]'
```

The columns are defined below

| Column          | Description                                  |
| --------------- | -------------------------------------------- |
| `specimen_name` | Sample / specimen ID                         |
| `target_name`   | Target / amplicon ID                         |
| `seq`           | Allele sequence                              |
| `reads`         | Read count (needed for naive COI and Dcifer) |

A final allele table may look something like the one below.

```tsv title="allele_table.tsv"
specimen_name  target_name  seq reads
specimen_1  target1 TTATTTTTTTTGTCAATAGATAAATGATCAATATTTTCTATATTTAATCTATCAAGTATTTTTATATATCTATTATTTCTTTCTTCGATGGAT 93
specimen_1  target1 AATAAAGAAGAAGATAAATATGGAAAAAATGAAAAAAACGAAAAATATGACAAATATGACAAATATGAAAAATATGATAAATACAAAAAAGAT 708
specimen_1  target2 TCATTCTTTTTTTAACTAAAACTATTCATCTCAAAAATATAAGATATTTTATATGACGAATGCCATTGTATTTTTTGTTACGTAAAAC  236
specimen_2  target1 AATAAAGAAGAAGATAAATATGGAAAAAATGAAAAAAACGAAAAATATGACAAATATGACAAATATGAAAAATATGATAAATACAAAAAAGAT 733
specimen_3  target1 AATAAAGAAGAAGATAAATATGGAAAAAATGAAAAAAACGAAAAATATGACAAATATGACAAATATGAAAAATATGATAAATACAAAAAAGAT 650
```

For population grouping with allele table runs, see [Population grouping (optional)](#population-grouping-optional).

## Population grouping (optional)

These options are shared by PMO and allele-table runs. Use a lookup table, derive labels from PMO metadata, or omit both to treat all samples as a single group.

### Single population (`--population_label`)

If you do not set `--population_assignment` or `--pmo_population_fields`, all samples are analysed as one group labelled by `--population_label` (default: `pop1`).

```bash
--population_label '[label for this run]'
```

### Population assignment table (`--population_assignment`)

To calculate estimates separately for several populations, provide a population lookup table. The file contains two columns: `specimen_name` (matching the `specimen_name` values in the allele table) and `population` (the label used in outputs). For a PMO, those `specimen_name` values are library sample names.

```bash
--population_assignment '[path to population assignment file]'
```

#### Full population assignment file

A final population assignment file may look like this:

```tsv title="population_assignment.tsv"
specimen_name population
specimen_1  pop1
specimen_2  pop2
specimen_3  pop2
```

### Derive populations from PMO metadata (`--pmo_population_fields`)

When running with `--pmo`, you can build population labels from specimen metadata instead of supplying `--population_assignment`. Provide a comma-separated list of field names; values are joined with `--pmo_population_separator` (default: `_`) to make a population name for output tables.

```bash
--pmo_population_fields "collection_country,collection_date"
--pmo_population_separator "_"
```

If both `--population_assignment` and `--pmo_population_fields` are set, `--population_assignment` is used and `--pmo_population_fields` is ignored. `--pmo_population_fields` is also ignored for allele-table input.

Specimens in the allele table that are missing from the population lookup table are excluded from all estimates. They are listed in `unassigned_specimens.txt`, and the run logs a warning.

## Running the pipeline

With a PMO:

```bash
nextflow run nf-core/eupathpopgen \
  -profile docker \
  --pmo input.json \
  --outdir results
```

With an allele table:

```bash
nextflow run nf-core/eupathpopgen \
  -profile docker \
  --allele_table alleles.tsv \
  --outdir results
```

### Profiles

| Profile                                     | Purpose                                                                                                                                                              |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plasmodium`                                | Plasmodium-validated defaults (`--coi_method naive`, all relatedness/AF estimates on)                                                                                |
| `light`                                     | Naive COI and per-target summaries; skips allele frequencies, within-host relatedness, and between-host relatedness                                                  |
| `test`                                      | Allele table from test-datasets; naive COI and per-target summaries                                                                                                  |
| `test_pmo`                                  | Example PMO with `collection_country` population fields; naive COI and per-target summaries                                                                          |
| `test_full`                                 | Allele table and population lookup table; MOIRE COI, allele frequencies, within-host and between-host relatedness, and per-target summaries (reduced MOIRE sampling) |
| `docker` / `singularity` / `conda` / `wave` | Standard nf-core executors                                                                                                                                           |

Selecting one of `docker`, `singularity`, `conda`, and `wave` choose how Nextflow runs each tool. `-profile plasmodium` applies the estimate defaults that have been validated on _Plasmodium_ data, those values are already the pipeline defaults, so there is no need to include the `plasmodium` profile with this version of the pipeline.

`-profile light` runs naive COI and per-target summaries on your own input. It sets `--coi_method naive` and skips allele frequencies, within-host relatedness, and between-host relatedness, so the more resource heavy tools (MOIRE and Dcifer) are not run. A command-line flag overrides the profile: `--coi_method moire` or `--skip_allele_frequencies false` turns that estimate back on. Combine it with an executor, for example `-profile light,docker`.

`test`, `test_pmo`, and `test_full` are for checking that the pipeline is installed without needing to use your own data. They download a small public dataset, described under [Test data](#test-data). `test` starts from an allele table and `test_pmo` from a PMO; both run naive COI and per-target summaries. `test_full` also runs allele frequencies, within-host relatedness, and between-host relatedness, with reduced MOIRE sampling so the check stays short. Combine a test profile with an executor, for example `-profile test,docker`.

### Controlling estimates

**Skipping an estimate.** Each estimate runs unless its skip flag is set. Skipping every estimate is an error.

| Parameter                         | Skips                                        |
| --------------------------------- | -------------------------------------------- |
| `--skip_coi`                      | COI estimation                               |
| `--skip_allele_frequencies`       | Allele-frequency outputs (from MOIRE)        |
| `--skip_within_host_relatedness`  | Within-host relatedness outputs (from MOIRE) |
| `--skip_between_host_relatedness` | Between-host IBD outputs (from Dcifer)       |
| `--skip_per_target_summaries`     | Per-target allele-count and popgen summaries |

**COI method.** Every listed method is run. Allele frequencies and within-host relatedness use MOIRE when they are not skipped. Between-host relatedness uses Dcifer.

| Parameter               | Meaning                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `--coi_method`          | `naive`, `moire`, or a comma-separated list such as `naive,moire`. One method writes a `coi` column; several write `coi_<method>` |
| `--naive_coi_method`    | `integer_method` or `quantile_method` when `--coi_method` includes `naive`                                                        |
| `--naive_coi_threshold` | Integer index for `integer_method`, or a quantile in \[0, 1] for `quantile_method`                                                |

MOIRE is invoked **at most once**. It runs when `--coi_method` includes `moire` (and COI is not skipped) and/or allele frequencies / within-host relatedness are requested. Skipped MOIRE-backed estimates are not published even if produced as intermediates.

### Test data

`-profile test` / `test_pmo` / `test_full` use inputs from the [`eupathpopgen` branch of nf-core/test-datasets](https://github.com/nf-core/test-datasets/tree/eupathpopgen) (shared with plasmodiumdrugres).

### Software notes

All tools come from conda (bioconda / conda-forge) or matching Seqera community containers built per module for linux/amd64 and linux/arm64.

### Tool-specific parameters

Optional hidden parameters (see `--help --show_hidden`), including `--moire_*` and `--dcifer_*`, map to tool flags via `conf/tools.config`. Leave them unset to use each tool's defaults. Thread counts come from the process `cpus`, so set those through a custom config rather than a parameter.

## Outputs

See [output.md](output.md).
