# AI Engineering Systems — Interactive Explorables

A collection of single-file, zero-dependency interactive explorables built with real in-browser compute cores for Senior / Staff AI Engineering system design and production intuition.

**Live site: https://teja788.github.io/ai-engineering-explorables/**

## Explorables

1. [`01-hybrid-retrieval-reranking.html`](https://teja788.github.io/ai-engineering-explorables/01-hybrid-retrieval-reranking.html) — Production Hybrid Retrieval (BM25 + Dense), Reciprocal Rank Fusion (RRF), Cross-Encoder Reranking, and Permission-Aware (ACL) RAG
2. [`02-llm-eval-judge-calibration.html`](https://teja788.github.io/ai-engineering-explorables/02-llm-eval-judge-calibration.html) — LLM-as-a-Judge Calibration, Rogan-Gladen Bias Correction, Cohen's κ, and Statistical Power for AI Evals
3. [`03-llm-inference-kv-cache.html`](https://teja788.github.io/ai-engineering-explorables/03-llm-inference-kv-cache.html) — LLM Inference Physics: Prefill vs. Decode Roofline, KV-Cache Memory Growth (MHA/GQA), PagedAttention, and Prefix Caching Economics
4. [`04-finetuning-distillation-frontier.html`](https://teja788.github.io/ai-engineering-explorables/04-finetuning-distillation-frontier.html) — The Adaptation Ladder (Prompting → RAG → LoRA/QLoRA → Frontier-to-Small Distillation): Memory Math & Cost/Latency Break-Even Economics

Each page is one HTML file that also runs offline: clone the repo and open `index.html`. There is no build step.
