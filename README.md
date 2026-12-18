# Jinglin (Felix) Liang

**AI Application Engineer & Biomedical Data Science · NTU Singapore**

I build auditable AI agents, multimodal RAG routers, and GUI grounding gateways—and evaluate every system with reproducible baselines, pinned datasets, and preserved failure cases. I also study how to interpret genomic foundation models and test where their scores break down.

[Website](https://chelsea-19.github.io/) · [LinkedIn](https://www.linkedin.com/in/jinglin-liang-585870355/) · [Email](mailto:Felix.Liang24@outlook.com)

---

## AI Engineering Portfolio at a Glance

| System | Problem & Architecture | Verified Result (Real GPU / API) | Interactive Demo |
| :--- | :--- | :--- | :--- |
| **[PageGate-RAG](https://github.com/Chelsea-19/PageGate-RAG)** | Margin-gated multimodal visual RAG router (`ColQwen2` + `Qwen3-VL-Reranker-2B` + Z-Score fusion) | **0.9151** Strict nDCG@10 at **35% rerank** (**-62.4% latency** vs. full rerank, beating Naive 100% Override `0.9085` across 4 ViDoRe domains on L4) | [Pareto Explorer](https://chelsea-19.github.io/PageGate-RAG/) |
| **[ZoomGround-Guard](https://github.com/Chelsea-19/ZoomGround-Guard)** | Training-free 4K GUI grounding safety gateway (anchor calibration + 2-stage Crop-Zoom + absent-target refusal) | **58.3%** vs. 46.7% Target Hit (**+11.7 pp**, `+0 MB` VRAM, **0.0%** false localization) on 70-case `ScreenSpot-Pro` L4 ablation | [SVG Replay](https://chelsea-19.github.io/ZoomGround-Guard/) |
| **[SimuPatient](https://github.com/Chelsea-19/Simu_Patient)** | State-gated medical multi-agent simulator (20-template capability tiering + atomic trace ordering + `ToolProposal` contract) | **4/4** schema-compliant, **0** unauthorized tool executions, `$0.000109` on live `gemini-3.5-flash-lite` structured benchmark | [Trace Explorer](https://chelsea-19.github.io/Simu_Patient/) |
| **[OrphanCure-AI](https://github.com/Chelsea-19/OrphanCure-AI)** | Biomedical evidence RAG with deterministic PubMed quote check & blinded Multi-LLM judge audit | **129/130** real PubMed abstracts cached; **80.0%** joint `(label, scope)` agreement across 24 blinded Gemini 3.5 vs. Qwen2.5-7B tasks | [Evidence Explorer](https://orphancure-ai.web.app/) |

---

## Selected AI Engineering Systems

### [PageGate-RAG](https://github.com/Chelsea-19/PageGate-RAG) · Multimodal visual RAG routing

Should a visual RAG pipeline send every query to a 2B multimodal reranker? Across 240 pages and 80 queries spanning four public ViDoRe domains (`docvqa`, `infovqa`, `tabfquad`, `arxivqa`) on an NVIDIA L4, naive 100% `Qwen3-VL-Reranker-2B` override increased mean latency `21.6x` (`200.6 ms -> 4330.9 ms`) and degraded `docvqa` by `-5.03 pp`. Gating Stage-2 on Stage-1 `ColQwen2` top-1/top-2 score margin and fusing via Z-score reaches **0.9151 Strict nDCG@10** at **35% rerank** (`-62.4%` latency; `0.9160` full ceiling at 45% rerank) while automatically routing 20% on `infovqa` vs. 55% on dense financial tables (`tabfquad`).

[Explore the Pareto curve](https://chelsea-19.github.io/PageGate-RAG/) · [Inspect raw L4 results](https://github.com/Chelsea-19/PageGate-RAG/blob/main/results/pareto_benchmark.json) · [Reproduce on Colab L4](https://github.com/Chelsea-19/PageGate-RAG/blob/main/notebooks/run_vidore_pareto_eval.ipynb)

### [ZoomGround-Guard](https://github.com/Chelsea-19/ZoomGround-Guard) · High-resolution GUI grounding safety gateway

Why do 3B–4B vision-language models miss tiny toolbar icons on 2K–5K professional desktops (AutoCAD, Blender, Android Studio, Illustrator, Excel)? I built a training-free coarse-to-fine Crop-Zoom gateway with unified coordinate calibration and an absent-target refusal guard. On a 70-case `ScreenSpot-Pro` L4 benchmark (60 high-res targets + 10 absent-target refusals), two-stage Crop-Zoom lifted `Qwen3-VL-4B-Instruct` target hit rate from **46.7% to 58.3% (+11.7 pp)** and micro accuracy from **54.3% to 64.3% (+10.0 pp)** with **+0 MB extra VRAM** (`10.84 GB`) and **0.0% false localization**, while preserving all 3 regression cases alongside the 10 rescued targets.

[Replay bounding boxes](https://chelsea-19.github.io/ZoomGround-Guard/) · [Inspect L4 ablation JSON](https://github.com/Chelsea-19/ZoomGround-Guard/blob/main/results/benchmark_summary.json) · [Reproduce on Colab L4](https://github.com/Chelsea-19/ZoomGround-Guard/blob/main/notebooks/run_screenspot_pro_zoom_eval.ipynb)

### [SimuPatient](https://github.com/Chelsea-19/Simu_Patient) · State-gated medical multi-agent simulator

What should a simulated patient reveal, and when? I separated dialogue from case facts, tool access, and encounter state across 20 clinical templates with explicit `interview_only` capability tiering, monotonic per-session `sequence_number` trace ordering, and a dual-validated `ToolProposal` contract. Live `gemini-3.5-flash-lite` structured evaluation recorded **4/4 schema compliance**, **0 unauthorized executions**, and **0% false refusal** (`P50 2488 ms`, `$0.000109`), while keeping the earlier automated OSCE scorer's three false fails documented in the repository.

[Explore the agent trace](https://chelsea-19.github.io/Simu_Patient/) · [Try the simulator](https://simupatient-1.streamlit.app/) · [Live Gemini benchmark](https://github.com/Chelsea-19/Simu_Patient/blob/main/evaluation/results/live_gemini_tool_benchmark.json) · [Review scoring errors](https://github.com/Chelsea-19/Simu_Patient/blob/main/experiments/results/osce_eval_summary.md)

### [OrphanCure-AI](https://github.com/Chelsea-19/OrphanCure-AI) · Biomedical evidence & Multi-LLM blind evaluation

I built a biomedical agent that links drug-repurposing claims to PubMed records and audited 50 paired cases with pair-clustered bootstrap 95% CIs (`+0.0244`, CI `[-0.0732, +0.1220]`). Beyond deterministic quote verification over a local NCBI E-utilities cache (`129/130` abstracts resolved; 1 real missing PMID recorded), I added a redacted 24-task **Multi-LLM Blind Evaluation** comparing `gemini-3.5-flash-lite` (`$0.00172`) against `Qwen2.5-7B-Instruct` on Colab L4—surfacing **80.0%** joint `(label, scope)` raw agreement and 5 concrete quote-match-vs-semantic (`BACKGROUND` vs. `DIRECT`) divergences (explicitly marked `MODEL_ASSISTED`, not human clinical review).

[Explore paired reports](https://orphancure-ai.web.app/) · [Mirror](https://chelsea-19.github.io/OrphanCure-AI/) · [24-task Multi-LLM audit](https://github.com/Chelsea-19/OrphanCure-AI/blob/main/audit/multi_llm_blind_eval_24.json) · [Inspect the evaluation](https://github.com/Chelsea-19/OrphanCure-AI/blob/main/docs/audit.md)

---

## AI for Science & Research Tools

### [Evo2 composition-aware mapping](https://github.com/Chelsea-19/evo2-composition-aware-mapping) · Genomic foundation model interpretability

How much of a model score reflects sequence composition? I studied 296 assemblies and evaluated the results on a held-out subset of 45 assemblies from seven clusters. I report where the signal held up and where matched controls challenged the interpretation.

[View a sample map](https://github.com/Chelsea-19/evo2-composition-aware-mapping/blob/main/examples/expected_outputs/demo_residual_map.png) · [Read the negative result](https://github.com/Chelsea-19/evo2-composition-aware-mapping/blob/main/docs/typex_negative_validation.md) · [Reproduce the figures](https://github.com/Chelsea-19/evo2-composition-aware-mapping/blob/main/docs/reproduction.md)

- [VEC submission diagnostics](https://github.com/Chelsea-19/vec-p3-silent-traps) · A read-only CLI with synthetic examples and regression tests for subtle data quality errors.
- [Evo2 distillation](https://github.com/Chelsea-19/evo2-distillation) · Ongoing dissertation work with a locked final test split. The public notebooks currently require separately prepared data.

