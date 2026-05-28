# Scan Report

## Scope

Workspace: `d:\VIN\vinsmartfuture\sd3.5\vinsmartfuture_intern`

## Repository state

This is a new early-scaffold project. Documentation and one self-contained
Kaggle notebook exist. The notebook contains dependency installation, Hugging
Face login, dataset folder scanning, multi-image SD3.5 LoRA training, SDXL
fallback configuration, and batch img2img augmentation functions. Automated
evaluation is not implemented yet.

## Existing files

| Path | Purpose |
| --- | --- |
| `.codex/` | Vibecode Kit v6 methodology and local project workflow instructions. |
| `PROJECT_XRAY.md` | Existing project overview and handoff notes. |
| `docs/survey.xlsx` | Initial survey or requirements source. |
| `README.md` | Project entry document created during initialization. |
| `docs/model-selection.md` | Model-selection rationale captured from project context. |
| `docs/blueprint-draft.md` | Initial blueprint draft and RRI questions. |
| `kaggle_runner.ipynb` | Single Kaggle notebook containing all runnable code. |

## Detected project intent

The project targets a low-VRAM BDD100K road-facing dashcam img2img
augmentation workflow for domain adaptation. The first runtime target is Kaggle
T4 16GB.

## Detected model decision

Model strategy:

- SDXL LoRA baseline for stable Kaggle T4 iteration
- Stable Diffusion 3.5 Medium LoRA as target model
- BF16/FP16 precision for training
- Image-to-image inference as the primary generation mode

Rejected primary paths:

- NF4 as the main training precision
- SD3.5 Large Turbo BF16 on 16GB VRAM
- FLUX FP16 as the first implementation target

## Gaps

| Gap | Impact |
| --- | --- |
| Exact Kaggle dataset mount name can vary. | Notebook auto-detects common BDD100K mount names, but user may still need to update `DATASET_ROOT`. |
| SDXL baseline checkpoint is not selected. | Cannot implement the baseline path yet. |
| SD3.5 training loop needs Kaggle runtime validation. | Validate memory and API compatibility on the real BDD100K dataset. |
| Benchmark criteria are documented but not automated. | Cannot produce a measurable evaluation report yet. |
| Hugging Face/Kaggle credential flow is not defined. | Cannot produce runnable environment setup. |
| `docs/survey.xlsx` has not been parsed in this environment. | Some requirements may still be hidden in the survey file. |

## Recommended next step

Run the updated `kaggle_runner.ipynb` on Kaggle with the BDD100K dataset mounted,
then smoke-test `augment_dataset(records, target_per_bucket=2,
target_splits=["train"])`.
