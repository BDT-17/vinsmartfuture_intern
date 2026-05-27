# SD3.5 Medium Fine-tuning Project

This project benchmarks and fine-tunes Stable Diffusion 3.5 Medium using a
practical low-VRAM workflow, with Kaggle T4 16GB as the first target runtime.

## Selected model

Stable Diffusion 3.5 Medium, using BF16/FP16 precision for LoRA fine-tuning.

## Project goal

Build a reproducible fine-tuning and benchmark workflow that balances:

- generation quality
- modern diffusion transformer architecture
- training stability
- feasibility on 12-16GB VRAM GPUs
- practical notebook deployment
- research workflows for Camera AI use cases

## Initial rationale

SD3.5 Medium is selected because it is newer than SD3 Medium, uses a modern
transformer-based diffusion architecture, and is more practical than larger
FLUX or SD3.5 Large variants under the target hardware constraints.

Quantized NF4 variants are treated as inference-oriented options, not the
primary fine-tuning path, because LoRA training is expected to be more stable
with BF16/FP16.

## Current status

- Workspace scan complete.
- Model selection context captured.
- Blueprint draft created.
- Existing survey source detected at `docs/survey.xlsx`.

## Project documents

- [Scan report](docs/scan-report.md)
- [Model selection](docs/model-selection.md)
- [Blueprint draft](docs/blueprint-draft.md)
