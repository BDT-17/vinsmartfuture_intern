# Model Selection: Stable Diffusion 3.5 Medium BF16/FP16

## 1. Introduction

For diffusion model fine-tuning, the selected model must balance generation
quality, architecture maturity, deployment feasibility, and training stability.

After comparing Stable Diffusion 3, Stable Diffusion 3.5, and FLUX-family
options, this project selects Stable Diffusion 3.5 Medium with BF16/FP16 as the
main model for fine-tuning and benchmark experiments.

## 2. Why SD3.5 Medium BF16/FP16

### 2.1 Newer and more complete than SD3 Medium

SD3.5 Medium is treated as the stronger successor path compared with SD3
Medium. It belongs to the newer transformer-based diffusion model family and is
expected to provide:

- better prompt adherence
- stronger text-image alignment
- higher generation quality under similar resource limits
- improved attention behavior

This makes SD3.5 Medium a better research and implementation target than SD3
Medium for a modern fine-tuning project.

### 2.2 Practical for 12-16GB VRAM

SD3.5 Medium is more feasible than large-scale alternatives such as FLUX or
SD3.5 Large Turbo. With careful training settings, LoRA fine-tuning can target
common constrained environments such as:

- Kaggle T4 16GB
- Colab/P100-style environments
- consumer GPUs around 12-16GB VRAM

Expected memory-saving techniques:

- gradient checkpointing
- xFormers or memory-efficient attention when available
- small batch size
- gradient accumulation
- 8-bit optimizer
- LoRA instead of full fine-tuning

This gives the project a practical balance between modern architecture and
hardware feasibility.

### 2.3 BF16/FP16 is preferred over NF4 for fine-tuning

NF4 or 4-bit quantization is mainly useful for low-VRAM inference. For training,
especially diffusion LoRA fine-tuning, quantization can increase the risk of:

- unstable gradients
- harder-to-control loss convergence
- artifacts
- lower reproducibility

BF16/FP16 preserves more numerical precision and is therefore preferred for the
main training workflow.

### 2.4 Modern transformer diffusion direction

SD3.5 belongs to the modern transformer-based diffusion direction, unlike older
U-Net-centered latent diffusion workflows such as SDXL. This gives the project:

- stronger text-image interaction through attention
- better prompt adherence potential
- stronger research relevance
- a more practical path than FLUX under limited VRAM

## 3. Models not prioritized

| Model | Reason not prioritized |
| --- | --- |
| SD3 Medium BF16 | Older architecture path and weaker expected quality than SD3.5 Medium. |
| SD3 Medium NF4 | Better suited for inference than fine-tuning; higher training instability risk. |
| SD3.5 Medium NF4 | Useful for inference, but BF16/FP16 is preferred for stable LoRA training. |
| SD3.5 Large Turbo NF4 | Large parameter count and distilled/few-step behavior make stable fine-tuning less ideal. |
| SD3.5 Large Turbo BF16 | Too VRAM-heavy for 16GB-class environments. |
| FLUX.1-dev FP16 | Strong quality, but training cost and VRAM requirements exceed the current constraint. |
| FLUX FP8/NF4 | Possible for experimental workflows, but more complex and less practical for this project. |

## 4. Decision

Stable Diffusion 3.5 Medium BF16/FP16 is selected as the main model because it
balances:

- quality
- modern architecture
- prompt adherence
- training stability
- low-VRAM feasibility
- practical notebook implementation

