# L02 — Image Processing Fundamentals

**ITAI 1378 · Computer Vision for AI · Fall 2026 · Nichelle Graf**

## Objective

Explore how pixel-level operations change photographs and prepare images for computer vision.

## Approach

OpenCV, NumPy and Matplotlib: color conversion, resizing, Gaussian blur, Canny edges, thresholding, masking, arithmetic, geometric transforms, histogram equalization and CLAHE.

## Results

The original image was 2752 × 5312 pixels; the resize experiment produced 500 × 500 pixels. Gaussian smoothing changed the edge detail retained; CLAHE preserved local detail in uneven lighting more naturally than global equalization according to the reflection. The results are visual comparisons, not classification metrics.

## How to run or review

Open the notebook in Google Colab; upload a JPEG named `image.jpeg` when prompted (or update the filename in the read cell). Run from top to bottom. The exact original input file is not in this repository; saved figures remain available.

## Lab materials

- [Completed notebook](L02_Image_Processing.ipynb)
- [Reflection journal](J02_Graf_Nichelle_ITAI1378%20%281%29.pdf)

## Saved results

- [original_display.png](results/original_display.png) — saved notebook cell 10 (1-based position).
- [gaussian_canny.png](results/gaussian_canny.png) — saved notebook cell 21 (1-based position).
- [region_of_interest_mask.png](results/region_of_interest_mask.png) — saved notebook cell 40 (1-based position).
- [histogram_comparison.png](results/histogram_comparison.png) — saved notebook cell 56 (1-based position).
- [clahe.png](results/clahe.png) — saved notebook cell 57 (1-based position).
- [clahe_edge_detection.png](results/clahe_edge_detection.png) — saved notebook cell 60 (1-based position).
- [saved_output.txt](results/saved_output.txt)

Portfolio documentation and export of existing work prepared with ChatGPT assistance; original lab artifacts are retained. No new model execution is claimed.
