# PolyCycleSEE — Polyester’s Hidden Identity

**Know Your Fabric. Rethink Your Waste.**

Midterm Blueprint and final proof of concept · ITAI 1378 · Nichelle Graf

## Problem and approach

Textile recycling operators need reliable information about fiber composition. PolyCycleSEE compares RGB photographs, near-infrared/short-wave infrared reflectance measurements, and feature-level fusion for classifying textiles below or at/above an experimental 50% polyester threshold. It uses frozen MobileNetV2 visual features and linear SVM classifiers with scaling and PCA. The OpenTextile-NIR dataset was validated to 56 matched samples (42 training, 14 test).

## Results

| Model | Held-out macro F1 | Accuracy | Maximum software inference |
|---|---:|---:|---:|
| RGB | 0.4750 | 57.14% | 0.1917 s |
| NIR | 0.7143 | 78.57% | 0.0019 s |
| Fusion | 0.6500 | 71.43% | 0.1939 s |

NIR alone met the macro F1 target of 0.70. All three met the software inference target of two seconds per sample, excluding physical sensor acquisition. Fusion did not outperform NIR. With only 14 test samples, one changed prediction shifts accuracy by 7.14 percentage points. This is an exploratory proof of concept, not a production textile sorter.

## Project materials

- [Dedicated PolyCycleSEE repository (canonical project, setup, slides and demo)](https://github.com/Nichelleg/PolyCycleSEE)
- [Midterm Blueprint slides](PolyCycleSEE_Midterm_Blueprint_V4.pptx)
- [01 — First Working Demo](01_PolyCycleSEE_First_Working_Demo.ipynb)
- [02 — RGB Classification](02_PolyCycleSEE_RGB_Classification.ipynb)
- [03 — NIR Classification](03_PolyCycleSEE_NIR_Classification.ipynb)
- [04 — Multimodal Fusion](04_PolyCycleSEE_Multimodal_Fusion.ipynb) — cumulative course snapshot
- [Final presentation PDF](https://github.com/Nichelleg/PolyCycleSEE/blob/main/docs/presentation.pdf)
- [Recorded interactive demo with written explanations](https://drive.google.com/file/d/1wt6RQWeMULCahXM78v3OezJI94MJlD9Q/view?usp=drive_link)
- [Saved results](results/) · [Metrics](results/final_comparative_metrics.csv) · [Confusion matrices](results/comparative_confusion_matrices.png)

## How to run

Follow the setup steps in the dedicated project README. Download the OpenTextile-NIR RGB archive, ground-truth CSV and mean spectra CSV into the specified Google Drive data directory; open the canonical final notebook in Google Colab, mount Drive and run all cells. Section 9 contains the interactive selector. The local course notebooks are development snapshots; the dedicated repository is the source for the latest documentation and demonstration.

Portfolio documentation prepared with ChatGPT assistance from the existing project results.
