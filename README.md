# Task Arithmetic-Fine Tuning LLaMA-3-8B
This repository contains the code for the NYU Deep Learning final project “Task Arithmetic: Merging Reasoning and Coding Skills in LLMs.”

The project investigates whether independently fine-tuned LoRA adapters for heterogeneous tasks (mathematical reasoning and code generation) can be merged without joint retraining using task arithmetic in parameter space.

Links for pretrained models:
* [LLaMA-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3-2-3B-Instruct)
# Task Arithmetic-Fine Tuning LLaMA-3-8B
* [GSM8K LoRA Adapter](https://drive.google.com/drive/folders/1sqqnQExghYCRO6e-6rNzaTuO04S3dLJJ?usp=sharing)
* [MBPP LoRA Adapter](https://drive.google.com/drive/folders/1ExMdnJvw3eDVzMSVCquD0Wx-KqfLytbt?usp=sharing)



## Overview
* Base model: LLaMA-3.2-3B-Instruct (frozen)
### Tasks:
1. GSM8K : mathematical reasoning

2. MBPP : Python code generation

### Method:
Train separate LoRA adapters for each task
* Merge adapters using:
    * Naïve additive merging
    * Norm-balanced scaling
    * Rank concatenation

### Evaluation:

* GSM8K Exact Match (EM)

* MBPP Pass@1 
