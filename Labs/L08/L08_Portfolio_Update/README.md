# L08 — Vision Transformers and Vision-Language Models

**ITAI 1378 · Computer Vision for AI · Fall 2026 · Nichelle Graf**

## Objective

Explore image patching, visual question answering, prompt-driven task switching,
accessibility alt text and chart reading. Audit the reliability of a small
vision-language model (VLM) before considering workplace deployment.

## Approach

The lab uses Python, PyTorch, Hugging Face Transformers, Pillow and Matplotlib
in Google Colab. The saved run used a Tesla T4 GPU and
`HuggingFaceTB/SmolVLM-500M-Instruct`. The patch-grid demonstration compares
48 × 48 and 96 × 96 pixel patches on a 384 × 384 image (64 and 16 patches).
A shared `ask(image, question)` function performs multiple visual-language tasks
through prompts, without training a new model.

## Results

| Experiment | Observed result |
|---|---|
| Patch visualization | Smaller patches separate more local detail; larger patches use fewer tokens. |
| Accessibility alt text | Constrained prompts produced shorter descriptions but omitted some useful details. |
| Chart reading | 2/4 correct (50%); the model missed the April-to-May trend and the June-minus-February calculation. |
| Hallucination tests | Rejected both false premises for the cat image, but invented unsupported answers for both chart questions. |
| Property inspection audit | Described historical ceiling staining as mold and a damaged window as urine stains on a floor; three prompt variations produced inconsistent descriptions of the same wall crack. |

The independent deployment audit concludes that the tested model should not
perform unsupervised property inspections. Any experimental use should be
limited to preliminary descriptions verified by a qualified human reviewer.
These are small, exploratory tests, not estimates of general model accuracy.

## How to run or review

Open the notebook in Google Colab, preferably with a T4 GPU (CPU fallback is
provided). Run the setup cells to install Transformers and Accelerate and
download the model and sample cat photograph. The original run requires
internet access and uses Google Drive mounting in a later cell.

To reproduce the personal-image tests, upload the original image files to
Colab's `/content/` directory:

- `Henry_kitten.jpg`
- `ceiling_leak.jpg`
- `wall_crack.jpg`
- `window_insulation.jpg`

The raw photographs are not included as separate source files in this package.
The notebook retains its saved images and outputs, so the results can be reviewed
without rerunning the model. Model downloads and software versions may affect
reproduction; the notebook records a model configuration warning during loading.

## Lab materials

- [Completed notebook](L08_Vision_Transformers_and_VLMs.ipynb)
- [Saved results](results/)

## Saved results

- [Sample cat patch grid](results/sample_cat_patch_grid.png)
- [Henry: 48-pixel patches](results/henry_48px_patch_grid.png)
- [Henry: 96-pixel patches](results/henry_96px_patch_grid.png)
- [Food truck sales chart](results/food_truck_sales_chart.png)
- [Visual question answering](results/visual_question_answering.txt)
- [Accessibility alt text comparison](results/alt_text_comparison.txt)
- [Chart reading evaluation](results/chart_reading_evaluation.txt)
- [Hallucination tests](results/hallucination_hunt.txt)
- Property inspection photographs: [ceiling](results/inspection_ceiling.png),
  [wall](results/inspection_wall.png), [window](results/inspection_window.png)
- [Property inspection assessments and prompt consistency test](results/property_inspection_audit.txt)

Portfolio documentation and export of existing work prepared with ChatGPT
assistance; the original completed notebook, observations and audit memo are
retained. No new model execution is claimed.
