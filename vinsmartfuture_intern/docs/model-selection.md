# Model Selection

## Project Context

The project is a BDD100K road-facing dashcam image-to-image augmentation
pipeline for domain adaptation. The model should generate realistic synthetic
variants from real driving frames while preserving road geometry, lane layout,
traffic participants, signs, and camera viewpoint.

This is not primarily a free text-to-image generation project.

## Model Strategy

### 1. SDXL LoRA baseline

SDXL is the baseline because it is practical and stable on Kaggle T4 16GB. It
is useful for fast iteration before moving to the target SD3.5 workflow.

The SDXL baseline is intended for:

- validating dataset format
- validating prompt templates
- validating img2img augmentation strength
- testing evaluation workflow
- reducing iteration risk on T4

### 2. SD3.5 Medium LoRA target

Stable Diffusion 3.5 Medium is the target model because it provides a more
modern diffusion transformer architecture and stronger prompt/image alignment
potential than older U-Net-centered workflows.

The SD3.5 target path should:

- use BF16/FP16 precision
- freeze text encoders
- train LoRA adapters on MM-DiT attention projection layers
- use AdamW8bit
- enable gradient checkpointing
- use batch size 1
- cache latents where possible
- start with rank 8 or 16

### 3. Fallback policy

If SD3.5 Medium hits OOM on Kaggle T4 16GB:

- reduce resolution
- reduce LoRA rank
- reduce training/inference batch size to 1
- avoid or disable T5 where possible
- return to the SDXL baseline for stable experiments

## Why BF16/FP16 over NF4 for training

NF4 or 4-bit quantization is mainly useful for low-VRAM inference. For LoRA
fine-tuning, BF16/FP16 is preferred because it is expected to provide more
stable gradients and more reproducible training behavior.

## Models Not Prioritized as Primary Path

| Model | Reason |
| --- | --- |
| SD3 Medium BF16 | Older target than SD3.5 Medium. |
| SD3 Medium NF4 | Better suited for inference than stable training. |
| SD3.5 Medium NF4 | Useful fallback for inference, not the primary training precision. |
| SD3.5 Large Turbo BF16 | Too heavy for Kaggle T4 16GB. |
| SD3.5 Large Turbo NF4 | Large and distilled/few-step behavior is not ideal as the first training target. |
| FLUX FP16 | Strong generation quality but too costly for the current Kaggle T4 constraint. |
| FLUX FP8/NF4 | Possible experimental path, but more complex than the SDXL -> SD3.5 plan. |

## Decision

The project uses a two-stage strategy:

1. SDXL LoRA baseline for stable low-VRAM iteration.
2. SD3.5 Medium LoRA as the target model for the final BDD100K road-scene
   img2img augmentation pipeline.
