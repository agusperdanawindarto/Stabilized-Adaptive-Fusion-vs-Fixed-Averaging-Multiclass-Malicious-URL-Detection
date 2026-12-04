# Stabilized Adaptive Fusion versus Fixed Averaging for Multiclass Malicious URL Detection: A Multi-Seed Study

Research code and archived experimental evidence accompanying the revised manuscript prepared for the SN Computer Science (Springer Nature). **URLFusionNet** is the implementation identifier retained in the archived notebooks and results. The study is a retrospective, controlled comparison of fusion mechanisms, rather than a claim of a newly invented dual-view encoder or universal superiority.

## Manuscript alignment (SN Computer Science)

This repository accompanies the revised, unpublished manuscript. It preserves the original archived experiments (Option 2: no new fitting or inference). The scientific focus is the distinction between mitigating an observed adaptive-gate failure and demonstrating incremental predictive utility over equal weighting. The paper's main analysis comprises nine tables and six figures; four historical tables are separately contextualized in the supplementary information. See the [manuscript-to-evidence alignment](docs/springer_v2_alignment.md).

**Manuscript reference:** final Springer submission-package manuscript, revised 1 December 2026 (SN Computer Science). This README summarizes the research evidence; it does not assert submission, acceptance, or publication. The manuscript uses a structured Purpose–Methods–Results–Conclusion abstract.

**Central finding:** stabilization mitigates an observed gate failure, but its incremental predictive benefit over equal weighting is small and not established as statistically superior. Fixed averaging remains the less variable control.

## Paper-to-repository evidence map

The manuscript contains nine main tables and six main figures. Repository figure filenames follow the archived experiment numbering, not the final manuscript numbering. The final schematic figures are retained in the manuscript package; the archived framework illustration is not their final version.

| Manuscript item | Evidence or repository location |
|---|---|
| Table 1 — Representative journal studies | Conceptual literature comparison in the manuscript; not reproduced external baselines. |
| Table 2 — Original class distribution | [Dataset notes](data/README.md); raw corpus counts below. |
| Table 3 — Functional components | [Stabilization implementation](notebooks/01_train_stabilization.ipynb). |
| Table 4 — Dataset audit and partitions | [Experimental protocol](docs/experimental_protocol.md); partition and domain-audit summary below. |
| Table 5 — Validation-only stabilization selection | [Selection record](results/stabilized/configuration_selection_VALIDATION_ONLY.csv), [candidate comparison](results/stabilized/validation_candidate_comparison.csv). |
| Table 6 — Stabilized results by seed | [Selected test results](results/stabilized/selected_stabilized_test_results.csv). |
| Table 7 — Three-seed fusion comparison | [Per-seed metrics](results/IEEE_models_by_seed.csv), [paired deltas](results/IEEE_paired_deltas.csv). |
| Table 8 — Class-specific F1 | [Class metrics](results/IEEE_class_metrics.csv). |
| Table 9 — Final adaptive gate diagnostics | [Seed 42](results/stabilized/gate_diagnostic_seed42.csv), [seed 123](results/stabilized/gate_diagnostic_seed123.csv), [seed 2025](results/stabilized/gate_diagnostic_seed2025.csv). |
| Figures 1–2 — Research framework and architectural comparison | Final manuscript schematics; [archived framework](figures/architecture/Fig_1_URLFusionNet_Research_Framework_VECTOR.pdf) and implementation notebook provide historical/method context. |
| Figure 3 — Three-seed test Macro-F1 | [Archived comparison plot](figures/Fig_01_Three_Model_Seed_Comparison.png). |
| Figure 4 — Per-class F1 | [Archived class F1 plot](figures/Fig_03_Per_Class_F1.png). |
| Figure 5 — Seed-42 confusion matrix | [Archived confusion matrix](figures/Fig_04_Confusion_Seed42.png). |
| Figure 6 — Gate weight mean and dispersion | [Archived gate diagnostics plot](figures/Fig_05_Gate_By_Seed.png). |
| Online Resource 1, Tables S1–S4 | [Historical evidence](results/historical_baseline/): seed-42 baseline comparisons, ablations, synthetic perturbations and efficiency. These are not matched tests of the selected stabilized model. |

The repository links identify supporting evidence or archived visualizations, not byte-identical copies of the final manuscript figures.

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

### Architecture and optimization (manuscript Section 3)

| Component | Implemented settings |
|---|---|
| Character view | Length 200; vocabulary cap 256; embedding 32; Conv1D kernels 3, 5, 7 with 48 filters each; batch normalization, GELU, global max pooling. |
| Token view | Length 40; vocabulary cap 30,000; embedding 48; learned positional embeddings; two masked attention heads with key dimension 24; attention dropout 0.10; residual feed-forward processing and masked mean pooling. |
| Shared projections | Two 96-dimensional vectors with layer normalization. |
| Adaptive gate (B2/P) | Concatenation, 48-unit GELU MLP, two-unit softmax; P initializes output kernel and bias to zero. |
| Residual classifier | Dense 192, dropout, Dense 96, residual connection, layer normalization and four-class softmax. |
| Training | AdamW, initial learning rate 0.0008, weight decay 0.0001, clipnorm 1.0, batch size 256, up to six epochs; feed-forward/residual dropout 0.20. |
| Selection | Validation Macro-F1; early-stopping patience 2; halve learning rate after one non-improving epoch, minimum 0.00001. |

For projected character and token vectors, fusion is the weighted sum `f = alpha_char * z_char + alpha_token * z_token`, where the two nonnegative weights sum to one. The stabilized training loss is class-weighted sparse categorical cross-entropy plus `0.005 * KL(alpha || [0.5, 0.5])`, averaged over the mini-batch. Inverse-frequency class weights and vocabularies are fitted on training data only. The regularizer is training-only; the inference operator remains a weighted sum. No hard positive lower bound on coefficients is imposed.

The gated-MLP, URLMoE and multi-branch mixture-of-experts architectures in the literature motivate the study but are conceptual comparators, not additional implemented baselines.

## Dataset and experimental design

- Dataset: [Malicious URLs Dataset](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset).
- Raw records: 651,191; after duplicate and conflicting-label screening: 641,113 (10,078 removed).
- Stratified URL-level train/validation/test split: 512,890 / 64,111 / 64,112 (split seed 42).
- Classes: benign, defacement, phishing, malware. Vocabulary fitting and inverse-frequency class weights use training data only.
- Training seeds: 42, 123, 2025; all comparisons use the common archived test partition.
- Original CUDA environment: Python 3.11.18, TensorFlow 2.20.0, NVIDIA RTX 3070 Ti Laptop GPU (WSL2).

### Corpus composition

| Class | Original corpus | Common test partition |
|---|---:|---:|
| Benign | 428,103 | 42,808 |
| Defacement | 96,457 | 9,531 |
| Phishing | 94,111 | 9,409 |
| Malware | 32,520 | 2,364 |
| Total | 651,191 | 64,112 |

The original class counts precede duplicate/conflicting-label screening; the test counts refer to the cleaned, stratified split. These are different denominators.

### Validation-only stabilization selection (Table 5)

| Candidate | Validation Macro-F1, mean +/- SD | Mean gate entropy | Collapsed seeds |
|---|---:|---:|---:|
| balanced_init | 0.9769 +/- 0.0007 | 0.9194 | 0 |
| balanced_kl005 (selected) | 0.9773 +/- 0.0006 | 0.9791 | 0 |

Unrounded validation means were 0.976949 and 0.977301, respectively. Selection used mean validation Macro-F1, not gate entropy. The recorded diagnostic uses up to 2,048 validation URLs per run. The small difference (about 0.035 percentage point) and absence of collapse in both candidates prevent causal attribution to KL alone.

![Archived validation candidate comparison](figures/Fig_06_Validation_Selection.png)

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

### Stabilized checkpoint performance (Table 6)

| Seed | Accuracy | Macro-F1 | Weighted-F1 | MCC |
|---|---:|---:|---:|---:|
| 42 | 0.9859 | 0.9780 | 0.9859 | 0.9724 |
| 123 | 0.9850 | 0.9777 | 0.9851 | 0.9707 |
| 2025 | 0.9836 | 0.9755 | 0.9837 | 0.9680 |

Table values are rounded to four decimals as in the manuscript. The higher-precision aggregate and paired results above are retained.

### Class-specific F1 of selected stabilized checkpoints (Table 8)

| Class | Seed 42 | Seed 123 | Seed 2025 |
|---|---:|---:|---:|
| Benign | 0.9913 | 0.9905 | 0.9897 |
| Defacement | 0.9981 | 0.9987 | 0.9976 |
| Phishing | 0.9532 | 0.9505 | 0.9463 |
| Malware | 0.9696 | 0.9711 | 0.9683 |

![Archived per-class F1 results](figures/Fig_03_Per_Class_F1.png)

### Selected test-time gate diagnostics (Table 9)

| Seed | Mean character weight | Across-URL SD | Normalized entropy | Token weight > 0.9 |
|---|---:|---:|---:|---:|
| 42 | 0.4841 | 0.1005 | 0.9687 | 0.0% |
| 123 | 0.4797 | 0.0495 | 0.9917 | 0.0% |
| 2025 | 0.4740 | 0.0814 | 0.9785 | 0.0% |

All 64,112 test URLs per seed are included. The operational collapse criterion is character-weight SD below 0.01 **or** more than 95% of token coefficients above 0.9. No selected stabilized checkpoint met this rule. Gate weights alone do not establish effective branch contributions or predictive benefit of sample-dependent weighting.

![Archived gate diagnostic comparison](figures/Fig_05_Gate_By_Seed.png)

### Phishing and residual errors

Unweighted means across the three archived runs, in percent, as reported in the manuscript:

| Metric | Original adaptive | Fixed-average | Stabilized adaptive |
|---|---:|---:|---:|
| Phishing precision | 85.82 | 93.55 | 94.13 |
| Phishing recall | 95.99 | 95.83 | 95.90 |
| Phishing F1 | 90.26 | 94.67 | 95.00 |

Phishing remains the weakest class by F1 in each stabilized run. Benign-phishing exchanges account for 80.8% to 83.6% of stabilized-run errors. The mean benign-to-any-nonbenign error rate is 3.70%, 1.24%, and 1.09%, respectively; this is not specifically the benign-to-phishing false-positive rate.

See [stabilized class metrics](results/IEEE_class_metrics.csv) and [seed-42 confusion matrix](figures/Fig_04_Confusion_Seed42.png).

![Archived seed-42 confusion matrix](figures/Fig_04_Confusion_Seed42.png)

| Error pair (stabilized) | Seed 42 | Seed 123 | Seed 2025 |
|---|---:|---:|---:|
| Benign predicted as phishing | 312 | 503 | 558 |
| Phishing predicted as benign | 416 | 299 | 305 |
| Combined share of all errors | 728/901 (80.8%) | 802/959 (83.6%) | 863/1051 (82.1%) |

Counts refer to separate runs on the same test labels, not independent pooled samples.

### Answers to the research questions

- **RQ1:** The selected stabilization mitigates the observed low-performing adaptive run; none of the three selected checkpoints meets the collapse criterion. The balanced-init-only candidate also avoided detected collapse during validation.
- **RQ2:** Mean paired Macro-F1 gain over fixed averaging is 0.001650 (0.165 percentage point), with one negative seed difference and greater across-seed SD than fixed averaging. Phishing precision improves descriptively while recall remains comparable. Superiority and equivalence are not established.
- **RQ3:** Benign–phishing exchanges dominate residual errors, while shared-domain exposure constrains independent generalization claims. Neither gate entropy nor aggregate performance establishes operational security utility.

## Scientific scope and limitations

The test partition had been consulted during earlier model development and does not represent independently blind testing. An offline audit reported in the manuscript found zero exact URL intersections, but 47,613 of 64,112 test URLs (74.27%) shared a host with training and 50,698 (79.08%) shared a registrable-domain/IP group. The latter audit used a later Public Suffix List snapshot; 420 unresolved test rows remain in the denominator. Shared groups indicate potential dependence, not demonstrated leakage or score inflation. The aggregate audit and its parsing script are retained with the research project; they are not part of the archived repository snapshot.

No independent cross-source, temporal, or domain-disjoint validation is reported. Historical baseline, ablation, perturbation and efficiency records describe earlier variants, not measurements of the selected stabilized checkpoint. Journal architectures discussed in the paper are conceptual comparators, not newly reproduced baselines. Fixed-weight inference and shuffled-weight counterfactuals are not completed experiments.

The supported contribution is a corpus-specific empirical characterization of gate stability, limited incremental utility over equal weighting, and evaluation constraints.

### Offline partition audit (manuscript Section 4.1)

| Audit measure | Test rows / denominator | Share |
|---|---:|---:|
| Shared host with training | 47,613 / 64,112 | 74.27% |
| Shared registrable-domain/IP group | 50,698 / 64,112 | 79.08% |
| Shared group: benign | 33,803 / 42,808 | 78.96% |
| Shared group: defacement | 9,502 / 9,531 | 99.70% |
| Shared group: phishing | 5,598 / 9,409 | 59.50% |
| Shared group: malware | 1,795 / 2,364 | 75.93% |

The split reconstruction used scikit-learn 1.5.1 and seed 42; offline parsing used the Public Suffix List snapshot 2026-11-23_15-54-01_UTC (ICANN and private sections) and exact IP grouping. Exact URL intersections were empty; 420 unresolved test rows remain in the all-test denominator. The aggregate audit and script are retained with the research project, not distributed in this repository. Shared groups indicate potential dependence, not demonstrated label leakage or score inflation.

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

## Manuscript authorship and disclosures

Authors, in manuscript order: Yuhefizar; Juanda Hakim Lubis; Mazlina Abdul Majid; Agus Perdana Windarto; Ronal Watrianthos.

The manuscript reports no external funding, no competing interests, and no direct involvement of human participants or animals. ChatGPT assisted manuscript drafting/revision, two schematic figures, descriptive-analysis scripting, and Springer editorial/formatting revisions. The numerical evaluation plots use archived results; no new training or inference was performed during the revision. The authors retain responsibility for the manuscript and disclosure.

The public archive excludes raw URLs and trained checkpoints. Historical pre-stabilization evidence must not be presented as robustness or deployment-efficiency evidence for the selected stabilized checkpoint.

## Citation, availability and reuse

See [CITATION.cff](CITATION.cff) for research software citation metadata. The associated manuscript has the title shown above and remains under preparation for the target journal; no publication DOI, submission, acceptance or publication status is asserted. The public repository identifies the authors. The current SN Computer Science submission package uses the author-identifying format and structured abstract required by the journal.

The repository does not redistribute raw URLs or trained weights. Obtain the dataset from its source and respect its applicable terms. Although the aggregate Kaggle metadata identifies CC0, the terms of all upstream collections have not been fully independently established. See [LICENSE_NOTICE.md](LICENSE_NOTICE.md); no software reuse license has been automatically selected.

