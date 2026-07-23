# Qwen3.5-0.8B LoRA Checkpoint — GHSA Cybersecurity Fine-Tune

Fine-tuned on [GHSA CySec dataset](https://modelscope.cn/models/couvor/GHSA-CySec) for cybersecurity vulnerability analysis.

## Files

| File | Description |
|------|-------------|
| dapter_config.json | LoRA configuration |
| dapter_model.safetensors | LoRA adapter weights (21.7 MB) |
| 	okenizer.json | Qwen 3.5 tokenizer |
| 	okenizer_config.json | Tokenizer configuration |
| chat_template.jinja | Chat template for Qwen 3.5 |
| processor_config.json | Processor configuration |
| 	rainer_state.json | Training metrics and state |
| 	raining_args.bin | Training hyperparameters |
| optimizer.pt | Optimizer state (for resume) |
| scheduler.pt | LR scheduler state (for resume) |
| ng_state.pth | RNG state (for resume) |

## Usage

`python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base_model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen3.5-0.8B")
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen3.5-0.8B")

model = PeftModel.from_pretrained(base_model, "./checkpoint-final")
`

## Training

- **Base model:** Qwen3.5-0.8B
- **Dataset:** GHSA CySec (~66K samples, ChatML format)
- **Framework:** LLaMA-Factory + LoRA
- **Hardware:** NVIDIA 4090D / Ascend 910B
