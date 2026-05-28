# Blueprint Draft

## Project

SD3.5 BDD100K Road-Scene Img2Img Augmentation Pipeline.

## Goal

Fine-tune LoRA adapters for BDD100K road-facing dashcam domain adaptation. The
pipeline should generate realistic synthetic variants from real driving frames
while preserving road geometry, lane layout, traffic participants, signs, and
camera viewpoint.

## Primary Mode

Image-to-image augmentation.

Free text-to-image generation is out of scope for the primary workflow.

## Runtime Constraint

First target environment: Kaggle T4 16GB.

## Model Plan

1. SDXL LoRA baseline for stable Kaggle T4 iteration.
2. SD3.5 Medium LoRA as target model.
3. Fallback if OOM:
   - lower resolution
   - lower LoRA rank
   - batch size 1
   - no T5 / avoid T5 where possible
   - SDXL baseline path

## Training Specification

- Freeze text encoders.
- Train LoRA adapters on MM-DiT attention projection layers.
- Use AdamW8bit.
- Enable gradient checkpointing.
- Use batch size 1.
- Cache latents where possible.
- Start with rank 8 or 16.

## Inference Specification

Input:

- source BDD100K road-facing image
- prompt template
- LoRA adapter

Generate variants:

- clear day
- dusk/night or low light
- rain/wet road
- fog/haze
- motion blur
- exposure shift

## Evaluation Specification

Evaluate:

- geometry preservation
- lane/object preservation
- scene consistency
- realism
- no artifacts
- downstream CV utility

## Current Repository Structure

```text
.
|-- README.md
|-- PROJECT_XRAY.md
|-- kaggle_runner.ipynb
|-- docs/
|   |-- survey.xlsx
|   |-- scan-report.md
|   |-- model-selection.md
|   `-- blueprint-draft.md
`-- .codex/
```

## Requirements Draft

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-001 | The primary workflow must be image-to-image augmentation. | P0 |
| REQ-002 | The pipeline must preserve road geometry, lane layout, traffic objects, and camera viewpoint. | P0 |
| REQ-003 | The first runtime target must be Kaggle T4 16GB. | P0 |
| REQ-004 | The project must include an SDXL LoRA baseline path. | P0 |
| REQ-005 | The project must target SD3.5 Medium LoRA as the final model path. | P0 |
| REQ-006 | Text encoders must be frozen during training. | P0 |
| REQ-007 | LoRA should target MM-DiT attention projection layers for SD3.5. | P0 |
| REQ-008 | Training must use low-VRAM settings: AdamW8bit, gradient checkpointing, batch size 1. | P0 |
| REQ-009 | The first LoRA ranks should be 8 and/or 16. | P1 |
| REQ-010 | Inference must support clear day, dusk/night or low light, rain/wet road, fog/haze, motion blur, and exposure variants. | P1 |
| REQ-011 | Evaluation must include road geometry, lane/object consistency, realism, artifacts, and downstream CV utility. | P1 |
| REQ-012 | All runnable Kaggle code must live in a single notebook. | P0 |
| REQ-013 | The notebook must scan and train on multiple dataset images, not one hard-coded image. | P0 |

## Open Questions

1. What is the exact Kaggle input mount name for `solesensei_bdd100k` in the target notebook run?
2. Do captions already exist, or should prompt templates be generated from
   labels/metadata?
3. Which SDXL checkpoint should be used as the baseline?
4. What image resolution should be the first Kaggle T4 target: 512, 640, 768,
   or another value?
5. Which downstream CV task should be used to measure utility?
6. Should augmentation strength be conservative by default to maximize geometry
   preservation?
