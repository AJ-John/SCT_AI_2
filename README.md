# SQLForge AI – Natural Language to SQL Assistant

## Project Overview

SQLForge AI is a fine-tuned language model that converts natural-language questions into SQL queries using database schema information.

The project uses Qwen3-4B-Instruct-2507, Unsloth, and QLoRA to adapt a pretrained model for text-to-SQL generation.

## Objectives

- Convert natural-language questions into SQL queries.
- Use database schema information to generate relevant SQL.
- Fine-tune an open-source language model using QLoRA.
- Evaluate base and fine-tuned model performance.

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Environment | Google Colab |
| GPU | NVIDIA Tesla T4 |
| Base model | Qwen3-4B-Instruct-2507 |
| Fine-tuning | Unsloth |
| Method | 4-bit QLoRA |
| Training framework | TRL |
| Dataset | Spider Text-to-SQL |

## Dataset

The project uses the Spider Text-to-SQL dataset.

Dataset: https://huggingface.co/datasets/SuperMax991/spider-text2sql

- Total examples: 7,000
- Training examples: 6,300
- Evaluation examples: 700
- Split: 90% training and 10% evaluation

Dataset attribution and licensing: SuperMax991's Spider dataset, distributed under CC BY-SA 4.0. Refer to the dataset card for its terms.

## Model Training

- Model: Qwen3-4B-Instruct-2507
- Quantization: 4-bit
- LoRA rank: 16
- LoRA alpha: 16
- Learning rate: 0.0002
- Batch size per device: 1
- Gradient accumulation: 8
- Maximum sequence length: 2,048
- Training steps: 100
- Training GPU: NVIDIA Tesla T4

- ## Training Results

The model was fine-tuned for 100 training steps using an NVIDIA Tesla T4 GPU.

### Training and Validation Loss

| Step | Training Loss | Validation Loss |
|---:|---:|---:|
| 25 | 0.602658 | 0.723607 |
| 50 | 0.428114 | 0.512593 |
| 75 | 0.323736 | 0.428964 |
| 100 | 0.358740 | 0.404735 |

The training and validation losses decreased overall during the pilot training run, indicating improvement in the model's performance on the training and evaluation data.

### Loss Graph

![SQLForge AI Training and Validation Loss](SQLForge_AI_Loss_Graph.png)


## Evaluation Results

The following results were obtained using 20 held-out evaluation examples and exact SQL string matching.

| Model | Exact Matches | Accuracy |
|---|---:|---:|
| Base Qwen3-4B | 3/20 | 15% |
| Fine-tuned SQLForge AI | 11/20 | 55% |

The fine-tuned model improved exact-match accuracy by 40 percentage points on this sample.

Note: Exact-match evaluation does not count semantically equivalent SQL queries with different formatting or query structures as correct. This is an initial evaluation, not an official Spider benchmark score.

## Training and Evaluation Graphs

- `SQLForge_AI_Loss_Graph.png` – Training and validation loss.
- `SQLForge_AI_Comparison.png` – Base versus fine-tuned model comparison.
- `SQLForge_AI_Comparison.csv` – Evaluation comparison data.

## Fine-Tuned Model

The trained LoRA adapter is available on Hugging Face:

https://huggingface.co/AJ-John/SCT-AI-2

## Repository Structure

```text
SCT_AI_2/
├── SCT_AI_2.ipynb
├── README.md
├── SQLForge_AI_Loss_Graph.png
├── SQLForge_AI_Comparison.png
└── SQLForge_AI_Comparison.csv
```

The LoRA adapter weights and tokenizer files are hosted separately on Hugging Face.

## How to Use

1. Open the Hugging Face model repository.
2. Load the Qwen3-4B-Instruct-2507 base model.
3. Load the SQLForge AI LoRA adapter.
4. Provide a database schema and natural-language question.
5. Generate the corresponding SQL query.

## Project Outcome

SQLForge AI demonstrates parameter-efficient fine-tuning of a language model for natural-language-to-SQL generation using Unsloth and QLoRA.

## Author

**John Mark (AJ-John)**

GitHub: https://github.com/AJ-John

Project Track: AI Engineering  
Internship Task: SCT_AI_2
