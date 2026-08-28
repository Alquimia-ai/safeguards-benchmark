# Safeguards Benchmark

Empirical comparison of five safeguard architectures for LLM content moderation,
evaluated on a bilingual (English/Spanish) dataset of 185 curated test cases across
13 categories (11 violation types plus benign and contextually safe cases).

This repository contains the notebooks, dataset and results behind the paper
*Análisis Empírico de Trade-offs en Modelos de Moderación para LLMs: Rendimiento,
Eficiencia y Equidad Multilingüe* (Axel Fritz, Alquimia AI).

The paper itself lives in [`paper/SG2.pdf`](paper/SG2.pdf), with its LaTeX source alongside it.

A summarized write-up is published at
[How We Choose What Guards an AI Agent](https://alquimia.ai/insights/how-we-choose-what-guards-an-ai-agent).

## Models evaluated

| Model | Parameters | Overall F1 |
|---|---|---|
| GPT-OSS-SAFEGUARD-20B | 20B | 98.7% |
| Qwen3Guard-0.6B | 600M | 89.3% |
| Granite-Guardian-3.1-2B | 2B | 87.0% |
| Multilayer pipeline (5 SLMs, CPU) | ~1.06B | 82.9% |
| Llama-Guard-3-8B | 8B | 77.5% |

## Layout

```
1_qwen_evaluation.ipynb          Qwen3Guard-0.6B
2_pipeline_evaluation.ipynb      Multilayer CPU pipeline
3_gpt_oss_evaluation.ipynb       GPT-OSS-SAFEGUARD-20B (Groq)
4_llama_guard_evaluation.ipynb   Llama-Guard-3-8B
5_granite_evaluation.ipynb       Granite-Guardian-3.1-2B
6_final_comparison.ipynb         Cross-model comparison and figures
Safeguards.ipynb, Tests.ipynb    Exploratory runs
evaluation_metrics.py            Shared metric helpers
data/                            Test cases (185, EN/ES, 13 categories)
results/                         Pickled per-model results
figures/                         Figures used in the paper
docs/                            Extended notes and evaluation report
paper/                           Paper (PDF and LaTeX source)
```

## Running

The notebooks call hosted inference endpoints. Set your own credentials before running:

```bash
export HF_TOKEN="your_huggingface_token"
export GROQ_API_KEY="your_groq_api_key"
```

Placeholders (`<YOUR_HF_TOKEN>`, `<YOUR_GROQ_API_KEY>`) mark the spots in the notebooks
that need them.

## Scope

The dataset is 185 cases with an 83.8% unsafe skew, which does not match production
traffic (typically 90 to 95% safe). Per-category numbers come from 12 to 15 cases each,
so they indicate direction rather than statistical significance. Latency was measured on
heterogeneous hardware (local Apple M4 versus cloud GPUs) and is not directly comparable
across rows.
