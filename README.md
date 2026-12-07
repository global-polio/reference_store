# reference_store

This repository recreates the structure of [pathoplexus/reference_store](https://github.com/pathoplexus/reference_store/tree/main).

## Contents

- `artefacts/` — per-pathogen reference files (full genome reference and per-CDS translations as plain, single-line FASTA). Each subfolder (e.g. `pv1/`) corresponds to one organism.

The files inside `artefacts/` were generated using the `README` and `Snakefile` from [pathoplexus/reference_store](https://github.com/pathoplexus/reference_store/tree/main), which downloads a Nextclade dataset, runs Nextclade on its reference sequence, and copies the resulting reference and CDS translations into `artefacts/<output_dir>/`.

## Reproducing

### 1. Create the environment

Using the `environment.yaml` from [pathoplexus/reference_store](https://github.com/pathoplexus/reference_store/blob/main/environment.yaml):

```sh
micromamba create -f environment.yaml
micromamba activate loculus-seqs
```

### 2. Run the Snakefile

Using the `Snakefile` from the same repository, run:

```sh
snakemake --config dataset_name=<dataset_name> dataset_server=<dataset_server> output_dir=<output_dir> -c <cores>
```

- `dataset_name` — the Nextclade dataset name (e.g. `provisio/pv1`)
- `dataset_server` — the raw data server for the dataset (currently https://raw.githubusercontent.com/hodcroftlab/nextclade_data/polio/data_output for all PVs)
- `output_dir` — the subfolder under `artefacts/` where the reference and translations are written
- `-c` — number of cores for Snakemake to use

For example, to recreate `artefacts/pv1`:

```sh
snakemake --config dataset_name=provisio/pv1 dataset_server=https://raw.githubusercontent.com/hodcroftlab/nextclade_data/polio/data_output output_dir=pv1 -c 9
```
