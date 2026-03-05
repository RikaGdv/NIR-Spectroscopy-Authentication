# NIR Spectroscopy Authentication of Forensic Samples

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-green)

---

## Project Summary

This repository contains a data analysis workflow for using Near-Infrared (NIR) spectral data to authenticate pharmaceutical powder samples as either **Pure Reference Substances** or **Adulterated Binary Mixtures**.

The project compares two NIR instruments:
- **ASD LabSpec 4** (laboratory-grade benchtop, wide spectral range: 350–2500 nm)
- **MicroNIR Portable** (handheld device, narrow spectral range: 950–1650 nm)


**Dataset Reference:** [DOI: 10.21942/uva.21252300](https://doi.org/10.21942/uva.21252300)

---

## Key Skills & Methodologies

- **Spectral Preprocessing**
  - Standard Normal Variate (SNV)
  - Scatter correction & baseline normalization
- **Exploratory Data Analysis**
  - Principal Component Analysis (PCA)
- **Supervised Machine Learning**
  - Support Vector Machine (SVM, linear kernel and RBF kernel)
  - Random Forest (RF)
- **Model Validation**
  - 5-fold Stratified Cross-Validation
  - Hyperparameter tuning (GridSearchCV)
  - Confusion matrices
  - Precision / Recall / F1-score
  - Threshold sensitivity analysis
- **Instrument Evaluation**
  - Spectral range trimming experiment
  - Stability comparison (variance across folds)
- **Class Imbalance Handling**
  - Balanced class weights
---

## Dataset Overview

| Instrument | Samples | Features | Wavelength Range | Class Balance        |
|:---|:---|:---|:---|:---------------------|
| **ASD LabSpec 4** | 142 | 2159 | 350–2500 nm | 38% Pure, 62% Mixture|
| **MicroNIR Portable** | 178 | 133 | 950–1650 nm | 50.6% Pure, 49.4% Mixture |

**Note:** Only Sets C (Pure), N, D (Pure references), and K (Binary mixtures) were used in this analysis.

---

## Repository Structure

```text
NIR-Spectroscopy-Authentication/
│
├── data/
│   ├── K_Avg_ASD.xlsx
│   ├── K_Avg_MicroNIR.xlsx
│   ├── NCD_Avg_ASD.xlsx
│   ├── NCD_Avg_MicroNIR.xlsx
│   └── metadata.xlsx
│
├── figures/
│   ├── 01_raw_vs_SNV.png
│   ├── 02_pca_asd.png
│   ├── 02_pca_micronir.png
│   └── 03_confusion_matrix_asd.png
│   └── 03_confusion_matrix_micronir.png
│
├── NIR-Spectroscopy-Authentication.ipynb
├── README.md
└── requirements.txt
```

All code and detailed explanations are provided in the **Jupyter Notebook** [`NIR-Spectroscopy-Authentication.ipynb`](NIR-Spectroscopy-Authentication.ipynb)

---

## Analysis Workflow

### 1. Spectral Preprocessing – Standard Normal Variate (SNV)

Powder samples introduce significant light scattering due to:
- Particle size variation
- Packing density differences
- Pathlength inconsistencies

Raw spectra therefore contain baseline shifts unrelated to chemistry.

SNV transformation:
- Centers each spectrum (mean = 0)
- Scales to unit variance (std = 1)
- Reduces multiplicative scatter effects
- Preserves chemical absorption features

This ensures models learn chemical variation rather than physical artifacts.


### Raw vs SNV Spectra Example
<img src="figures/01_raw_vs_SNV.png" width="600">

---

### 2. Exploratory Analysis – Principal Component Analysis (PCA)

PCA was applied to visualize clustering structure in reduced dimensional space.

#### ASD Benchtop (350–2500 nm)
- **PC1:** 45.8% of variance
- **PC2:** 20.3% of variance
- **Combined:** 66.1% variance explained

<img src="figures/02_pca_asd.png" width="500">

Despite broad wavelength coverage, significant overlap exists between Pure and Mixture classes.

---

#### MicroNIR Portable (950–1650 nm)
- **PC1:** 70.6% of variance
- **PC2:** 15.7% of variance
- **Combined:** 86.3% variance explained

<img src="figures/02_pca_micronir.png" width="500">

Although PC1 dominates variance, clusters are heavily intertwined.

This suggests:
- High variance does not equate to strong discriminative information.
- Supervised modeling is required.

---

### 3. Supervised Classification

Two models were trained using balanced class weights:
- **Support Vector Machine (SVM)** with linear kernel
- **Random Forest (RF)** with 100 estimators

Validation approach:
- 5-fold Stratified Cross-Validation
- Hyperparameter tuning via GridSearchCV

#### Cross-Validation Results

| Instrument | SVM Accuracy | RF Accuracy | Notes                                          |
|:---|:---|:---|:-----------------------------------------------|
| **ASD Benchtop** (350–2500 nm) | **68.25% ± 7.93%** | 64.16% ± 10.45% | SVM is more stable (lower ±)                   |
| **MicroNIR Portable** (950–1650 nm) | **63.51% ± 8.03%** | 57.86% ± 8.49% | SVM outperforms RF by ~5.7%                    |
| **ASD Trimmed** (950–1650 nm) | 68.40% ± **12.28%** | 62.59% ± 18.24% | High variance shows instability on both models |

To isolate the effect of spectral range from instrument quality, the ASD spectrum was trimmed to 950–1650 nm (the MicroNIR range) and re-evaluated.

Results showed that trimming significantly increased model variance (±12.28% vs ±7.93%), confirming that the broader wavelength coverage of the ASD contributes to robustness rather than raw accuracy.

**Interpretation:**
- **SVM consistently outperforms Random Forest**
- ASD shows better stability (lower variance across folds)
- Trimming ASD to 950–1650 nm significantly increases variability (±12.28%)

This indicates that **the broader spectral range improves model robustness rather than raw accuracy.**

Cross-validation results are considered the most reliable estimate of generalization performance.

---

### 4. Hyperparameter Tuning

GridSearchCV was used to find the best SVM configuration for each instrument. The tuned model was then used for all subsequent evaluation steps.

| Instrument            | Best C | Best Kernel | Best CV Accuracy |
|:----------------------|:------:|:-----------:|:----------------:|
| **ASD Benchtop**      |  0.1   |   linear    |      73.99%      |
| **MicroNIR Portable** |   10   |     rbf     |      64.08%      |

#### Default vs Tuned SVM (Test Set)

| Instrument            | Default Accuracy | Tuned Accuracy | Improvement |
|:----------------------|:----------------:|:--------------:|:-----------:|
| **ASD Benchtop**      |      93.02%      |     97.67%     |   +4.65%    |
| **MicroNIR Portable** |      81.48%      |     88.89%     |   +7.41%    |

The large improvement on the test set compared to cross-validation suggests sampling variance due to small dataset size. Cross-validation results are therefore considered the more reliable estimate of true generalization performance.

---

### 5. Detailed Performance Metrics (Tuned SVM, Test Set)

After hyperparameter tuning, the SVM models show exceptional ability to identify falsified mixtures on unseen test data.

#### ASD SVM Performance

| Class | Precision | Recall | F1-Score | Support |
|:---|:---:|:---:|:---:|:---:|
| **Pure** | 1.00 | 0.94 | 0.97 | 16 |
| **Mixture** | 0.96 | 1.00 | 0.98 | 27 |
| **Overall Accuracy** | — | — | — | **0.98** (43 samples) |

**Key Metrics:**
- **Fake Detection Rate:** 100% (27 out of 27 fakes correctly caught)
- **False Negatives:** 0
- **False Positives:** 1
- **Overall Accuracy on Test Set:** 98%

Good for laboratory verification. Reliable for identifying both authentic and counterfeit samples.

---

#### MicroNIR SVM Performance

| Class | Precision | Recall | F1-Score | Support |
|:---|:---:|:---:|:---:|:---:|
| **Pure** | 1.00 | 0.78 | 0.88 | 27 |
| **Mixture** | 0.82 | 1.00 | 0.90 | 27 |
| **Overall Accuracy** | — | — | — | **0.89** (54 samples) |

**Key Metrics:**
- **Fake Detection Rate:** 100% (catches all counterfeits)
- **False Negatives:** 0
- **False Positives:** 6
- **Overall Accuracy on Test Set:** 89%

Effective  for catching fakes, but high false alarms. Best used as a field screening tool with confirmation by ASD.

---

### 6. Confusion Matrices

#### ASD SVM vs Random Forest

<img src="figures/03_confusion_matrix_asd.png" width="600">

- **SVM:** 15 Pure correct, 27 Mixture correct, 0 fakes slipped through, 1 genuine flagged
- **Random Forest:** 15 Pure correct, 26 Mixture correct, 1 fake slipped through, 1 genuine flagged


#### MicroNIR SVM vs Random Forest

<img src="figures/03_confusion_matrix_micronir.png" width="600">

- **SVM:** 21 Pure correct, 27 Mixture correct, 0 fakes slipped through, 6 genuine flagged
- **Random Forest:**  21 Pure correct, 27 Mixture correct, 0 fakes slipped through, 6 genuine flagged

---

### 7. Threshold Optimization

Instead of using the default 0.5 probability threshold, the optimal threshold was found by maximizing the F1-score on the precision-recall curve.

This is crucial for pharmaceutical authentication because **missing a fake is worse than falsely flagging a genuine product.**

For the ASD, the model already performs optimally at the default threshold. For the MicroNIR, threshold optimization reduces false alarms from 6 to 3 while maintaining perfect fake detection, a meaningful improvement for field screening.

### Threshold Optimization Summary

| Instrument | Threshold | Accuracy | Fake Detection Rate (Recall – Mixture) | Fake Confirmation Rate (Precision – Mixture) | Fakes Missed | Genuine Flagged |
|:------------|:---------:|:---------:|:----------------------------------------:|:--------------------------------------------:|:------------:|:----------------:|
| **ASD – Default** |   0.500   | 97.67% | 100% | 96.43% | 0 | 1 |
| **ASD – Optimized** |   0.714   | 97.67% | 100% | 96.43% | 0 | 1 |
| **MicroNIR – Default** |   0.500   | 88.89% | 100% | 81.82% | 0 | 6 |
| **MicroNIR – Optimized** |   0.671   | 94.44% | 100% | 90.00% | 0 | 3 |

---

## Conclusions

1. **Preprocessing is critical in NIR analysis.**

Applying SNV effectively reduced scattering effects and allowed models to focus on chemical information rather than physical variability.

2. **Linear SVM performs best for high-dimensional spectral data.**

The model handles collinear wavelengths well and provides stable discrimination between authentic and adulterated samples across both instruments.

3. **Instrument trade-offs are application-dependent.**

The ASD benchtop system provides greater stability and is better suited for confirmatory laboratory analysis. The MicroNIR portable device achieves perfect fake detection (100% recall) but at the cost of a high false alarm rate, making it most appropriate as a field screening tool.

4. **Spectral range contributes to robustness rather than raw accuracy.**

Trimming the ASD spectrum to match the MicroNIR range reduced model stability significantly, suggesting that broader wavelength coverage improves confidence rather than overall accuracy.

5. **Threshold optimization adds practical value.**

The default 0.5 threshold is already optimal for the ASD. For the MicroNIR, tuning the threshold to 0.671 reduced false alarms by 50% while maintaining perfect fake detection, which is a meaningful improvement for a field screening context.

---