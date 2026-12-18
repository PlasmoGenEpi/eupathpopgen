# nf-core/eupathpopgen: Output

## Introduction

This document describes the output produced by the pipeline. All paths below are relative to the top-level results directory (`--outdir`).

Estimates are calculated separately within each population. The main results are the summary tables for each estimate: [`coi/coi_summary.tsv`](#coi), [`allele_freq_summary.tsv`](#allele-frequencies), [`relatedness/within_host_summary.tsv`](#within-host-relatedness), [`relatedness/between_host_summary.tsv`](#between-host-relatedness), and [`per_target_summary.tsv`](#per-target-summaries). Most users only need these files. The other outputs are sample counts and effective COI, the fuller MOIRE tables behind the summaries, and the run reports.

Each estimate is included unless its skip flag is set.

## Pipeline overview

The pipeline steps and estimation methods are described in the [introduction](https://nf-co.re/eupathpopgen). The outputs are:

- [COI](#coi): complexity of infection for each sample, the number of samples at each COI, and MOIRE effective COI when that method is requested
- [Allele frequencies](#allele-frequencies): MOIRE allele frequencies for each target
- [Within-host relatedness](#within-host-relatedness): MOIRE relatedness within each sample
- [Between-host relatedness](#between-host-relatedness): Dcifer IBD between sample pairs
- [Per-target summaries](#per-target-summaries): allele counts and popgen statistics for each target
- [Unassigned specimens](#unassigned-specimens): specimens left out because they have no population
- [Raw MOIRE tables](#raw-moire-tables): the fuller MOIRE tables behind the summaries
- [Pipeline information](#pipeline-information): reports and software versions from the run

## Key terms

- **Population** is the group of samples an estimate is made for (for example a country, a health facility, or a year). Estimates are calculated within each group. The pipeline does not compare populations with each other. See [population grouping](https://nf-co.re/eupathpopgen/usage#population-grouping-optional) in the usage docs. Without population grouping, all samples form one population named by `--population_label` (default `pop1`).
- **COI** (complexity of infection) is the estimated number of distinct parasite strains in a sample. The naive method returns an integer derived from allele counts. The MOIRE value in `coi_summary.tsv` is a posterior mean and can be fractional.
- **Effective COI** is MOIRE's relatedness-adjusted COI. For each posterior draw it is `(1 - relatedness) * (coi - 1) + 1`. The published value, `ecoi`, is the mean of those draws. It is written only when `--coi_method` includes `moire`.

## COI

The pipeline estimates COI for every sample. The method is defined using [`--coi_method`](https://nf-co.re/eupathpopgen/usage#controlling-estimates): `naive`, `moire`, or both as a comma-separated list such as `naive,moire`. Every listed method is run.

- `naive` (default): an integer COI from the allele counts, using [`estimate_coi_naive`](https://plasmogenepi.github.io/PGEcore/reference/estimate_coi_naive.html) from [PGEcore](https://github.com/PlasmoGenEpi/PGEcore). `--naive_coi_method` is `integer_method` (default) or `quantile_method`. `--naive_coi_threshold` is the integer index for `integer_method` (default `1`, the highest allele count at any target) or a quantile in \[0, 1] for `quantile_method`.
- `moire`: the posterior mean COI from [MOIRE](https://github.com/EPPIcenter/moire), through the PGEcore [`moire_wrapper`](https://plasmogenepi.github.io/PGEcore/reference/moire_wrapper.html).

One method writes a `coi` column. Several methods write one `coi_<method>` column each, in the order given to `--coi_method`.

The sample COIs are summarised by counting how many samples had each COI. [`count_samples_by_coi`](https://plasmogenepi.github.io/PGEcore/reference/count_samples_by_coi.html) rounds each COI to the nearest integer, including the MOIRE posterior mean, and records how many samples have each integer from 1 up to the maximum.

When `--coi_method` includes `moire`, the pipeline also writes MOIRE effective COI. 

These files are omitted with `--skip_coi`.

<details markdown="1">
<summary>Output files</summary>

- `coi/`
    - `coi_summary.tsv`: COI for every sample and population.
    - `sample_count_per_coi.tsv`: Number and proportion of samples at each integer COI, with one block of rows per COI method.
    - `effective_coi_summary.tsv`: MOIRE effective COI. Written only when `--coi_method` includes `moire`.

</details>

### `coi_summary.tsv` columns

With one COI method:

| Column          | Description                                                                   |
| --------------- | ----------------------------------------------------------------------------- |
| `population`    | Population label for this row.                                                |
| `specimen_name` | Sample identifier.                                                            |
| `coi`           | Estimated COI. For `moire`, this is the posterior mean and can be fractional. |

With more than one method the `coi` column is replaced by `coi_<method>` columns, for example `coi_naive` and `coi_moire`, in the order given to `--coi_method`.

### `sample_count_per_coi.tsv` columns

| Column       | Description                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------------- |
| `population` | Population label for this row.                                                                     |
| `coi_method` | `naive` or `moire`.                                                                                |
| `coi`        | Integer COI. MOIRE values are rounded to the nearest integer before counting.                      |
| `n`          | Number of samples with this COI. Integer values from 1 to the maximum observed are included |
| `proportion` | `n` divided by the number of samples in this population and method.                                |

### `effective_coi_summary.tsv` columns

| Column                     | Description                                    |
| -------------------------- | ---------------------------------------------- |
| `population`               | Population label for this row.                 |
| `specimen_name`            | Sample identifier.                             |
| `post_effective_coi_lower` | 2.5% quantile of the posterior effective COI.  |
| `post_effective_coi_med`   | Posterior median effective COI.                |
| `post_effective_coi_upper` | 97.5% quantile of the posterior effective COI. |
| `ecoi`                     | Posterior mean effective COI.                  |

## Allele frequencies

For each population, MOIRE estimates the frequency of every allele at each target. The pipeline keeps the posterior mean as `freq` and also writes the 2.5%, 50%, and 97.5% quantiles. A target with a single allele is given frequency 1.

This file is omitted with `--skip_allele_frequencies`.

<details markdown="1">
<summary>Output files</summary>

- `allele_freq_summary.tsv`: Allele frequencies for every population.

</details>

### `allele_freq_summary.tsv` columns

| Column                    | Description                                |
| ------------------------- | ------------------------------------------ |
| `population`              | Population label for this row.             |
| `target_name`             | Target (microhaplotype locus).             |
| `seq`                     | Allele sequence.                           |
| `freq`                    | Posterior mean allele frequency.           |
| `post_allele_freqs_lower` | 2.5% quantile of the posterior frequency.  |
| `post_allele_freqs_med`   | Posterior median allele frequency.         |
| `post_allele_freqs_upper` | 97.5% quantile of the posterior frequency. |

## Within-host relatedness

For each population, MOIRE estimates how related the strains within a sample are. The published mean is `within_host_rel`, with the 2.5%, 50%, and 97.5% quantiles beside it.

This file is omitted with `--skip_within_host_relatedness`.

<details markdown="1">
<summary>Output files</summary>

- `relatedness/within_host_summary.tsv`: Within-host relatedness for every sample and population.

</details>

### `within_host_summary.tsv` columns

| Column                   | Description                                              |
| ------------------------ | -------------------------------------------------------- |
| `population`             | Population label for this row.                           |
| `specimen_name`          | Sample identifier.                                       |
| `post_relatedness_lower` | 2.5% quantile of the posterior within-host relatedness.  |
| `post_relatedness_med`   | Posterior median within-host relatedness.                |
| `post_relatedness_upper` | 97.5% quantile of the posterior within-host relatedness. |
| `within_host_rel`        | Posterior mean within-host relatedness.                  |

## Between-host relatedness

For each population, [Dcifer](https://github.com/EPPIcenter/dcifer) estimates identity by descent between every pair of samples, through the PGEcore [`dcifer_ibd_wrapper`](https://plasmogenepi.github.io/PGEcore/reference/dcifer_ibd_wrapper.html). The default estimator is `ibdPair`. `--dcifer_use_estm` switches to `ibdEstM`, which also writes a `strain_pair` column.

This file is omitted with `--skip_between_host_relatedness`.

<details markdown="1">
<summary>Output files</summary>

- `relatedness/between_host_summary.tsv`: Between-host IBD for every sample pair and population.

</details>

### `between_host_summary.tsv` columns

| Column            | Description                                                              |
| ----------------- | ------------------------------------------------------------------------ |
| `population`      | Population label for this row.                                           |
| `specimen_name_a` | First sample in the pair.                                                |
| `specimen_name_b` | Second sample in the pair.                                               |
| `btwn_host_rel`   | Estimated IBD.                                                           |
| `p_value`         | Test of relatedness against `--dcifer_rnull` (default 0).                |
| `CI_lower`        | Lower bound of the confidence interval (`--dcifer_alpha`, default 0.05). |
| `CI_upper`        | Upper bound of the confidence interval.                                  |

`strain_pair` is inserted after `btwn_host_rel` when `--dcifer_use_estm` is set. It numbers the strain-level comparisons `ibdEstM` returns for that sample pair.

## Per-target summaries

For each population, the pipeline summarizes every target. Allele counts come from [`allele_per_locus_summary`](https://plasmogenepi.github.io/PGEcore/reference/allele_per_locus_summary.html). Nucleotide diversity, segregating sites, and Tajima's D come from [`per_locus_popgen_summary`](https://plasmogenepi.github.io/PGEcore/reference/per_locus_popgen_summary.html), which aligns the allele sequences with MUSCLE and uses [pegas](https://cran.r-project.org/package=pegas). The two tables are merged on `target_name`.

When MOIRE has run, the merge also adds `he`, the posterior mean expected heterozygosity. MOIRE runs when `--coi_method` includes `moire` or when allele frequencies or within-host relatedness are requested. A target with no diversity is given `he` of 0.

This file is omitted with `--skip_per_target_summaries`.

<details markdown="1">
<summary>Output files</summary>

- `per_target_summary.tsv`: Allele-count and popgen columns for every target and population.

</details>

### `per_target_summary.tsv` columns

| Column                 | Description                                                               |
| ---------------------- | ------------------------------------------------------------------------- |
| `population`           | Population label for this row.                                            |
| `target_name`          | Target (microhaplotype locus).                                            |
| `total_allele_count`   | Number of unique allele-sample observations at this target.          |
| `unique_allele_count`  | Number of distinct allele sequences at this target.                                      |
| `allele_singlets`      | Number of allele sequences observed once at this target.                                 |
| `nucleotide_diversity` | Nucleotide diversity. 0 when the target has one distinct sequence.        |
| `segregating_sites`    | Number of segregating sites. 0 when the target has one distinct sequence. |
| `tajima_d`             | Tajima's D. 0 when the target has one distinct sequence.                  |
| `tajima_d_pval_normal` | P-value for Tajima's D from the normal distribution.                      |
| `tajima_d_pval_beta`   | P-value for Tajima's D from the beta distribution.                        |
| `he`                   | Posterior mean expected heterozygosity. Present only when MOIRE ran.      |

## Unassigned specimens

When populations are assigned with `--population_assignment` or `--pmo_population_fields`, any specimen in the allele table that has no population is left out of every estimate. The pipeline lists those specimens in this file (`unassigned_specimens.txt`) and logs a warning with their number during the run and again when it finishes.

## Raw MOIRE tables

`coi_summary.tsv`, `allele_freq_summary.tsv`, `within_host_summary.tsv`, and `per_target_summary.tsv` keep the columns described above. MOIRE also writes a fuller COI posterior, a run-level convergence summary, and the full expected-heterozygosity table. Use these when you need the posterior intervals on COI, a check that the MCMC mixed, or expected heterozygosity for every target.

`naive_coi` and `offset_naive_coi` in the COI posterior are MOIRE's own naive estimates (the highest allele count, and the second highest). The naive COI from `--coi_method naive` is the PGEcore estimate in `coi/coi_summary.tsv`, and it is not copied into this directory.

<details markdown="1">
<summary>Output files</summary>

- `raw_outputs/`
  - `moire_coi_summary.tsv`: Full MOIRE COI posterior. Written only when `--coi_method` includes `moire`.
  - `convergence_summary.tsv`: One row of MCMC diagnostics per population. Same publish rule as `moire_coi_summary.tsv`.
  - `he_summary.tsv`: Expected heterozygosity for every target. Written whenever MOIRE ran.

</details>

### `moire_coi_summary.tsv` columns

| Column             | Description                                                          |
| ------------------ | -------------------------------------------------------------------- |
| `population`       | Population label for this row.                                       |
| `specimen_name`    | Sample identifier.                                                   |
| `post_coi_lower`   | 2.5% quantile of the posterior COI.                                  |
| `post_coi_med`     | Posterior median COI.                                                |
| `post_coi_upper`   | 97.5% quantile of the posterior COI.                                 |
| `coi`              | Posterior mean COI. This is the value copied into `coi_summary.tsv`. |
| `naive_coi`        | Highest number of alleles observed at any target.                    |
| `offset_naive_coi` | Second-highest number of alleles observed at any target.             |
| `prob_polyclonal`  | Proportion of posterior draws with COI greater than 1.               |

### `convergence_summary.tsv` columns

One row per population. Degenerate parameters are those with a missing or zero standard deviation, or a missing or non-finite R-hat. The percentages and effective sample sizes below are computed on the remaining parameters.

| Column             | Description                                                   |
| ------------------ | ------------------------------------------------------------- |
| `population`       | Population label for this row.                                |
| `n_variables`      | Number of parameters in the convergence table.                |
| `n_degenerate`     | Number of degenerate parameters.                              |
| `pct_degenerate`   | Percentage of parameters that are degenerate.                 |
| `n_usable`         | Number of parameters that are not degenerate.                 |
| `max_rhat`         | Largest R-hat among usable parameters.                        |
| `pct_rhat_gt_1_01` | Percentage of usable parameters with R-hat greater than 1.01. |
| `pct_rhat_gt_1_05` | Percentage of usable parameters with R-hat greater than 1.05. |
| `pct_rhat_gt_1_1`  | Percentage of usable parameters with R-hat greater than 1.1.  |
| `min_ess_bulk`     | Smallest bulk effective sample size among usable parameters.  |
| `median_ess_bulk`  | Median bulk effective sample size among usable parameters.    |
| `min_ess_tail`     | Smallest tail effective sample size among usable parameters.  |

### `he_summary.tsv` columns

| Column            | Description                                                                                     |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| `population`      | Population label for this row.                                                                  |
| `target_name`     | Target (microhaplotype locus).                                                                  |
| `sample_total`    | Number of samples with a call at this target.                                                   |
| `post_stat_lower` | 2.5% quantile of the posterior expected heterozygosity.                                         |
| `post_stat_med`   | Posterior median expected heterozygosity.                                                       |
| `post_stat_upper` | 97.5% quantile of the posterior expected heterozygosity.                                        |
| `he`              | Posterior mean expected heterozygosity. This is the value merged into `per_target_summary.tsv`. |

## Pipeline information

Nextflow and the pipeline write reports about the run itself. Use them to troubleshoot errors, to see run times and resource usage, and to record the parameters and software versions used, for example when publishing results.

<details markdown="1">
<summary>Output files</summary>

- `pipeline_info/`
  - Reports generated by Nextflow: `execution_report_<timestamp>.html`, `execution_timeline_<timestamp>.html`, `execution_trace_<timestamp>.txt`, and `pipeline_dag_<timestamp>.html`.
  - Reports generated by the pipeline: `pipeline_report.html`, `pipeline_report.txt`, and `nf_core_eupathpopgen_software_mqc_versions.yml`. The `pipeline_report*` files are present only when `--email` or `--email_on_fail` is set.
  - Parameters used by the pipeline run: `params_<timestamp>.json`.
  - `pmo/population_map.tsv`: population lookup extracted from the PMO when `--pmo_population_fields` is set. The extracted allele table is not published.
- `multiqc/`
  - MultiQC report of software versions, the parameter summary, and a methods description. It does not summarize the estimate tables. Omitted with `--skip_multiqc`.

</details>

See the [Nextflow reports documentation](https://docs.seqera.io/platform-cloud/reports/overview) for more on the execution reports.
