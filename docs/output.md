# nf-core/eupathpopgen: Output

## Introduction

The pipeline writes per-population estimate tables under `--outdir`. Each published estimate table starts with a `population` column. Single-population runs use `--population_label` (default `pop1`).

You get:

- COI tables under `coi/` (summary, sample counts, and MOIRE effective COI when that method is requested)
- Allele frequencies in `allele_freq_summary.tsv` (from MOIRE)
- Within-host relatedness and between-host IBD under `relatedness/` (MOIRE and Dcifer)
- Per-target allele counts and popgen summaries in `per_target_summary.tsv`
- Tool tables that are not the processed summaries under `raw_outputs/`

## Output layout

```
outdir/
├── coi/
│   ├── coi_summary.tsv
│   ├── sample_count_per_coi.tsv
│   └── effective_coi_summary.tsv
├── allele_freq_summary.tsv
├── per_target_summary.tsv
├── raw_outputs/
│   ├── moire_coi_summary.tsv
│   ├── convergence_summary.tsv
│   └── he_summary.tsv
├── relatedness/
│   ├── within_host_summary.tsv
│   └── between_host_summary.tsv
├── unassigned_specimens.txt
├── multiqc/
└── pipeline_info/
    └── pmo/
```

## Estimate tables

| File                                   | Contents                                                                                                                                                                                                                                                                                             | One row per                                                      |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `coi/coi_summary.tsv`                  | COI estimates. One method: `population`, `specimen_name`, `coi`. Several methods (for example `naive,moire`): wide `coi_<method>` columns such as `coi_naive` and `coi_moire`. For MOIRE, `coi` is the posterior mean. Omitted with `--skip_coi`.                                                    | Sample, within each `population`                                 |
| `coi/sample_count_per_coi.tsv`         | Sample counts at each COI, kept long and distinguished by `coi_method`. MOIRE COI is rounded to the nearest integer. Omitted with `--skip_coi`.                                                                                                                                                      | COI method × COI value, within each `population`                 |
| `coi/effective_coi_summary.tsv`        | MOIRE effective COI. Published only when `--coi_method` includes `moire` and COI is not skipped.                                                                                                                                                                                                     | Sample (`specimen_name`), within each `population`               |
| `allele_freq_summary.tsv`              | Allele frequencies from MOIRE. Columns start `population`, `target_name`, `seq`, `freq`, then confidence intervals. Omitted with `--skip_allele_frequencies`.                                                                                                                                        | Target × allele (`target_name`, `seq`), within each `population` |
| `relatedness/within_host_summary.tsv`  | Within-host relatedness from MOIRE. Omitted with `--skip_within_host_relatedness`.                                                                                                                                                                                                                   | Sample, within each `population`                                 |
| `relatedness/between_host_summary.tsv` | Between-host IBD from Dcifer (`specimen_name_a`, `specimen_name_b`). Omitted with `--skip_between_host_relatedness`.                                                                                                                                                                                 | Sample pair, within each `population`                            |
| `per_target_summary.tsv`               | Allele-count and popgen columns merged on `target_name`. When MOIRE runs, also includes `he` (posterior mean expected heterozygosity). Omitted with `--skip_per_target_summaries`.                                                                                                                   | Target (`target_name`), within each `population`                 |
| `raw_outputs/moire_coi_summary.tsv`    | Full MOIRE COI posterior. Published only when `--coi_method` includes `moire`, not when MOIRE ran only for allele frequencies or within-host relatedness. Naive COI is not copied here; it matches `coi/coi_summary.tsv`.                                                                            | Sample, within each `population`                                 |
| `raw_outputs/convergence_summary.tsv`  | MOIRE convergence. Same publish rule as `moire_coi_summary.tsv`.                                                                                                                                                                                                                                     | Run, within each `population`                                    |
| `raw_outputs/he_summary.tsv`           | Full expected-heterozygosity table. Published under `raw_outputs/` when MOIRE ran.                                                                                                                                                                                                                   | Target, within each `population`                                 |
| `unassigned_specimens.txt`             | Specimens in the allele table that are missing from the population lookup table (`--population_assignment` or `--pmo_population_fields`). Written only when at least one specimen is missing. Those specimens are excluded from population-level outputs, and the run logs a warning with the count. | Specimen                                                         |
| `pipeline_info/pmo/`                   | Population lookup table extracted from the PMO when `--pmo_population_fields` is set. The extracted allele table is not published.                                                                                                                                                                   | —                                                                |

Skipping every estimate (`--skip_coi`, `--skip_allele_frequencies`, `--skip_within_host_relatedness`, `--skip_between_host_relatedness`, and `--skip_per_target_summaries`) is an error. `multiqc/` holds software versions, the parameter summary, and the methods description.
