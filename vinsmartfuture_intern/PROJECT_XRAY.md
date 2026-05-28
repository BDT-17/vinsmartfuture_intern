# PROJECT_XRAY

## 1. Overview

**Project Name:** SD3.5 BDD100K Road-Scene Img2Img Augmentation Pipeline

**Status:** Pre-build / early scaffold.

**Description:** The project aims to build a low-VRAM LoRA fine-tuning and
img2img augmentation pipeline for BDD100K road-facing dashcam domain
adaptation. The system generates realistic synthetic variants from real driving
frames while preserving road geometry, lane layout, traffic participants, signs,
and camera viewpoint.

**Primary Mode:** Image-to-image augmentation. Free text-to-image generation is
not the main workflow.

**Target Runtime:** Kaggle T4 16GB.

## 2. Architecture

Planned architecture:

1. SDXL LoRA baseline for stable Kaggle T4 iteration.
2. SD3.5 Medium LoRA as target model.
3. Fallback path when OOM:
   - lower resolution
   - avoid or disable T5 where possible
   - return to SDXL baseline

## 3. Key Components

- `.codex/`: Vibecode Kit v6.0 methodology files.
- `docs/survey.xlsx`: Initial survey/requirements document.
- `docs/model-selection.md`: Model strategy and rationale.
- `docs/blueprint-draft.md`: Pipeline blueprint and requirements.
- `kaggle_runner.ipynb`: Single Kaggle execution notebook containing dependency
  installation, Hugging Face login, dataset folder scanning, multi-image SD3.5
  LoRA training, SDXL fallback configuration, and batch img2img augmentation
  functions.

## 4. Training Requirements

- Freeze text encoders.
- Train LoRA adapters on MM-DiT attention projection layers.
- Use AdamW8bit.
- Enable gradient checkpointing.
- Use batch size 1.
- Cache latents where possible.
- Start with LoRA rank 8 or 16.

## 5. Inference Requirements

Input:

- source BDD100K road-facing image
- prompt template
- trained LoRA adapter

Generate variants:

- clear day
- dusk/night or low light
- rain/wet road
- fog/haze
- motion blur
- exposure shift

## 6. Evaluation

Evaluation should prioritize:

- geometry preservation
- lane/object preservation
- scene consistency
- realism
- no visible artifacts
- downstream computer vision utility

## 7. Current Gaps

- Dataset folder path is auto-detected from common Kaggle BDD100K mount names
  and configurable through `DATASET_ROOT`.
- Caption/prompt template format is not locked.
- SDXL baseline is present as a notebook fallback path, but no SDXL LoRA
  training loop is implemented yet.
- SD3.5 training loop is implemented in notebook form, but still needs Kaggle
  runtime validation with the real dataset.
- Evaluation metrics are documented but not automated.

## 8. Common Tasks

- Prepare BDD100K road-facing frame dataset.
- Train SDXL LoRA baseline.
- Train SD3.5 Medium LoRA target model.
- Generate img2img augmentation variants.
- Evaluate road geometry, object consistency, realism, and CV utility.
