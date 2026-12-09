# Evaluating the Impact of Image Downsampling on Cephalometric Image Segmentation Consistency

Group project (Tugas 1 & UTS) for **Kapita Selekta Sains Data**, odd semester 2026/2027,
Data Science Technology, Faculty of Advanced Technology and Multidiscipline, Universitas Airlangga.

**Kelompok 14, Topik 2**

| Name | NIM |
|---|---|
| Sahda Tadea Teophania | 164231018 |
| Nadra Cinta Ruth Natalia Simarmata | 164231053 |
| Indrayana Widhikartiko | 164231079 |
| Bunga Amanda Aurora | 164231098 |

## Overview

Medical images are often downsampled to save memory and computation time, but this can change the segmentation result. This project measures **how much the segmentation of 2D lateral cephalometric radiographs changes when the input image is downsampled** before segmentation.

For each of 400 radiographs:

1. Segment the preprocessed image at full resolution (reference mask).
2. Downsample the image (×2, ×4, ×8, ×16) with four interpolation methods (nearest, bilinear, bicubic, area).
3. Segment the downsampled image again, upsample the mask (nearest), and compare it with the reference.

| Variable | Levels |
|---|---|
| Segmentation | Multi-Otsu thresholding, K-Means clustering (3 classes) |
| Region | mid-density, high-density |
| Metrics | Dice (DSC), IoU (JSI), SSIM, HD95 |
| Statistics | Friedman, post-hoc Wilcoxon (Bonferroni), Wilcoxon signed-rank, Kruskal–Wallis, Spearman |

Total: 400 images × 2 methods × 4 interpolations × 4 factors × 2 regions = **25,600 records**.

The study also **replicates the protocol of Fajar et al. (2024)**, in which the masks (not the input images) are downsampled, to separate the stability of the metrics from the stability of the segmentation.

> No expert segmentation masks are available, so the reference is the full-resolution segmentation. The results describe **algorithmic consistency**, not anatomical accuracy.

## Key findings

- Mean DSC dropped from **0.989 (×2) to 0.933 (×16)**; mean HD95 rose from **1.65 to 15.63 px**. Up to ×4, consistency stayed high (DSC ≥ 0.96).
- The mid-density region is more sensitive to downsampling than the high-density region.
- Nearest-neighbor interpolation gave the lowest DSC.
- At ×16, **area interpolation ranked best by DSC but worst by HD95** (Friedman p < 0.001, ~9 px worse than bicubic). Overlap and boundary metrics should be reported together.
- Replicating Fajar et al. (2024): when masks are downsampled, DSC and IoU barely change (≤ 0.002) while SSIM changes more, consistent with the reference study. **Stable metrics do not imply stable segmentation** when the input image is downsampled.
- Multi-Otsu at ×4 ran about **16× faster** than at full resolution.

## Repository structure

```
.
├── downsampling_cephalometric.ipynb   # full experiment, analysis, and interpretation
├── requirements.txt
├── data/                              # dataset (not included, see data/README.md)
└── results/                           # tables (.csv) and figures (.png) produced by the notebook
```

## How to run

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

1. Put the dataset in `data/` (see `data/README.md`).
2. Open `downsampling_cephalometric.ipynb` and select the `.venv` kernel.
3. Run all cells. Set `QUICK_TEST = True` in the configuration cell for a quick run on 10 images per class.

The full experiment takes about 1 hour with `N_JOBS = 2`. Results are checkpointed in `results/results_raw.csv`, so an interrupted run continues where it stopped.

## Main reference

Fajar, A., Sarno, R., & Fatichah, C. (2024). Evaluating the impact of downsampling on 3D MRI images segmentation results based on similarity metrics. *Indonesian Journal of Electrical Engineering and Computer Science*, 35(3), 1590–1600. https://doi.org/10.11591/ijeecs.v35.i3.pp1590-1600

The full reference list is in the notebook (section 19) and the paper.
