# Stabilized Adaptive Fusion versus Fixed Averaging for Multiclass Malicious URL Detection: A Multi-Seed Study

Research code and archived experimental evidence accompanying the revised manuscript prepared for the SN Computer Science (Springer Nature). **URLFusionNet** is the implementation identifier retained in the archived notebooks and results. The study is a retrospective, controlled comparison of fusion mechanisms, rather than a claim of a newly invented dual-view encoder or universal superiority.

## Manuscript alignment (SN Computer Science)

This repository accompanies the revised, unpublished manuscript. It preserves the original archived experiments (Option 2: no new fitting or inference). The scientific focus is the distinction between mitigating an observed adaptive-gate failure and demonstrating incremental predictive utility over equal weighting. The paper's main analysis comprises nine tables and six figures; four historical tables are separately contextualized in the supplementary information. See the [manuscript-to-evidence alignment](docs/springer_v2_alignment.md).

## Research objective and contributions

- **C1 / RQ1 — Gate stability:** characterize the observed seed-dependent adaptive-gate failure and its mitigation through balanced initialization and KL regularization. How does gate stabilization affect fusion-weight allocation and performance variability across training seeds?
- **C2 / RQ2 — Incremental predictive utility:** distinguish stabilization from predictive benefit using paired multi-seed comparisons and class-specific phishing performance. What incremental predictive utility does stabilized adaptive fusion provide over fixed averaging in multiclass malicious URL detection?
- **C3 / RQ3 — Evaluation limitations:** identify residual errors and quantify shared-domain exposure. How do class-specific errors and shared-domain exposure constrain interpretation of malicious URL detection performance?

These questions organize existing experimental evidence retrospectively; they are not preregistered hypotheses. No new model fitting or inference was performed for the manuscript revision.

## Implemented method

All three variants share the character/token encoder design, aligned feature dimension of 96, and residual four-class classifier. The character branch uses multi-scale Conv1D kernels (3, 5, 7); the token branch uses lightweight masked self-attention and masked mean pooling.

| Variant | Fusion mechanism |
|---|---|
| B1 — Fixed-average fusion | Constant equal coefficients (0.5, 0.5). |
| B2 — Original adaptive fusion | Concatenated features, GELU MLP and two-weight softmax gate with default output initialization. |
| P — Stabilized adaptive fusion | Same adaptive gate and weighted sum; zero-initialized output kernel and bias give equal initial coefficients, with a training-only KL penalty toward uniform weights (lambda = 0.005). |

The regularization term is KL(alpha || [0.5, 0.5]); it discourages concentrated allocations but does not impose hard lower bounds. Candidate selection was based on mean validation Macro-F1 across three seeds. Balanced initialization alone also avoided the recorded collapse criterion in the validation comparison, so these results do not isolate a causal effect of KL.

See the [experimental protocol](docs/experimental_protocol.md) and [stabilization notebook](notebooks/01_train_stabilization.ipynb) for implementation and training settings.

## Dataset and experimental design

- Dataset: [Malicious URLs Dataset](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset).
- Raw records: 651,191; after duplicate and conflicting-label screening: 641,113 (10,078 removed).
- Stratified URL-level train/validation/test split: 512,890 / 64,111 / 64,112 (split seed 42).
- Classes: benign, defacement, phishing, malware. Vocabulary fitting and inverse-frequency class weights use training data only.
- Training seeds: 42, 123, 2025; all comparisons use the common archived test partition.
- Original CUDA environment: Python 3.11.18, TensorFlow 2.20.0, NVIDIA RTX 3070 Ti Laptop GPU (WSL2).

## Main results

Test Macro-F1 (fraction, not percent); means and sample standard deviations across three archived runs.

| Fusion variant | Seed 42 | Seed 123 | Seed 2025 | Mean +/- SD |
|---|---:|---:|---:|---:|
| Original adaptive (B2) | 0.976385 | 0.932911 | 0.974994 | 0.961430 +/- 0.024708 |
| Fixed-average (B1) | 0.974763 | 0.975342 | 0.976153 | 0.975420 +/- 0.000698 |
| Stabilized adaptive (P) | 0.978050 | 0.977699 | 0.975460 | 0.977070 +/- 0.001405 |

![Three-seed fusion comparison from the archived results](figures/Fig_01_Three_Model_Seed_Comparison.png)

Source: [per-seed metrics](results/IEEE_models_by_seed.csv), [aggregate metrics](results/IEEE_models_mean_sd.csv), and [paired differences](results/IEEE_paired_deltas.csv).

- Stabilized versus original adaptive: +1.564 percentage points mean Macro-F1. Seed 123 accounts for 95.46% of the summed improvement across the three seeds.
- Stabilized versus fixed averaging: +0.165 percentage point mean paired Macro-F1 (absolute difference 0.001650); paired differences are +0.329, +0.236, and -0.069 percentage points. Fixed averaging has the smaller seed-to-seed SD.
- The manuscript reports an illustrative 95% across-seed t interval of -0.352 to +0.682 percentage point (n = 3, conditional on unestablished assumptions). Superiority and equivalence are not established.
- Stabilized accuracy: 0.984865 +/- 0.001180; MCC: 0.970356 +/- 0.002213.
- None of the three selected stabilized checkpoints met the recorded collapse rule (character-weight SD below 0.01 or more than 95% of token weights above 0.9). Nonconstant, near-balanced coefficients do not establish the predictive value of input-dependent weighting.

### Phishing and residual errors

Unweighted means across the three archived runs, in percent, as reported in the manuscript:

| Metric | Original adaptive | Fixed-average | Stabilized adaptive |
|---|---:|---:|---:|
| Phishing precision | 85.82 | 93.55 | 94.13 |
| Phishing recall | 95.99 | 95.83 | 95.90 |
| Phishing F1 | 90.26 | 94.67 | 95.00 |

Phishing remains the weakest class by F1 in each stabilized run. Benign-phishing exchanges account for 80.8% to 83.6% of stabilized-run errors. The mean benign-to-any-nonbenign error rate is 3.70%, 1.24%, and 1.09%, respectively; this is not specifically the benign-to-phishing false-positive rate.

See [stabilized class metrics](results/IEEE_class_metrics.csv) and [seed-42 confusion matrix](figures/Fig_04_Confusion_Seed42.png).

## Scientific scope and limitations

The test partition had been consulted during earlier model development and does not represent independently blind testing. An offline audit reported in the manuscript found zero exact URL intersections, but 47,613 of 64,112 test URLs (74.27%) shared a host with training and 50,698 (79.08%) shared a registrable-domain/IP group. The latter audit used a later Public Suffix List snapshot; 420 unresolved test rows remain in the denominator. Shared groups indicate potential dependence, not demonstrated leakage or score inflation. The aggregate audit and its parsing script are retained with the research project; they are not part of the archived repository snapshot.

No independent cross-source, temporal, or domain-disjoint validation is reported. Historical baseline, ablation, perturbation and efficiency records describe earlier variants, not measurements of the selected stabilized checkpoint. Journal architectures discussed in the paper are conceptual comparators, not newly reproduced baselines. Fixed-weight inference and shuffled-weight counterfactuals are not completed experiments.

The supported contribution is a corpus-specific empirical characterization of gate stability, limited incremental utility over equal weighting, and evaluation constraints.

## Reproduce the archived analyses (CPU; no training)

Clone the repository and run these commands from its root:

```bash
python -m pip install -r requirements.txt
python scripts/verify_manifest.py
python scripts/verify_results.py
python scripts/regenerate_figures.py
```

Open [03_results_and_figures_NO_TRAINING.ipynb](notebooks/03_results_and_figures_NO_TRAINING.ipynb) in Jupyter or VS Code for the archived results walkthrough. The scripts reproduce selected archived analyses; they do not independently validate the trained classifier or reproduce the separate manuscript domain audit.

For optional GPU retraining, follow the [reproduction instructions](docs/reproduction.md). No retraining is needed to inspect the reported evidence. Numerical reproducibility can vary with the platform and GPU kernels.

## Repository map

| Location | Purpose |
|---|---|
| [notebooks/](notebooks/) | Stabilization, fixed-average comparison, no-training results walkthrough and historical notebooks. |
| [results/](results/) | Archived per-seed, aggregate, class-level, gate and historical evidence. |
| [figures/](figures/) | Archived charts and earlier framework illustrations; filenames do not necessarily match manuscript figure numbers. |
| [scripts/](scripts/) | Integrity checks and chart regeneration. |
| [docs/](docs/) | Protocol, reproduction and [figure-to-evidence map](docs/figure_evidence_map.md). |
| [provenance/](provenance/) | Archive configuration, run and SHA-256 manifests. |
| [data/README.md](data/README.md) | Dataset acquisition and use notes. |
| [checkpoints/README.md](checkpoints/README.md) | Checkpoint provenance and availability. |

The source version examined for the manuscript is [0c3999b2f81be0b9ea7c4a2727003b776d4569f3](https://github.com/agusperdanawindarto/Stabilized-Adaptive-Fusion-vs-Fixed-Averaging-Multiclass-Malicious-URL-Detection/tree/0c3999b2f81be0b9ea7c4a2727003b776d4569f3). The Springer V2.0 documentation alignment does not modify model code, notebooks, archived experimental outputs or checkpoints. Historical filenames (including `IEEE_` and `URLFusionNet`) remain unchanged to preserve provenance.

## Citation, availability and reuse

See [CITATION.cff](CITATION.cff) for research software citation metadata. The associated manuscript has the title shown above and remains under preparation for the target journal; no publication DOI, submission, acceptance or publication status is asserted. The public repository identifies the authors. The current SN Computer Science submission package uses the author-identifying format and structured abstract required by the journal.

The repository does not redistribute raw URLs or trained weights. Obtain the dataset from its source and respect its applicable terms. Although the aggregate Kaggle metadata identifies CC0, the terms of all upstream collections have not been fully independently established. See [LICENSE_NOTICE.md](LICENSE_NOTICE.md); no software reuse license has been automatically selected.

