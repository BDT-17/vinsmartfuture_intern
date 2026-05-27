# Blueprint Draft

## Project

Fine-tune and benchmark Stable Diffusion 3.5 Medium with a low-VRAM LoRA
workflow for constrained research environments.

## Current phase

SCAN complete. RRI questions are the next step before locking the final
blueprint.

## Assumptions

- Primary model: Stable Diffusion 3.5 Medium
- Precision: BF16/FP16
- Fine-tuning method: LoRA
- Target hardware: 12-16GB VRAM
- First target environment: Kaggle T4 16GB
- Secondary target environments: Colab or local consumer GPU
- Primary interface: notebook-first workflow
- Full fine-tuning is out of scope for the initial version
- Existing survey source: `docs/survey.xlsx`
- Research domain: Camera AI

## Proposed deliverables

1. Environment setup guide
2. Dataset preparation guide
3. Caption and metadata format
4. LoRA training notebook/script
5. Memory optimization profile for 12-16GB VRAM
6. Benchmark prompt set
7. Evaluation report template
8. Inference notebook for generated samples

## Proposed repository structure

```text
.
|-- README.md
|-- PROJECT_XRAY.md
|-- docs/
|   |-- survey.xlsx
|   |-- model-selection.md
|   `-- blueprint-draft.md
|-- notebooks/
|   |-- 01_environment_check.ipynb
|   |-- 02_dataset_preview.ipynb
|   |-- 03_train_lora_sd35_medium.ipynb
|   `-- 04_inference_and_benchmark.ipynb
|-- configs/
|   `-- train_lora_sd35_medium.yaml
|-- scripts/
|   |-- prepare_dataset.py
|   `-- validate_dataset.py
|-- prompts/
|   `-- benchmark_prompts.md
`-- reports/
    `-- benchmark_template.md
```

## Requirements draft

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-001 | The project must fine-tune SD3.5 Medium using LoRA. | P0 |
| REQ-002 | The workflow must target 12-16GB VRAM. | P0 |
| REQ-003 | The main training precision must be BF16/FP16. | P0 |
| REQ-004 | The workflow must avoid NF4 as the primary training path. | P0 |
| REQ-005 | The training process must include memory-saving settings. | P0 |
| REQ-006 | The project must include repeatable benchmark prompts. | P1 |
| REQ-007 | The project must document model-selection rationale. | P1 |
| REQ-008 | The project should support notebook-first execution. | P1 |
| REQ-009 | The first runtime target should be Kaggle T4 16GB. | P0 |
| REQ-010 | The workflow should support Camera AI research use cases. | P1 |

## Open RRI questions

### Dataset

1. What is the target visual domain?
2. How many training images do you expect?
3. Are captions already available?
4. Should captions be manually written, generated, or mixed?
5. What resolution should be used for training?

### Training

1. Confirm the first target environment is Kaggle T4 16GB.
2. Should Colab or local GPU support be included in v1, or deferred?
3. Should the first milestone prioritize successful training or best quality?
4. What LoRA rank should be the initial baseline?
5. How many training steps should the first experiment target?

### Evaluation

1. What benchmark dimensions matter most: identity, style, object fidelity,
   prompt adherence, or artifact reduction?
2. How many benchmark prompts should be used?
3. Should evaluation be qualitative, quantitative, or both?
4. Do you need before/after comparison against base SD3.5 Medium?

### Output

1. Is the expected final output a notebook, a report, a trained LoRA, or all of
   them?
2. Do you need the project to be presentation-ready for a class or research
   report?
3. Should the report be written in Vietnamese, English, or bilingual?

## Next checkpoint

Before creating the actual training files, answer the P0 RRI questions:

- target dataset/domain
- confirmation of Kaggle T4 16GB as first runtime
- desired final output format
- benchmark goal
