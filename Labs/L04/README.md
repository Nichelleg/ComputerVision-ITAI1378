# L04 — Chihuahua vs. Muffin — Fully Connected Neural Network

**ITAI 1378 · Computer Vision for AI · Fall 2026 · Nichelle Graf**

## Objective

Classify visually similar images into two categories and examine generalization.

## Approach

PyTorch fully connected network with 224 × 224 RGB images flattened into a vector, layers of 128, 64 and 32 neurons, cross-entropy loss and SGD. The workshop dataset contains 120 training and 30 validation images.

## Results

Training accuracy rose to 90.00% after three epochs; validation peaked at 83.33% at epoch 2 and fell to 73.33% at epoch 3. This suggests overfitting. Saved predictions and the reflection show confident errors on some Chihuahua images.

## How to run or review

Open the notebook in a fresh Colab runtime. Run the first cell to clone the workshop repository and enter its directory, then run the remaining cells in order. Requires PyTorch, torchvision, Pillow, matplotlib and internet access.

## Lab materials

- [Completed notebook](L04_Chihuahua_Muffin_Neural_Network.ipynb)
- [Reflection journal](L04_NichelleGraf_ITAI_1378.pdf)

## Saved results

- [sample_images.png](results/sample_images.png) — saved notebook cell 24 (1-based position).
- [validation_predictions.png](results/validation_predictions.png) — saved notebook cell 46 (1-based position).
- [saved_output.txt](results/saved_output.txt)

Portfolio documentation and export of existing work prepared with ChatGPT assistance; original lab artifacts are retained. No new model execution is claimed.
