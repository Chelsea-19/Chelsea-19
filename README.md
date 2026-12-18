# Jinglin (Felix) Liang

**AI Engineer specializing in reliable agents, multimodal retrieval, and scientific AI evaluation.**

I am an MSc student in Biomedical Data Science (AI) at Nanyang Technological University, Singapore. I build auditable AI agents, multimodal RAG routers, and GUI grounding systems evaluated with leakage-free baselines and preserved failure cases.

[Website](https://chelsea-19.github.io/) · [LinkedIn](https://www.linkedin.com/in/jinglin-liang-585870355/) · [Email](mailto:Felix.Liang24@outlook.com)

## Selected Engineering Projects

- **[PageGate-RAG](https://github.com/Chelsea-19/PageGate-RAG)** ([Live Explorer](https://chelsea-19.github.io/PageGate-RAG/)) — Margin-gated visual RAG router combining `ColQwen2` with selective `Qwen3-VL-Reranker-2B` Z-score fusion. On a document-disjoint held-out benchmark (`211` test / `109` calibration queries across 4 ViDoRe domains on NVIDIA L4), preserves **99.7%** of full-fusion Strict nDCG@10 (`0.8239` vs. `0.8264`) while cutting **measured online end-to-end latency by 68.7%** (`2923.9 ms -> 915.7 ms`, `3.19x` QPS, `n=60`).
- **[ZoomGround-Guard](https://github.com/Chelsea-19/ZoomGround-Guard)** ([Live Replay](https://chelsea-19.github.io/ZoomGround-Guard/)) — Training-free read-only 4K GUI grounding safety gateway with strict coordinate contracts, two-stage Adaptive Crop-Zoom, and absent-target abstention. On a strictly disjoint 8-app `ScreenSpot-Pro` L4 benchmark (`191` real targets + `50` synthetic absent cases), lifted `Qwen3-VL-4B` target hit rate from **48.2% (`92/191`) to 53.4% (`102/191`, +5.2 pp)** and selective accuracy from `50.6%` to **`57.3%`** (`1/50` synthetic absent FLR vs. `21/50` on `UI-TARS-1.5-7B`; Stage-2 peak VRAM `8.54 GB < 10.59 GB` Stage-1).
- **[SimuPatient](https://github.com/Chelsea-19/Simu_Patient)** ([Trace Explorer](https://chelsea-19.github.io/Simu_Patient/) · [Live App](https://simupatient-1.streamlit.app/)) — State-gated medical multi-agent simulator with 20-template capability tiering, atomic `sequence_number` traces, and a dual-validated `ToolProposal` contract. Blocked **`100/100`** adversarial unauthorized proposals (`0/300` executions) in a 300-case stratified offline benchmark and maintained **`30/30` state integrity** (`18/18` schema compliance on non-rate-limited responses, `0/30` unauthorized proposals) in a 30-case live `gemini-3.5-flash-lite` benchmark.
- **[OrphanCure-AI](https://github.com/Chelsea-19/OrphanCure-AI)** ([Evidence Explorer](https://orphancure-ai.web.app/) · [Mirror](https://chelsea-19.github.io/OrphanCure-AI/)) — Biomedical evidence RAG separating verbatim PubMed quote checks from model-assisted semantic support (`129/130` real abstracts cached privately). Diagnosed v1 `MISSING_QUOTE` censoring (`10/24` joint, `8/10` agreement, `κ = -0.11`) and hardened v2 on **36 strictly disjoint blinded tasks** (`MODEL_ASSISTED`): `0/36` `MISSING_QUOTE` on both Gemini (`36/36` valid) and Colab L4 Qwen2.5-7B (`23/36` valid), lifting joint coverage to **`23/36` (`63.9%`)** with `(label, scope)` Cohen's **`κ = +0.28`** (95% CI `[+0.08, +0.51]`).

## Selected Research

- **[Evo2 composition-aware mapping](https://github.com/Chelsea-19/evo2-composition-aware-mapping)** — Multi-scale genomic interpretability across 296 bacterial assemblies (`45` held-out across 7 clusters) with matched negative controls and reproducible figures.
- **[VEC submission diagnostics](https://github.com/Chelsea-19/vec-p3-silent-traps)** — Read-only scientific submission validator with synthetic regression tests and CI for silent data-quality traps.
- **[Evo2 distillation](https://github.com/Chelsea-19/evo2-distillation)** — Ongoing dissertation work with a locked final test split.
