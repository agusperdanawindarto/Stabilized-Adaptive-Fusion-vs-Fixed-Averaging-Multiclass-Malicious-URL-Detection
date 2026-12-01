# Springer V2.0 manuscript-to-evidence alignment

**Manuscript:** Stabilized Adaptive Fusion versus Fixed Averaging for Multiclass Malicious URL Detection: A Multi-Seed Study

**Target journal:** Journal of Computer Virology and Hacking Techniques (Springer Nature). Manuscript under preparation; no publication or acceptance is asserted.

The archived implementation identifier is URLFusionNet. The study is retrospective and empirical. No new training, inference, ablation, benchmark or checkpoint is introduced by this documentation revision.

## Contributions and evidence

| Contribution / RQ | Evidence | Interpretation |
|---|---|---|
| C1 / RQ1 | Validation selection, seed-level metrics, gate diagnostics | Observed mitigation of a seed-dependent gate failure; KL alone is not causally isolated. |
| C2 / RQ2 | Paired Macro-F1 and class-level phishing metrics | Small positive mean gain over fixed averaging, one negative paired difference; fixed averaging has smaller SD. |
| C3 / RQ3 | Confusion matrices and separate offline domain/IP audit | Benign–phishing exchanges dominate residual errors; shared-domain exposure constrains generalization claims. |

## Table alignment

| Springer V2.0 | Evidence scope |
|---|---|
| Tables 1–3 | Related literature, raw dataset class distribution, implemented classifier |
| Table 4 | Dataset cleaning and partitions |
| Table 5 | Validation-only candidate selection |
| Tables 6–7 | Stabilized seed-level and comparative Macro-F1 metrics |
| Table 8 | Stabilized per-class F1 |
| Table 9 | Stabilized gate diagnostics |
| Supplementary Tables S1–S4 | Historical baseline, ablation, perturbation and efficiency evidence, not new stabilized-model results |

## Figure alignment

| Springer V2.0 figure | Repository evidence / related archived asset |
|---|---|
| 1 — Research framework | Shared pipeline and RQ mapping; archived framework illustration in [figures/architecture](../figures/architecture/) |
| 2 — Proposed method | [Stabilization notebook](../notebooks/01_train_stabilization.ipynb) and [experimental protocol](experimental_protocol.md) |
| 3 — Three-seed comparison | [Archived comparison plot](../figures/Fig_01_Three_Model_Seed_Comparison.png); [metrics](../results/IEEE_models_by_seed.csv) |
| 4 — Class-specific F1 | [Archived class metrics](../results/IEEE_class_metrics.csv); [related plot](../figures/Fig_03_Per_Class_F1.png) |
| 5 — Confusion matrix, seed 42 | [Archived confusion matrix plot](../figures/Fig_04_Confusion_Seed42.png) |
| 6 — Gate allocation by seed | [Archived gate plot](../figures/Fig_05_Gate_By_Seed.png) |

The revised manuscript's six figures are newly prepared from the documented pipeline and existing archived results; the repository assets linked above are historical versions, not exact copies of the revised artwork.

## Main results

| Fusion | Mean Macro-F1 | Sample SD |
|---|---:|---:|
| Original adaptive | 0.961430 | 0.024708 |
| Fixed averaging | 0.975420 | 0.000698 |
| Stabilized adaptive | 0.977070 | 0.001405 |

Mean paired difference versus fixed averaging is 0.001650 (0.165 percentage point). The illustrative across-seed 95% t interval includes zero. The fixed control is less variable. The separate offline domain audit reported in the manuscript identifies 50,698/64,112 (79.08%) test URLs sharing a registrable-domain/IP group with training; the audit's script and original data are not included in this archive. Shared groups do not establish leakage or score inflation. No external or domain-disjoint validation is reported.

## Provenance

Historical filenames and experimental data remain immutable. The prior source snapshot is commit 0c3999b2f81be0b9ea7c4a2727003b776d4569f3. The public repository is author-identifying and is not itself a double-anonymous review package. The revised manuscript and author declarations are not published here.
