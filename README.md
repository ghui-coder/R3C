<div align="center">

# R³C

### Not Every Visual Deviation Is a Defect:
### Robust Unsupervised Anomaly Detection under Low-Quality Imaging

**Information Fusion · Accepted**

Hui Gao*, Yufeng Chen*, Wenlong Zhao*, Yuzhong Zhong,
Chao Huang, Chaoqin Huang, Yunkang Cao†

*Equal contribution. †Corresponding author.

[Paper](https://doi.org/10.1016/j.inffus.2026.105058)

</div>

> **Code coming soon!**
> The implementation is being organized for public release.

## 📣 News

- **2026-12-06:** Our paper was accepted by **Information Fusion**!

## 🔍 Overview

Industrial anomaly detectors may mistake imaging degradation for
product defects. We study robust unsupervised anomaly detection
under low-quality imaging and introduce:

- **IDR-Bench:** A strictly paired benchmark based on MVTec-AD
  and VisA, covering nine imaging degradation types at three
  severity levels.
- **R³C:** A training-free test-time residual calibration method
  that suppresses shared degradation responses before
  multi-level anomaly-map fusion.

R³C operates on a frozen reconstruction-based detector without
retraining or updating its parameters.

## 🧩 Framework

![Framework](assets/framework.png)

R³C estimates a shared residual subspace from an unlabeled test
batch, removes the corresponding residual projections, and
fuses the calibrated anomaly maps.

## 📊 Results

At severity S3, R³C achieves the following average improvements
across MambaAD, Dinomaly, INP-Former, and ViTAD:

| Benchmark | Δ I-AUROC | Δ P-AUROC | Δ P-AUPRO |
|---|---:|---:|---:|
| MVTec-AD-IDR | +7.5 | +3.8 | +10.9 |
| VisA-IDR | +8.5 | +3.7 | +10.1 |

All improvements are reported in percentage points.

## 💻 Code

The implementation and reproduction instructions will be
released in this repository. Stay tuned!

## 📄 Paper

**Not Every Visual Deviation Is a Defect: Robust Unsupervised
Anomaly Detection under Low-Quality Imaging**

Hui Gao, Yufeng Chen, Wenlong Zhao, Yuzhong Zhong,
Chao Huang, Chaoqin Huang, Yunkang Cao.

*Information Fusion*, accepted.

DOI: https://doi.org/10.1016/j.inffus.2026.105058

## 📧 Contact

For questions, please contact:

- Wenlong Zhao: wenlongzhao@stu.scu.edu.cn
- Yunkang Cao: caoyunkang0207@gmail.com
