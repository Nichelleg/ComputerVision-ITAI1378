# L03 — Classical Machine Learning for Computer Vision

**ITAI 1378 · Computer Vision for AI · Fall 2026 · Nichelle Graf**

## Objective

Compare handcrafted image features and classical classifiers on the Olivetti faces dataset.

## Approach

Use 400 grayscale faces from 40 people; stratified 240/80/80 train/validation/test split. Extract HOG (1,764 features) and LBP (10 features), compare SVM and Random Forest, and examine training–validation gaps.

## Results

SVM + HOG was selected: 100% training accuracy and 96.3% validation accuracy. Random Forest + HOG reached 88.7% validation accuracy; Random Forest + LBP showed a 61.3-point training–validation gap. The notebook reserves 80 test images, but no final held-out test score is recorded; these are validation results.

## How to run or review

Open in Colab, install the optional packages if necessary (OpenCV, scikit-image, scikit-learn, matplotlib, seaborn), then run all cells. Internet access is needed to download Olivetti faces if not cached.

## Lab materials

- [Completed notebook](L03_Classical_ML.ipynb)

## Saved results

- [hog_features.png](results/hog_features.png) — saved notebook cell 17 (1-based position).
- [lbp_features.png](results/lbp_features.png) — saved notebook cell 21 (1-based position).
- [feature_comparison.png](results/feature_comparison.png) — saved notebook cell 23 (1-based position).
- [overfitting_example.png](results/overfitting_example.png) — saved notebook cell 39 (1-based position).
- [cross_validation.png](results/cross_validation.png) — saved notebook cell 42 (1-based position).
- [saved_output.txt](results/saved_output.txt)

Portfolio documentation and export of existing work prepared with ChatGPT assistance; original lab artifacts are retained. No new model execution is claimed.
