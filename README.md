# ISPY2-Breast-MultimodalAI

**ISPY2-Breast-MultimodalAI** is a reproducible benchmark for **baseline prediction of pathologic complete response (pCR)** in breast cancer, integrating **dynamic contrast-enhanced MRI (DCE-MRI)** and **clinical variables** from the **I-SPY2 trial**.

The project focuses on the **clinically relevant pre-treatment scenario (baseline / T0)** and benchmarks **unimodal and multimodal learning approaches** under a consistent evaluation protocol.

---

## Motivation

Pathologic complete response (pCR) after neoadjuvant therapy is a strong prognostic marker in breast cancer. Accurate prediction of pCR at baseline could support treatment planning and patient stratification; however, predictive performance varies widely across imaging-only and multimodal approaches.

In practice, clinical variables often provide strong baseline performance, and it remains unclear how much additional value imaging-based deep learning models contribute when evaluated rigorously at the patient level.

Key question: How much additional predictive value does baseline DCE-MRI provide beyond established clinical features for pCR prediction?
<p align="center">
<img src="assets/clinical_context.png" width="700px">
</p>

This repository provides:

- a **clean and reproducible benchmark** on I-SPY2,
- **standardized train/validation/test splits**,
- strong **unimodal baselines**, and
- a **transparent multimodal fusion strategy**.

---

## Task Definition

### Primary task
Binary classification of **pathologic complete response (pCR)**:

> *Given baseline (pre-treatment) data, will the patient achieve pCR after neoadjuvant therapy?*

### Inputs (baseline only)

- **Imaging**: Baseline DCE-MRI  
  - Pre-contrast  
  - Early post-contrast  
  - Late post-contrast  
- **Clinical variables**: age, menopausal status, baseline tumor volume (`tum_vol`), HR status, HER2 status and triple-negative status (`TripleNeg`), as used in `A2_clinical_lr.ipynb`, `B1` and `B2`

### Output
- pCR (responder vs non-responder)

Longitudinal imaging and post-treatment information are **not used**.

---

## Dataset

The experiments in this repository use the **BreastDCEDL-ISPY2** dataset, a standardized deep learning-ready dataset derived from the I-SPY2 clinical trial. It provides baseline DCE-MRI scans, tumor segmentations, harmonized clinical variables, and predefined train/validation/test splits for reproducible machine learning research.

### MRI Data

The imaging component includes:

- Baseline (T0) DCE-MRI scans
- Three contrast phases:
  - Pre-contrast
  - Early post-contrast
  - Late post-contrast
- Tumor segmentation masks
- Official train/validation/test splits
<p align="center">
<img src="assets/exp_pipeline.png" width="700px">
</p>

### Clinical Data

Baseline clinicopathologic variables include:

- Age
- Menopause status
- Race
- HR status
- HER2 status
- Molecular subtype indicators
- Pathologic complete response (pCR)

### Data Access

The original MRI and clinical data are **not redistributed** with this repository.

They can be obtained from:

- **BreastDCEDL GitHub**  
  https://github.com/naomifridman/BreastDCEDL

- **The Cancer Imaging Archive (TCIA)**  
  https://www.cancerimagingarchive.net/analysis-result/breastdcedl_ispy2/

- **Zenodo (version used in this work)**  
  https://zenodo.org/records/17274053  
  Files used: `spy2_crop_min_dce.tar.gz` (DCE-MRI, ~12.3 GB) and `spy2_crop_min_mask.tar.gz` (tumor masks, ~46 MB).

### Expected local layout

Large files (imaging data, trained weights, embeddings) are **not tracked in git**. After downloading and extracting, the code expects:

```text
ISPY2-Breast-MultimodalAI/
├── BreastDCEDL_ISPY2_min_crop/
│   ├── dce/      # contents of spy2_crop_min_dce.tar.gz
│   └── mask/     # contents of spy2_crop_min_mask.tar.gz
├── metadata/BreastDCEDL_metadata_min_crop.csv
└── results/      # created by the notebooks (model weights, embeddings)
```

Users should follow the corresponding data access policies and cite the original dataset publications when using these data.

---

## MRI Representation (2.5D)

Each patient is represented using a **2.5D multi-phase strategy**:

- Central tumor slice determined using provided mask metadata
- Axial slices: \( z-1, z, z+1 \)
- Each slice contains 3 DCE phases

This results in a **9-channel input tensor** of shape: (9, H, W)
<p align="center">
<img src="assets/mri_representation.png" width="700px">
</p>

---

## Models

### Unimodal MRI (CNN)
- 2D convolutional neural network
- Four convolutional blocks with ReLU and max pooling
- Global average pooling
- Fully connected head producing a single logit
- Binary cross-entropy with logits loss
- Early stopping based on validation AUROC

### Clinical-only baseline
- Logistic regression
- Baseline clinical variables only
- Class imbalance handled via class weighting

### Multimodal models
Two fusion strategies are evaluated:

**Feature-level (early) fusion**
- MRI CNN used as a **fixed feature extractor**
- 256-dimensional MRI embedding extracted after global average pooling
- MRI embedding concatenated with standardized clinical features
- Logistic regression (L2, class-weighted) trained on fused features
- Evaluated with supervised (B1) and SSL (B2) MRI embeddings

**Decision-level (late) fusion**
- Weighted average of the clinical and MRI model probabilities:  
  \( p_{final} = \alpha\, p_{clin} + (1-\alpha)\, p_{img} \)
- \( \alpha \) optimized on the validation set to maximize AUROC (optimal \( \alpha = 0.17 \))
<p align="center">
<img src="assets/models.png" width="700px">
</p>
---

## Training and Evaluation

- Optimizer: Adam (CNN)
- Learning rate: \(1 \times 10^{-4}\)
- Batch size: 8
- Up to 60 epochs; best checkpoint selected by validation AUROC
- Learning rate scheduling: ReduceLROnPlateau (monitors validation AUROC, halves LR after 10 stagnant epochs)
- Class imbalance: `pos_weight = N_neg / N_pos` in BCEWithLogitsLoss

### Evaluation
- Metric: **AUROC**, complemented by precision, recall and F1 for the pCR-positive class and specificity
- Evaluation performed at the **patient level**
- Final results reported on the predefined held-out test set
- 95% confidence intervals for AUROC: Hanley & McNeil
- Imaging-only models: 99 test patients; clinical-only and multimodal models: 96 test patients with complete clinical data (30 pCR, 66 non-pCR)
<p align="center">
<img src="assets/dataset_split.png" width="700px">
</p>
---

## Results (held-out test set)

Results as reported in the CBMS 2026 paper (Table II).

| Model                                  | AUROC (95% CI)     | Precision | Recall | F1   | Specificity |
|----------------------------------------|--------------------|-----------|--------|------|-------------|
| MRI-only CNN (no SSL)                  | 0.623 (0.50–0.75)  | N/A*      | 0.00   | 0.00 | 1.00        |
| MRI-only CNN (SSL)                     | 0.582 (0.46–0.70)  | 0.44      | 0.22   | 0.29 | 0.87        |
| Clinical-only (Logistic Regression)    | 0.733 (0.62–0.85)  | 0.83      | 0.17   | 0.28 | 0.98        |
| Early fusion (no SSL)                  | 0.725 (0.61–0.84)  | 0.47      | 0.73   | 0.57 | 0.62        |
| Early fusion (SSL)                     | 0.705              | 0.44      | 0.67   | 0.53 | 0.62        |
| Decision-level fusion                  | 0.712 (0.59–0.83)  | 0.49      | 0.63   | 0.55 | 0.70        |

Precision, recall and F1 refer to the pCR-positive class at a 0.5 threshold; specificity refers to the non-pCR class.  
\*Precision undefined (no positive predictions).

---

## Repository Structure
```text
ISPY2-Breast-MultimodalAI/
│
├── A1_mri_cnn.ipynb          # Trains and evaluates the supervised MRI-only CNN baseline.
├── A2_clinical_lr.ipynb      # Benchmarks classical machine learning models using clinical variables.
├── ssl.ipynb                 # SimCLR self-supervised pretraining of the MRI encoder.
├── B1_multimodal.ipynb       # Feature-level fusion with supervised MRI embeddings + clinical features.
├── B2_multimodal.ipynb       # Feature-level fusion with SSL MRI embeddings, and decision-level fusion (alpha-weighted).
│
├── dataloader.py             # PyTorch data loading utilities for training, validation, and testing.
├── encoder.py                # CNN encoder and SimCLR self-supervised learning components.
├── ionifti.py                # Utilities for loading and processing NIfTI MRI volumes.
├── mri_cnn_model.py          # Definition of the supervised 2.5D CNN architecture for pCR prediction.
├── mri_dataset.py            # Dataset class for constructing 9-channel MRI inputs from DCE-MRI.
├── transformations.py        # MRI preprocessing and data augmentation pipeline.
│
├── requirements.txt          # Python dependencies.
├── README.md                 # Project overview, methodology, and reproducibility instructions.
├── LICENSE                   # License information.
└── .gitignore                # Files and directories excluded from version control.
```

---

## Reproducibility

All experiments were run using fixed data splits and deterministic preprocessing.  
Raw imaging and clinical data are **not redistributed** due to data usage agreements.

This repository provides scripts and notebooks required to reproduce all reported results from the original data sources.

---
## Citation

If you use this code, please cite:

Sánchez-Cárdenas I-T, Cardenas M-I, Urquiza J.
**Predicting Pathologic Complete Response in Breast Cancer: A Multimodal Benchmark Using Baseline DCE-MRI and Clinical Data.**
2026 IEEE 39th International Symposium on Computer-Based Medical Systems (CBMS), pp. 449–454.
https://doi.org/10.1109/CBMS69103.2026.00095

---
## References

1. Fridman N, Solway B, Fridman T, Barnea I, Goldstein A.
   **BreastDCEDL: A standardized deep learning-ready breast DCE-MRI dataset of 2,070 patients.**
   Scientific Data (2026).
   https://doi.org/10.1038/s41597-026-06589-6

2. Fridman N, Goldstein A.
   **Curated, Segmented, and Deep Learning-Optimized I-SPY2 MRI Dataset for Prediction of pCR, HR, and HER2 Status (BreastDCEDL-ISPY2).**
   The Cancer Imaging Archive (TCIA), 2025.
   https://doi.org/10.7937/42WQ-TH78

## License and Disclaimer

This repository is provided for research and educational purposes only.  
The authors are not responsible for clinical use or interpretation of the results.
