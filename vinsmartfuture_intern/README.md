# SD3.5 BDD100K Road-Scene Img2Img Augmentation Pipeline

This project builds an image-to-image augmentation pipeline for BDD100K
road-facing dashcam domain adaptation.

The goal is to fine-tune LoRA adapters so the model can generate realistic
synthetic variants from real road-scene frames while preserving road geometry,
lane layout, traffic participants, signs, and camera viewpoint.

## Primary Mode

Image-to-image augmentation, not free text-to-image generation.

Input:

- real BDD100K road-facing frame
- prompt template
- LoRA adapter

Output:

- realistic road-scene variants with controlled changes
- preserved road geometry, lane layout, objects, and camera viewpoint

## Model Strategy

1. Use an SDXL LoRA baseline for stable iteration on Kaggle T4.
2. Use SD3.5 Medium LoRA as the target model.
3. Fallback when OOM:
   - lower resolution
   - disable or avoid T5 where possible
   - return to SDXL baseline

## Training Plan

- Freeze text encoders.
- Train LoRA adapters on MM-DiT attention projection layers.
- Use AdamW8bit.
- Enable gradient checkpointing.
- Use batch size 1.
- Cache latents where possible.
- Start with LoRA rank 8 or 16.

## Augmentation Targets

- clear day
- dusk/night or low light
- rain/wet road
- fog/haze
- motion blur
- exposure shift

## Evaluation

- geometry preservation
- lane/object preservation
- scene consistency
- realism
- artifact rate
- downstream CV utility

## Project Documents

- [Scan report](docs/scan-report.md)
- [Model selection](docs/model-selection.md)
- [Blueprint draft](docs/blueprint-draft.md)

## Current Execution File

All runnable code is consolidated into one notebook:

- `kaggle_runner.ipynb`

The notebook includes dependency installation, Hugging Face login, dataset
folder scanning, multi-image SD3.5 LoRA training, SDXL fallback configuration,
and batch img2img augmentation functions.

Expected Kaggle dataset input:

- `DATASET_ROOT`: folder containing `bdd100k/images/100k/{train,val,test}`
- optional `LABEL_ROOT`: folder containing `bdd100k/labels/{train,val,test}`
- optional `CAPTION_CSV`: CSV with `file_name,caption`

If no caption CSV is provided, the notebook uses a default BDD100K road-scene
caption for every image.
