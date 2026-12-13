# L06 — Object Detection and Image Segmentation

**ITAI 1378 · Computer Vision for AI · Fall 2026 · Nichelle Graf**

## Objective

Compare object detection, instance segmentation, promptable masks and open-vocabulary detection, then investigate custom fine-tuning.

## Approach

Ultralytics YOLO11 nano/large, YOLO11 segmentation, SAM 2 and YOLO-World; confidence thresholds, IoU, pseudo-labeling and a custom cat dataset.

## Results

YOLO11 nano and large detected both cats in the custom photograph; the larger model increased confidence but took substantially longer (about 143 ms vs 1.89 s inference in the saved run). Fine-tuning on 7 training, 2 validation and 2 test images yielded zero validation precision/recall/mAP and no test detections at the chosen threshold. This illustrates the limits of training on very small datasets.

## How to run or review

Open in Colab and run setup; model weights and the public sample image download automatically. To reproduce personal-image and fine-tuning cells, supply `Henry-Gigi.jpg` and `/content/cat_finetune_images.zip` (11 source images), or adapt the paths. These source files are not in the repository; saved outputs can be reviewed without rerunning.

## Lab materials

- [Completed notebook](L06_Detection_and_Segmentation.ipynb)

## Saved results

- [yolo_detection.png](results/yolo_detection.png) — saved notebook cell 10 (1-based position).
- [detection_vs_segmentation.png](results/detection_vs_segmentation.png) — saved notebook cell 24 (1-based position).
- [custom_image_masks.png](results/custom_image_masks.png) — saved notebook cell 26 (1-based position).
- [sam2_pipeline.png](results/sam2_pipeline.png) — saved notebook cell 31 (1-based position).
- [open_vocabulary_detection.png](results/open_vocabulary_detection.png) — saved notebook cell 44 (1-based position).
- [custom_dataset_labels.png](results/custom_dataset_labels.png) — saved notebook cell 52 (1-based position).
- [saved_output.txt](results/saved_output.txt)

Portfolio documentation and export of existing work prepared with ChatGPT assistance; original lab artifacts are retained. No new model execution is claimed.
