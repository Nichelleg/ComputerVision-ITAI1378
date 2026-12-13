# L05 — Chihuahua vs. Muffin — Convolutional Neural Network

**ITAI 1378 · Computer Vision for AI · Fall 2026 · Nichelle Graf**

## Objective

Compare a convolutional architecture with the fully connected baseline from Lab 04.

## Approach

PyTorch CNN with three convolution/max-pooling stages, normalized 224 × 224 RGB images, training augmentation, cross-entropy loss and Adam. The dataset has 120 training and 30 validation samples.

## Results

The reflection reports a baseline validation accuracy of 96.67% (29/30). The saved notebook training log for the lower learning rate of 0.0001 ends at 99.17% training and 93.33% validation accuracy, while a separately saved evaluation cell reports 96.67%. These saved outputs reflect different reported evaluation states; they should not be treated as one consistent run. The CNN comparison is based on validation, not an independent test set.

## How to run or review

Open in a fresh Colab runtime; run the workshop clone and package setup cells, then execute in order. A GPU is helpful for training. The notebook currently sets Adam to 0.0001; the reflection separately documents the 0.001 baseline.

## Lab materials

- [Completed notebook](Lab05_CNN_Chihuahua_Muffin.ipynb)
- [Reflection journal](L05_NichelleGraf_ITAI_1378%20%281%29.pdf)

## Saved results

- [validation_predictions.png](results/validation_predictions.png) — saved notebook cell 37 (1-based position).
- [saved_output.txt](results/saved_output.txt)

Portfolio documentation and export of existing work prepared with ChatGPT assistance; original lab artifacts are retained. No new model execution is claimed.
