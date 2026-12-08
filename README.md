# CUR-Estimator: Towards reliable missing data imputation for aero-engine degradation process

*Haoze Wu, Shisheng Zhong\*, Minghang Zhao\*, Xuyun Fu, Yongjian Zhang, Song Fu*  
*Harbin Institute of Technology*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.neucom.2025.130876-blue)](https://doi.org/10.1016/j.neucom.2025.130876)
[![Free PDF](https://img.shields.io/badge/PDF-Accepted_Manuscript-brightgreen)](https://zhao62.github.io/CUR-Estimator/CUR-Estimator-Missing-Data-Imputation-Wu-2025.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/CUR-Estimator/)
[![Journal](https://img.shields.io/badge/Neurocomputing_(Elsevier)-2025-orange)](https://doi.org/10.1016/j.neucom.2025.130876)
[![GitHub Code](https://img.shields.io/badge/GitHub-Source_Code-blue?logo=github)](https://github.com/haozewu/cur-estimator)
[![Companion Website](https://img.shields.io/badge/Website-Project_Demo-success)](https://wuhz.net/pub/cure)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Open-Access Accepted Manuscript)

* **Download Free PDF:** **[CUR-Estimator-Missing-Data-Imputation-Wu-2025.pdf](https://zhao62.github.io/CUR-Estimator/CUR-Estimator-Missing-Data-Imputation-Wu-2025.pdf)**
* **Official Code Repository:** **[https://github.com/haozewu/cur-estimator](https://github.com/haozewu/cur-estimator)** *(Complete PyTorch implementation, installation & quick start)*
* **Companion Project Website:** **[https://wuhz.net/pub/cure](https://wuhz.net/pub/cure)** *(multi-language support)*
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.neucom.2025.130876)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Neurocomputing, Vol. 651, 130876 (2025), available online at https://doi.org/10.1016/j.neucom.2025.130876. Shared for non-commercial personal academic access under a [CC BY-NC-ND](https://creativecommons.org/licenses/by-nc-nd/4.0/) license.*

---

## 💻 Open-Source Code & Companion Website

The first author has established an official code repository and an interactive project website for this work:
* 🛠️ **GitHub Code Repository:** [https://github.com/haozewu/cur-estimator](https://github.com/haozewu/cur-estimator)
* 🌐 **Companion Project Website:** [https://wuhz.net/pub/cure](https://wuhz.net/pub/cure)

---

## 🔍 Research Problem: Unequal Flight Intervals & Unreasonable Neural Imputations

In **Prognostics and Health Management (PHM)** of aero-engines, life-cycle degradation sequences are routinely incomplete due to sensor malfunctions, extreme operating limits, or intermittent recording. Applying conventional time-series imputation methods to operational aero-engine data faces two major barriers:
* **Irregular Sampling Intervals Across Missions:** Unlike equal-interval laboratory benchmarks, flight missions and individual flight stages (takeoff, climb, cruise, landing) vary in duration, causing inconsistent time intervals (`δ`) between consecutive flight samples.
* **Unreasonable Neural Outputs:** Under noisy industrial environments or extended missing segments, pure black-box neural imputers may drift outside physically plausible operating ranges, undermining downstream health assessment.

<p align="center">
  <img src="fig1.png" alt="Fig. 1. Imputation data sources for aero-engine life cycle degradation" width="80%">
</p>
<p align="center">
  <em>Fig. 1. Aero-engine life-cycle degradation data sources showing varying flight durations and irregular time intervals across missions.</em>
</p>

---

## ⚙️ Methodology Overview (CUR-Estimator)

To overcome these issues, we propose the **Constrained Unseen Recovery Estimator (CUR-Estimator)**:

<p align="center">
  <img src="fig4.png" alt="Fig. 4. Execution process of the basic module" width="82%">
</p>
<p align="center">
  <em>Fig. 4. Overall bidirectional execution and statistical-constraint training framework of CUR-Estimator.</em>
</p>

1. **Interval-Aware Temporal Imputation Network (ITIN):** A transformer-enhanced time-decay mechanism converts irregular sampling intervals (`δ`) and missing masks (`m`) into adaptive attention weights (`γ_x`, `β`), dynamically balancing historical GRU hidden states against current observations in both forward (`ITIN1`) and backward (`ITIN2`) directions.
2. **Statistical Constraint Component (PCHIP):** During training, **Piecewise Cubic Hermite Interpolating Polynomial (PCHIP)** interpolation generates smooth, shape-preserving reference bounds on the irregular timestamps.
3. **Consistency- and Constraint-Guided Loss:** By incorporating both bidirectional imputation consistency and the deviation from PCHIP outputs into the training objective, CUR-Estimator regularizes neural predictions against producing physically unreasonable values.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated across the public **C-MAPSS** aero-engine simulation dataset, a **real civil airline aero-engine** dataset, and a real-world **wind power** dataset (see full paper for detailed experiments, SNR sensitivity tests, and gap-size analyses):

Qualitative Takeaways:
* **Bounded & Reliable Imputations:** Constraining neural training with PCHIP interpolation effectively tightens error deviation boundaries and prevents extreme outlier predictions under noisy or extended missing-gap scenarios.
* **Resilience Across Varying Noise & Gap Sizes:** Incorporating self-attention-driven interval decay maintains stable imputation behavior as consecutive missing gaps widen and across diverse Signal-to-Noise Ratios (SNRs).
* **Cross-Disciplinary Applicability:** Beyond aero-engine life-cycle monitoring, this **"Irregular-Interval Attention + Statistical-Constraint Regularization"** paradigm directly applies to **wind turbines, marine propulsion, industrial IoT sensors, healthcare time series, and irregular tabular/temporal forecasting**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **RWE (IEEE TIM, 2022):** *Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
* **WPD (Advanced Engineering Informatics, 2022):** *Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks* — [Project Page & Free PDF](https://zhao62.github.io/Wavelet-Packet-Distortion/)
* **EMR (Computers in Industry, 2022):** *Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)
* **DRSN (IEEE TII, 2020):** *Deep Residual Shrinkage Networks for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/)

---

## 📝 Citation

If you find this method or paper helpful for your research, please consider citing:

```bibtex
@article{wu2025cur,
  title={CUR-Estimator: Towards reliable missing data imputation for aero-engine degradation process},
  author={Wu, Haoze and Zhong, Shisheng and Zhao, Minghang and Fu, Xuyun and Zhang, Yongjian and Fu, Song},
  journal={Neurocomputing},
  volume={651},
  pages={130876},
  year={2025},
  publisher={Elsevier},
  doi={10.1016/j.neucom.2025.130876}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Missing Data Imputation` · `Time Series Imputation` · `Aero-Engine` · `Irregular Time Intervals` · `GRU` · `Self-Attention` · `PCHIP` · `PHM`
