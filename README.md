# Conserved RNA structure in *Aspergillus fumigatus* — LocARNA

**Bioinformatics Practical | University of Vienna | Group 4**

## Project overview

This repository contains the LocARNA-based analysis performed to investigate evolutionarily conserved RNA secondary structures in selected long non-coding RNA (lncRNA) transcripts of *Aspergillus fumigatus*.

The main workflow combines homology searches against 951 fungal genome assemblies using nhmmer, homologue filtering and sequence extraction, structure-based multiple sequence alignment using LocARNA, and statistical assessment of covariation using R-scape.

Six high-priority transcripts are investigated using a whole-transcript approach. Additional sliding-window analyses and protein sequence similarity analyses are performed to complement the primary analysis.

## Main notebook

`LocARNA_submission(2).ipynb`

The Jupyter notebook documents the computational workflow, software environment, analysis parameters, result evaluation and visualisation. Functions required to reproduce the main computational pipeline are included.

Computationally expensive analyses are disabled by default. The notebook instead evaluates the previously generated results provided in this repository.

## Repository structure

### Input sequences

| Directory | Description |
|---|---|
| `highprio_seq/` | FASTA files of the six high-priority transcripts investigated in the main analysis. |
| `lowprio_seq/` | Additional low-priority transcript sequences provided for exploratory analyses. |

### Primary whole-transcript analysis

| Directory | Description |
|---|---|
| `homology_whole_complete/` | Whole-transcript nhmmer search results, filtered homologues, extracted sequences and associated logs. |
| `structural_whole_all/` | LocARNA alignments, R-scape results, consensus structure visualisations, alignment statistics and summary results for the six high-priority transcripts. |
| `results_evaluation/` | Processed result tables, command audits and figures generated during notebook-based evaluation. |
| `coding_potential/` | ORF statistics, protein similarity search results and comparisons between protein similarity regions and significant RNA covariation. |

### Additional sliding-window analysis

| Directory | Description |
|---|---|
| `homology_highprio_windows/` | Homology search results for 54 overlapping windows generated from the six high-priority transcripts. |
| `structural_highprio_windows_2158/` | Structural analysis of AFUBlnc_2158.A windows. |
| `structural_highprio_windows_4160/` | Structural analysis of AFUBlnc_4160.4 windows. |
| `structural_highprio_windows_4516/` | Structural analysis of AFUBlnc_4516.2 windows. |
| `structural_highprio_windows_2389/` | Structural analysis of AFUBlnc_2389.2 windows. |
| `structural_highprio_windows_5771/` | Structural analysis of AFUBlnc_5771.6 windows. |
| `structural_highprio_windows_5356/` | Structural analysis of AFUBlnc_5356.2 windows. |

Window coordinates are encoded in the directory names using one-based inclusive transcript coordinates. Windows have a length of 200 nucleotides and a regular step size of 100 nucleotides, with additional terminal windows where necessary.

### Exploratory and incomplete analyses

| Directory | Description |
|---|---|
| `iterative_5356/` | Exploratory iterative homology search for AFUBlnc_5356.2, including three search rounds and subsequent structural analysis. |
| `homology_lowprio_all/` | Intermediate results of an incomplete preliminary homology search for low-priority transcripts. |
| `coding_potential/blastp/` | Directory associated with preliminary BLASTp analyses. |

These exploratory analyses are retained for transparency and are not included in the primary whole-transcript evaluation.

## Software environment

The main analysis was performed using the University of Vienna JupyterHub environment.

| Software | Version |
|---|---|
| Python | 3.13.16 |
| Biopython | 1.88 |
| pandas | 3.1.0 |
| NumPy | 2.5.4 |
| Matplotlib | 3.11.2 |
| unnaf | 1.3.0 |
| HMMER | 3.4 |
| LocARNA | 1.8.11 |
| R-scape | 2.6.20 |
| Easel | 0.49 |

## Main analysis parameters

- Homology search: nhmmer against 951 fungal genome assemblies.
- E-value threshold: 10⁻⁵.
- Minimum query coverage: 50%.
- Homologue selection: highest-scoring qualifying hit per assembly, followed by exact sequence deduplication.
- Maximum number of homologues: 20, in addition to the original query.
- Structural alignment: mLocARNA.
- Covariation analysis: R-scape with separate tests for proposed and alternative base pairs (`-s`) and an E-value threshold of 0.05.
- Sliding-window length: 200 nucleotides.
- Regular sliding-window step size: 100 nucleotides.

## Reproducing the analysis

1. Clone or download the repository.
2. Open the main Jupyter notebook from the repository root.
3. Install the required Python packages and external command-line tools.
4. Keep the computational execution flags disabled to evaluate existing results.
5. To repeat the homology search, provide access to the original fungal genome database and update the database path in the notebook.
6. Select the desired analysis mode and execution stage in the pipeline configuration.

New computations are written to separate output directories to preserve the original results.

## Data availability

The fungal genome database used for homology searches was provided through the course infrastructure and is not included in this repository. The available transcript sequences, intermediate analysis files and computational results are provided to facilitate inspection and evaluation of the workflow.

## Interpretation

Significant covariation provides evolutionary evidence for individual RNA base pairs but does not independently establish the biological function of a transcript or validate its complete predicted secondary structure. Statistical power, alignment quality, homologue selection and potential protein-coding constraints must be considered when interpreting the results.
