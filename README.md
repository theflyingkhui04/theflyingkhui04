# Hi, I'm Khoi 👋

GenAI Developer heading to LLM Ops.
Final-year Computer Science student at PTIT, Hanoi. Junior AI Developer at a Japanese IT company.

[Portfolio](https://duckhoi04.vercel.app) · [LinkedIn](https://linkedin.com/in/duckhoi04) · [Email](mailto:itsduckhoi04@gmail.com) · [Hugging Face](https://huggingface.co/duckhoi)

## What I focus on

- **LLM serving & optimization:** vLLM, speculative decoding, quantization, and benchmarking latency / throughput / GPU memory trade-offs.
- **LLM Ops:** Deploying OpenAI-compatible APIs on Modal GPUs, cost profiling, and measuring serving under different loads.
- **Backend for LLM systems:** FastAPI, Docker, and evaluation pipelines that make results reproducible.

## Projects

### 1. [FlexSDS — Speculative decoding for self-hosted LLMs](https://github.com/theflyingkhui04/do-an-ptit-d22) · Graduation thesis, team of 3
Cost-aware draft controller in vLLM. It picks K = 0-4 draft tokens per request from a measured GPU cost profile, batch size, and token-acceptance feedback.

- Trained and released [EAGLE-3.1 draft head for Qwen2.5-7B-Instruct](https://huggingface.co/duckhoi/qwen2.5-7b-eagle3.1-speculator) on 40K train + 3K validation dialogues, 3 epochs, 15K steps on 1x Modal A100 80GB. Top-1 first draft position: 66.37% on validation. BF16 weights ~1.78GB.
- Built `flexsds` CLI + Modal runner for OpenAI-compatible API on T4 / A10 / L40S / A100, vLLM 0.30.0, target Qwen2.5-7B-Instruct-AWQ. Smoke test: 3/3 completions of 128 tokens.
- Benchmarked 27 combos (3 workloads x 3 GPUs x concurrency 1 / 8 / 32), 160 requests per cell, 81/81 valid cells. Static K=3: 1.26-1.75x vanilla at concurrency 1, but 0.57-0.94x at high load on A10 / T4. Adaptive: 0.86-1.18x vanilla at high load, up to +52.8% vs static K=3.
- Built calibration tool for per-K cost profiles: Modal A10, batch 1, context 1,024, K=0-4, 5 warm-ups + 50 measurements per K, 275 records total.

### 2. [BPATMP — Graph-based e-commerce recommender](https://github.com/nguyenmaiductrong/heterogeneous-graph-based-ecom-recsys) · Course project, team of 4
A temporal graph model that predicts what users buy next on REES46: 203,063 users, 29,892 products, 10 directed edge types, 32.4M interactions.

- Built Fourier time encoding, temporal attention, and value gate with behavior decay before softmax.
- Built multi-task loss: BPR + hierarchical contrastive + funnel / monotonic decay priors.
- Ran MixRec baseline with temporal split + full ranking (100 epochs, best checkpoint epoch 93): MixRec HR@5 8.34%, NDCG@20 0.0813. BPATMP: HR@5 9.89% (+18.59% vs MixRec), best on 6/10 metrics.
- Built FastAPI backend (7 endpoints), Storefront + Admin demo (view / cart / purchase events), and BPATMP Explainer on Vercel (8 users, 30 products, 407 events, 12 training steps to explore).

### 3. [TNKV-DB — Sparse vector database from scratch](https://github.com/theflyingkhui04/TNKV-DB) · Course project, team of 3, team lead
A small search engine with inverted index, BM25 / TF-IDF, query expansion, and workspaces on Supabase.

- Cut doc_id storage from 1,012,276 B to 290,332 B (-71.3%) on 9,599 Shopee reviews with Gap Encoding + Variable Byte.
- Added index-versioned vectorizer cache: BM25 368.89ms -> 2.94ms (125.5x), TF-IDF 251.00ms -> 4.77ms (52.7x) on the same 9,599 reviews, 20 runs per mode, warmed cache.
- Added Vietnamese spell correction (trigram + Jaccard + edit distance) and Rocchio relevance feedback, plus per-workspace snapshots (max 5,000 docs / workspace, 5MB per upload, auto-clean after 14 days no access).
- Led cloud v2.0: Docker backend on Render + Streamlit UI, 2 Vietnamese sample collections (9,599 Shopee reviews + 1,386 travel passages), 42/42 offline tests passing.

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

- **LLM:** vLLM, LangGraph, RAG, Qdrant, LoRA / QLoRA, speculative decoding
- **Deep learning:** PyTorch, PyTorch Geometric, Hugging Face, OpenCV, CLIP, BLIP
- **Backend:** FastAPI, PostgreSQL, Redis, Celery, Docker
