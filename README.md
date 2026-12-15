# Benchmarking cell type annotation methods across single-cell datasets and technologies

ECBM 4060 - Final Project
Navkarn Daroch (nsd2153)

Five annotation methods (logistic regression without integration, Harmony followed by
logistic regression, scANVI with scArches, CellTypist and SCimilarity) are evaluated on
five human immune datasets, in both directions of every dataset pair, to measure how
much accuracy is lost when the query comes from a different chemistry, laboratory or
tissue than the reference, and which methods are the most robust to that loss.

The notebooks expect a Google Drive folder named `ECBM4060_project` with a `data`
subfolder holding the downloaded datasets and a `results` subfolder for the outputs.
The datasets are not included here. They are available from 10x Genomics (pbmc3k and
pbmc_10k_v3), the Broad Single Cell Portal (SCP345, SCP548, SCP11) and GEO (GSE72056).

## Notebooks

| Notebook | What it does | Output |
| --- | --- | --- |
| `1 - Labeling the two 10x PBMC datasets` | Filters, clusters and labels the two 10x PBMC datasets from marker genes | `v1_labeled.h5ad`, `v3_labeled.h5ad` |
| `2 - Preparing the three author labeled datasets` | Builds the SCP345, SCP548 and melanoma datasets with their author labels | `scp345_labeled.h5ad`, `scp548_labeled.h5ad`, `melanoma_labeled.h5ad` |
| `3 - Benchmarking on the PBMC datasets` | Runs the four methods on every ordered pair of the three PBMC datasets at eight types | `results_pbmc.csv`, `per_type_f1_scp345.csv`, `per_type_f1_v3_from_scp345.csv` |
| `4 - Benchmarking on the melanoma and sepsis control datasets` | Runs the methods with the melanoma and sepsis control datasets as query and reference | `results_melanoma.csv`, `results_scp548.csv`, `per_type_f1_scp548.csv` |
| `5 - Measuring batch strength and repeating the baselines` | Silhouette and kBET before and after Harmony on twelve pairs, three seeded repeats of the baselines, and runtime and memory on one transfer | `batch_strength.csv`, `kbet.csv`, `results_seeds.csv`, `runtime_memory.csv` |
| `6 - Repeating scANVI with further seeds` | Two further seeds of scANVI with scArches on the six PBMC pairs | `results_scanvi_seeds.csv` |
| `7 - Annotating with SCimilarity` | SCimilarity embeddings and nearest neighbor labels on the three PBMC datasets, GPU runtime | `results_scimilarity.csv`, `results_scimilarity_calibrated.csv`, `scimilarity_pred_*.csv` |
| `8 - Figures` | Assembles the table of every scored run and draws the three report figures | `supplementary_table_S1_all_runs.csv`, `fig1_within_vs_across.png`, `fig2_per_type_scp345.png`, `fig3_batch_strength.png` |

## Scoring

Accuracy is the fraction of cells labeled correctly. Macro F1 is the mean of the per
type F1 scores over the cell types present in the ground truth of the query, with
cells labeled Other in the ground truth left out. A type that the reference does not
contain therefore scores zero, whereas a label predicted for a type the query does not
contain counts as an error for those cells without being averaged as a type of its
own.

## Results

The `results` folder holds the outputs of the notebooks as run for the report,
including the scANVI predictions of every run in `preds/`, which notebooks 3, 4 and
6 reload instead of retraining.

Two points affect how the numbers are reproduced. The scANVI runs in notebook 3 use
the seed set once at the top of that notebook, so they depend on the order of the
runs, whereas notebook 6 sets the seed before each run. Additionally, the Leiden
clusters in notebook 1 change with the package versions, so the clusters behind the
labels are kept in `clusters/` and reloaded by that notebook.

## Packages

scanpy, harmonypy, scvi-tools, celltypist, scimilarity, scikit-learn, matplotlib.
