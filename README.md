# Jinglin (Felix) Liang

**Biomedical Data Science · NTU Singapore**

I build AI agents that leave a record of the decisions they make. I also study how to interpret genomic foundation models and test where their scores break down.

[Website](https://chelsea-19.github.io/) · [LinkedIn](https://www.linkedin.com/in/jinglin-liang-585870355/) · [Email](mailto:Felix.Liang24@outlook.com)

## Selected work

### [SimuPatient](https://github.com/Chelsea-19/Simu_Patient) · Agent engineering

What should a simulated patient reveal, and when? I separated dialogue from case facts, tool access and encounter state. A learner can review the action trace and retry a difficult step. The mock provider passed 15 authored workflow checks. The automated scorer still produced three false fails on ten scripted transcripts.

[Try the simulator](https://simupatient-1.streamlit.app/) · [See a blocked action](https://github.com/Chelsea-19/Simu_Patient/blob/main/assets/screenshots/04_safety_block.png) · [Review scoring errors](https://github.com/Chelsea-19/Simu_Patient/blob/main/experiments/results/osce_eval_summary.md)

### [Evo2 composition-aware mapping](https://github.com/Chelsea-19/evo2-composition-aware-mapping) · AI for science

How much of a model score reflects sequence composition? I studied 296 assemblies and evaluated the results on a held-out subset of 45 assemblies from seven clusters. I report where the signal held up and where matched controls challenged the interpretation.

[View a sample map](https://github.com/Chelsea-19/evo2-composition-aware-mapping/blob/main/examples/expected_outputs/demo_residual_map.png) · [Read the negative result](https://github.com/Chelsea-19/evo2-composition-aware-mapping/blob/main/docs/typex_negative_validation.md) · [Reproduce the figures](https://github.com/Chelsea-19/evo2-composition-aware-mapping/blob/main/docs/reproduction.md)

### [OrphanCure](https://github.com/Chelsea-19/OrphanCure-AI) · Biomedical evidence evaluation

I built a research agent that connects literature, target evidence and knowledge graphs. In a 50-pair evaluation, 42 runs produced complete outputs and eight were partial. The benchmark uses proxy labels. Whether a citation supports a specific claim is a separate evaluation question.

[Open the demo](https://orphancure-ai.streamlit.app/) · [Inspect the 50-pair results](https://github.com/Chelsea-19/OrphanCure-AI/blob/main/eval_results/full_pipeline_scaled_50/summary_metrics_full.json) · [Review a failure case](https://github.com/Chelsea-19/OrphanCure-AI/blob/main/docs/case_studies/case_04_incorrect_but_informative.md)

## Research tools and work in progress

- [VEC submission diagnostics](https://github.com/Chelsea-19/vec-p3-silent-traps) · A read-only CLI with synthetic examples and regression tests for subtle data quality errors.
- [Evo2 distillation](https://github.com/Chelsea-19/evo2-distillation) · Ongoing dissertation work with a locked final test split. The public notebooks currently require separately prepared data.
