# DGSAN: DIP-Guided Gated Attention for Acanthamoeba Keratitis Classification from IVCM Images


## Abstract

Acanthamoeba keratitis (AK) is a rare but sight-threatening corneal infection that is frequently misdiagnosed as fungal or bacterial keratitis in its early stages. In vivo confocal microscopy (IVCM) can reveal the double-walled cysts that characterise AK, but reading these scans requires an experienced examiner.

We present **DGSAN** (DIP-Guided Gated Attention Network), which pairs a classical digital image processing (DIP) step, cyst-candidate detection with the Hough Circle Transform, with a ResNet-50 classifier through learned attention gates at three network depths. DGSAN is compared with a CNN-only baseline and a static-fusion baseline under an identical stratified 5-fold cross-validation protocol on 3,018 IVCM images from four classes: AK, fungal keratitis (FK), non-specific keratitis (NSK) and healthy.

DGSAN reached **96.36% ± 1.01% accuracy** and the **highest macro-F1 of the three variants (93.53% ± 1.73%)**. It was statistically comparable to the CNN-only baseline and outperformed static fusion on all five folds (paired t-test p = 0.004 for accuracy). NSK, the smallest class, accounts for most of the remaining errors.

## Introduction

AK is caused by a free-living amoeba and is strongly associated with contact-lens wear, exposure to contaminated water, and corneal trauma. Its early signs overlap with those of fungal and bacterial keratitis, but standard antimicrobial drugs do not work against it. A missed or delayed diagnosis therefore leads directly to worse visual outcomes.

Corneal scraping followed by culture is invasive and slow, and it can miss the infection when cysts are sparse. IVCM is fast and non-invasive and can show the cysts directly, but its interpretation depends on specialist expertise that many clinics lack.

Most deep learning work on keratitis learns attention purely from data, without tying it to the structure a clinician actually looks for. Segmentation methods localise biomarkers well but do not turn that localisation into a diagnosis. DGSAN sits between the two approaches: a lightweight, training-free circle detector marks cyst-like structures, and learned gates decide how strongly the network should use this signal at each depth.

**Contributions**

- A DIP-guided attention-gating mechanism that injects Hough-based cyst localisation into a CNN classifier for AK differential diagnosis.
- A controlled three-way ablation (CNN-only, static DIP fusion, gated DGSAN) evaluated with stratified 5-fold cross-validation and paired significance tests.
- An interpretability analysis of the learned gate values at each stage, tested with the Kruskal–Wallis test.

## Literature Survey

The five works from our literature review that are most relevant to DGSAN, in ascending order of publication year:

| S. No | Authors | Paper Title | Year | Journal | Methodology | Dataset & Accuracy | Observations | Future Work / Limitations |
|---|---|---|---|---|---|---|---|---|
| 1 | Liu et al. | [Automatic diagnosis of fungal keratitis using data augmentation and image fusion with deep convolutional neural network](https://pubmed.ncbi.nlm.nih.gov/31421868/) | 2020 | Computer Methods and Programs in Biomedicine (Elsevier) | • Heavy geometric and photometric augmentation of a small image set.<br>• Image-fusion step combines multiple views before classification.<br>• AlexNet and VGGNet classifiers compared. | • Confocal microscopy images, class-imbalanced then augmented.<br>• Accuracy reported up to 99.95%.<br>• Binary fungal-keratitis task. | • Fusion before classification improves class separability.<br>• Near-perfect scores largely reflect augmentation on a small imbalanced set.<br>• Shows how easily IVCM benchmarks can be over-fitted. | • Metrics computed after augmentation risk optimistic bias from near-duplicate images across splits.<br>• Task remains binary; no AK class.<br>• Motivates our fold-level stratification with augmentation confined to training folds. |
| 2 | Loo et al. | [Open-Source Automatic Segmentation of Ocular Structures and Biomarkers of Microbial Keratitis on Slit-Lamp Photography Images Using Deep Learning](https://ieeexplore.ieee.org/document/9050902/) | 2021 | IEEE Journal of Biomedical and Health Informatics | • SLIT-Net: modified Mask R-CNN with ResNet-50 and FPN.<br>• Combined Hausdorff–Dice loss for boundary-sensitive segmentation.<br>• Segments ocular structures and microbial-keratitis biomarkers. | • 133 eyes from two clinical sites (Michigan and Aravind).<br>• Dice similarity 0.62–0.95 across regions of interest.<br>• Open-source release. | • Localisation is reliable for large regions and markedly weaker for small ones.<br>• Segmentation quality varies between the two sites and imaging setups.<br>• Spatial localisation is learnable even from small clinical datasets. | • Delineates lesions but assigns no causative organism.<br>• Slit-lamp input caps achievable specificity.<br>• Authors propose coupling segmentation output with downstream classification — the direction our gated heatmap takes. |
| 3 | Liang et al. | [A Structure-Aware Convolutional Neural Network for Automatic Diagnosis of Fungal Keratitis with In Vivo Confocal Microscopy Images](https://link.springer.com/article/10.1007/s10278-021-00549-9) | 2023 | Journal of Digital Imaging (Springer) | • Structure-aware CNN designed around filamentous morphology.<br>• Feature extraction tuned to fine hyphal patterns in IVCM images.<br>• Binary fungal-versus-normal classification. | • Institutional IVCM image collection.<br>• Reported improved reliability over conventional CNN baselines.<br>• Single-centre data, no public release. | • Encoding hyphal structure explicitly beats generic CNN features on IVCM input.<br>• Direct evidence that a morphology prior helps on this modality.<br>• Motivates supplying a cyst-shaped prior for Acanthamoeba. | • Binary formulation excludes Acanthamoeba entirely.<br>• The structural prior is fixed to filaments and does not transfer to cyst morphology.<br>• Multi-class extension and external validation left as future work. |
| 4 | Susila and Kavitha | [A deep convolutional neural network-based keratitis detection and classification approach (KeraNet)](https://link.springer.com/article/10.1007/s11042-025-20714-4) | 2025 | Multimedia Tools and Applications (Springer) | • KeraNet combines spatial and channel attention in one block.<br>• Hierarchical dense residual blocks for multi-scale feature reuse.<br>• Deformable convolutions adapt the sampling grid to lesion shape. | • Multiple public keratitis benchmark datasets.<br>• 98.4% balanced accuracy; 98.7% sensitivity.<br>• Balanced accuracy reported to counter class imbalance. | • Channel plus spatial attention with deformable sampling raises sensitivity sharply.<br>• Balanced accuracy close to raw accuracy suggests imbalance is handled well on curated data.<br>• Shape-adaptive sampling matters more than network depth. | • High parameter count; unclear behaviour on noisy clinical acquisitions.<br>• Trained and tested on curated public benchmarks only.<br>• No explainability analysis and no clinical validation reported. |
| 5 | Ramos et al. | [CAJU: Convolutional Attentive Joints Units for Infectious Keratitis in In Vivo Confocal Microscopy Image Classification](https://ieeexplore.ieee.org/document/11414066) | 2026 | IEEE Access | • Two CNN streams — DenseNet-161 and ResNet-101 — extract features from the same IVCM image in parallel.<br>• Convolutional Attentive Joints Units fuse the streams with transformer-inspired self-attention.<br>• Four-way softmax head; transfer learning from ImageNet with full fine-tuning. | • IVCM-Keratitis dataset; 2,155 images retained after quality filtering.<br>• Four classes: AK, FK, NSK, healthy.<br>• 97.13% accuracy · 96.22% precision · 96.03% F1. | • Attention fusion of two backbones beats either single CNN on four-class IVCM input.<br>• Largest gains appear on AK versus NSK, the pair clinicians confuse most.<br>• Confirms IVCM carries enough cellular signal for organism-level labels. | • Single-source dataset with no external or multi-centre validation.<br>• Two full backbones make inference expensive for bedside hardware.<br>• Attention is learned end-to-end with no clinical prior. |

**Research gap:** no reviewed study (i) targets AK with a domain-based structural prior, (ii) connects localisation to classification through attention gating, or (iii) runs a controlled ablation to measure what DIP-guided attention adds over CNN-only and naive-fusion baselines.

## Methodology

### Dataset

Public IVCM-Keratitis dataset: <https://doi.org/10.6084/m9.figshare.19838083.v2>

The original publication reports 4,001 images, but the Figshare archive contains 3,021. Three corrupted Healthy images were removed.

| Class | Images |
|---|---|
| AK | 1,391 |
| FK | 863 |
| NSK | 231 |
| Healthy | 533 |
| **Total** | **3,018** |

**Sample IVCM images per class**

<table>
<tr><td align="center"><img src="images/sample_ak.png" width="380"><br><sub><b>Acanthamoeba keratitis (AK)</b></sub></td><td align="center"><img src="images/sample_fk.png" width="380"><br><sub><b>Fungal keratitis (FK)</b></sub></td></tr>
<tr><td align="center"><img src="images/sample_nsk.png" width="380"><br><sub><b>Non-specific keratitis (NSK)</b></sub></td><td align="center"><img src="images/sample_healthy.png" width="380"><br><sub><b>Healthy cornea</b></sub></td></tr>
</table>

**How the classes differ in IVCM**

Each image is a single grayscale confocal scan of the cornea (768 × 576 px). Its label comes from the patient's official clinical diagnosis, not from image review alone.

| Class | What it looks like in IVCM | How it is told apart |
|---|---|---|
| **AK** | Bright, round, double-walled cysts, often scattered or in small clusters | The round cysts are the key marker. DGSAN's Hough circle detector is designed to find exactly these. |
| **FK** | Long, thin, branching bright lines (fungal hyphae) | Line-shaped rather than round, so it produces few circle candidates. |
| **NSK** | Bright inflammatory cells and irregular tissue, with no organism-specific structure | Identified mainly by the absence of cysts or hyphae. Small bright cells can resemble cysts or blend with FK, so it is the hardest class. |
| **Healthy** | Regular epithelial cell pattern and visible corneal nerves, without cysts or hyphae | A regular, organised pattern with no pathogen structures. |

### DIP cyst-candidate heatmap

1. Grayscale conversion, CLAHE (clip limit 2.0, 8 × 8 tiles) and a 3 × 3 median filter.
2. Hough Circle Transform: radius 3–15 px, minimum centre distance 15 px, `param1 = 50`, `param2 = 20`.
3. Ring–centre contrast filter: keep circles with a contrast of at least 8 intensity units.
4. A Gaussian (σ = radius) at each kept circle gives a heatmap `H` in [0, 1].

`param2 = 20` was chosen from a sweep on a sample AK image (10 → 206 circles, 15 → 183, 20 → 34, 25 → 0). Heatmaps are computed once and cached.

<table><tr><td align="center"><img src="images/sweep_param2_10.png" width="200"><br><sub>param2 = 10 (206 circles)</sub></td><td align="center"><img src="images/sweep_param2_15.png" width="200"><br><sub>param2 = 15 (183)</sub></td><td align="center"><img src="images/sweep_param2_20.png" width="200"><br><sub>param2 = 20 (34)</sub></td><td align="center"><img src="images/sweep_param2_25.png" width="200"><br><sub>param2 = 25 (0)</sub></td></tr></table>

*Effect of the Hough accumulator threshold (param2) on the number of cyst candidates detected on a sample AK image.*

<table><tr><td align="center"><img src="images/dip_raw.png" width="260"><br><sub>Raw IVCM image</sub></td><td align="center"><img src="images/dip_filtered_circles.png" width="260"><br><sub>Filtered circles (n = 55)</sub></td><td align="center"><img src="images/dip_heatmap_overlay.png" width="260"><br><sub>Heatmap overlay</sub></td></tr></table>

*DIP cyst-candidate heatmap generation on an AK image.*

### Training and evaluation

| Setting | Value |
|---|---|
| Data split | Stratified 5-fold cross-validation (about 1,961 train / 453 validation / 604 test images per fold) |
| Input size, batch size | 224 × 224, 64 |
| Optimiser | Adam, learning rate 1e-4, ReduceLROnPlateau (factor 0.5, patience 3) |
| Loss | Cross-entropy with inverse-frequency class weights |
| Epochs | Up to 15, early stopping with patience 5 on validation macro-F1 |
| Augmentation (training only) | Horizontal flip, rotation up to ±15°, brightness and contrast ±20% |
| Metrics | Accuracy, macro-F1, per-class precision and recall, one-vs-rest ROC-AUC |
| Statistics | Paired t-test and Wilcoxon signed-rank test across folds; Kruskal–Wallis test on gate values |
| Hardware | Kaggle, NVIDIA Tesla T4; 15 runs in about 3 hours |

## DGSAN Model Architecture and Framework

<p align="center"><img src="images/dgsan_framework.png" alt="DGSAN framework" width="380"></p>

<p align="center"><em>Figure 1: Overall DGSAN framework.</em></p>

<p align="center"><img src="images/dgsan_architecture.png" alt="DGSAN architecture" width="100%"></p>

<p align="center"><em>Figure 2: DGSAN model architecture.</em></p>

All three variants use the same ImageNet-pretrained ResNet-50 and the same training loop.

| Variant | DIP information used | How it is used |
|---|---|---|
| **Baseline A** | None | Plain ResNet-50 |
| **Baseline B** | Two scalars: candidate density and mean nearest-neighbour distance | Concatenated to the pooled features before the classifier |
| **DGSAN** | Full spatial heatmap `H` | Injected through gates after `layer2`, `layer3` and `layer4` |

DGSAN forward pass:

```
Input (224 × 224) → Stem → layer1
                  → layer2 (512 ch, 28 × 28)   → Gate 2
                  → layer3 (1024 ch, 14 × 14)  → Gate 3
                  → layer4 (2048 ch, 7 × 7)    → Gate 4
                  → Global average pooling → FC → AK / FK / NSK / Healthy
```

Each gate:

```
g  = sigmoid(Conv1x1(GlobalAvgPool(F)))
F' = F + g ⊙ H ⊙ F
```

`F` is the stage's feature map, `H` is the heatmap resized to the same size, and `g` holds one gate value per channel. Because the update is residual, the gate can never remove information the backbone has already extracted.

## Results and Discussion

### Cross-validation results (mean ± SD over 5 folds)

| Model | Accuracy (%) | Macro-F1 (%) | Macro AUC |
|---|---|---|---|
| Baseline A (CNN-only) | **96.46 ± 0.95** | 93.29 ± 1.93 | 0.992 |
| Baseline B (static DIP fusion) | 95.63 ± 1.23 | 91.94 ± 2.67 | 0.991 |
| **DGSAN (gated attention)** | 96.36 ± 1.01 | **93.53 ± 1.73** | 0.991 |

### Paired significance tests (DGSAN vs. baselines)

| Comparison | Mean difference | t-test p | Wilcoxon p | Folds won |
|---|---|---|---|---|
| vs. A, accuracy | −0.10 pp | 0.727 | 0.750 | 1 of 5 (2 ties) |
| vs. A, macro-F1 | +0.24 pp | 0.661 | 0.625 | 3 of 5 |
| vs. B, accuracy | +0.73 pp | **0.004** | 0.0625* | 5 of 5 |
| vs. B, macro-F1 | +1.59 pp | **0.037** | 0.0625* | 5 of 5 |

\* With 5 folds, 0.0625 is the smallest p-value a two-sided Wilcoxon test can give.

### Per-class recall (%)

| Class | Baseline A | Baseline B | DGSAN |
|---|---|---|---|
| AK | 99.0 | 97.8 | 98.7 |
| FK | 96.6 | 96.0 | 96.1 |
| NSK | 76.2 | 73.6 | **78.8** |
| Healthy | 98.3 | 99.1 | 98.3 |

### ROC curves (pooled out-of-fold predictions, n = 3,018)

<table><tr><td align="center"><img src="images/roc_baseline_a.png" width="270"><br><sub>Baseline A</sub></td><td align="center"><img src="images/roc_baseline_b.png" width="270"><br><sub>Baseline B</sub></td><td align="center"><img src="images/roc_dgsan.png" width="270"><br><sub>DGSAN</sub></td></tr></table>

*One-vs-rest ROC curves per class. Macro AUC is nearly identical across the three variants (0.991–0.992); NSK has the lowest AUC for every model.*

### Confusion matrices (best DGSAN test fold, n = 603)

<table><tr><td align="center"><img src="images/cm_baseline_a.png" width="260"><br><sub>Baseline A</sub></td><td align="center"><img src="images/cm_baseline_b.png" width="260"><br><sub>Baseline B</sub></td><td align="center"><img src="images/cm_dgsan.png" width="260"><br><sub>DGSAN</sub></td></tr></table>

*NSK has the most errors in all three variants and is most often confused with FK.*

### Learned gate values by class (best DGSAN test fold, n = 603)

<table><tr><td align="center"><img src="images/gate2_by_class.png" width="270"><br><sub>Gate 2 (layer2, 512 ch)</sub></td><td align="center"><img src="images/gate3_by_class.png" width="270"><br><sub>Gate 3 (layer3, 1024 ch)</sub></td><td align="center"><img src="images/gate4_by_class.png" width="270"><br><sub>Gate 4 (layer4, 2048 ch)</sub></td></tr></table>

*Gates 2 and 3 stay near neutral for every class; Gate 4 is higher (0.56–0.64) and varies modestly by class. Note the different, zoomed y-axis ranges.*

### Discussion

- **Best macro-F1, comparable to a strong CNN.** DGSAN reaches the highest macro-F1, with the lowest fold-to-fold variation in macro-F1, and is statistically comparable to plain ResNet-50. A pretrained ResNet-50 may already learn to attend to small circular structures, which leaves little room for gains on AK.
- **How the prior is fused matters.** The same DIP information beats static fusion on all five folds only when it is injected spatially through gates. Reduced to two scalars, it slightly hurts performance.
- **Gate behaviour.** Gates 2 and 3 stay near neutral (≈0.48 and ≈0.46) for every class. Gate 4 is higher (0.56–0.64) and varies modestly by class, so the network relies on the prior mainly at its deepest stage.
- **NSK is the main source of errors.** Every model performs worst on NSK, the smallest and most heterogeneous class, which is most often confused with FK. DGSAN gives the best NSK recall (78.8%).
- **Limitations.** The split is by image because the dataset has no patient IDs, only one public dataset was used, the Hough threshold was tuned on a single image, and each fold was trained once.

**Future work:** handle the NSK class imbalance (class-balanced sampling, focal loss), add gate-only control experiments (uniform or shuffled heatmaps), and evaluate with patient-level splits on multi-centre data.
