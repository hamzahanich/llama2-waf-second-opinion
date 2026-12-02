# Llama-2 second opinion for a WAF: cutting false positives with QLoRA

A fine-tuned **Llama-2-7B** that classifies HTTP requests as normal traffic or one of 7 attack types. It was built as the AI layer of a hybrid **WAF + LLM** API security system: when the rule-based WAF is unsure about a request, the model gives a second opinion.

On a 1,069-request benchmark, adding the model to the WAF brought the **false positive rate from 40% down to 8.5%** and the **F1-score from 0.645 to 0.80**.

> Academic project (PFA), ENSAO Oujda, 2026, by a team of 4. This repository contains **my part**: the dataset preparation, the QLoRA fine-tuning and the resulting model. The WAF, the attack fuzzer and the dashboard were built by my teammates.

## How it fits in the system

```
HTTP request ──► WAF (signatures, rate limit, anomaly score)
                   ├── BLOCK / ALLOW  ──► decision (fast path)
                   └── FLAG (unsure)  ──► Llama-2 classifier ──► label + confidence
                                             └── "Normal" with high confidence ──► ALLOW
```

The model is only called on ambiguous requests, so its latency (~500 ms) applies to a small part of the traffic.

## Results (benchmark, 1,069 requests)

| Metric              | WAF alone | WAF + this model |
|---------------------|----------:|-----------------:|
| Precision           | 96.5%     | 97.8%            |
| Recall              | 65.5%     | 68.2%            |
| F1-score            | 0.645     | 0.80             |
| False positive rate | 40.0%     | **8.5%**         |

## Classes

`Normal`, `SQL Injection`, `XSS`, `Command Injection`, `Directory Traversal`, `Cookie Injection`, `Log Forging`, `Log4J`

## Training

| Parameter          | Value |
|--------------------|-------|
| Base model         | `NousResearch/Llama-2-7b-chat-hf` |
| Method             | QLoRA: 4-bit NF4 quantization (double quant), LoRA r=8, alpha=16, dropout 0.05 on `q_proj` and `v_proj` |
| Trainable params   | 4.2M (0.06% of the model) |
| Dataset            | 231,716 labelled HTTP requests in total, 62% normal traffic |
| Training           | 1 epoch, 14,193 steps, batch size 4, lr warmed up to 2e-4 over 100 steps then cosine decay to 0, `paged_adamw_8bit`, max length 512 |
| Final train loss   | ~0.34 (log in `model/trainer_state.json`) |
| Output             | LoRA adapter only (~16 MB) |

The dataset deliberately keeps more normal traffic than attacks, because most real traffic is legitimate and the goal is to avoid blocking it.

Training ran on free cloud GPUs (Kaggle / Colab), resuming from checkpoints across sessions.

## Repository

```
model/                            LoRA adapter, tokenizer and training log
notebook/projet-pfa.ipynb         training notebook: data, QLoRA setup, training, curve, inference
```

## Usage

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import PeftModel

base = "NousResearch/Llama-2-7b-chat-hf"
model = AutoModelForCausalLM.from_pretrained(
    base,
    quantization_config=BitsAndBytesConfig(
        load_in_4bit=True, bnb_4bit_quant_type="nf4",
        bnb_4bit_use_double_quant=True, bnb_4bit_compute_dtype=torch.float16),
    device_map="auto",
)
model = PeftModel.from_pretrained(model, "model")
tokenizer = AutoTokenizer.from_pretrained("model")

prompt = """### Instruction:
Analyze the following REST API request and identify any security anomalies or attacks.

### Input:
Method: GET
URL: /api/users?id=1' OR '1'='1

### Response:
"""
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=10)
print(tokenizer.decode(out[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

## Limitations

- The model sees the method and the URL; attacks hidden only in the request body or headers are a known blind spot.
- Logic flaws such as BOLA/BFLA need context about users and data, which a per-request classifier does not have. They were out of scope.
- Use of the base model is subject to the Llama 2 license.
