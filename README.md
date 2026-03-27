# JSON Schemas — Code-Centric LLM Data Pipeline

Minimal, implementation-ready schemas for the full data pipeline: training data collection, preference annotation, quality control, and benchmark evaluation.

## Schema Index

| Schema | File | Purpose |
|--------|------|---------|
| 1.1 Training Task | `training_task.json` | Task definition: repo context, problem statement, gold target |
| 1.2 Preference Annotation | `preference_annotation.json` | Pairwise preference labels on candidate model outputs |
| 1.3 QC Evaluation | `qc_evaluation.json` | Quality control record: binary gates + scored rubrics + rater agreement |
| 1.4 Public Benchmark Run | `public_benchmark_run.json` | Model evaluation on SWE-Bench Pro / RE-Bench |
| 1.5 Private Benchmark Task | `private_benchmark_task.json` | Private multi-turn benchmark task definition |
| 1.6 Private Benchmark Run | `private_benchmark_run.json` | Model run trajectory + outcome on private benchmark |

## Design Principles

- **One schema per concern.** Task definition, preference labels, QC records, and benchmark runs are separate documents linked by `task_id`.
- **Every field maps to a pipeline stage.** Nothing is decorative — each field is consumed by data collection, QC, training, or evaluation.
- **Aligned with the full architecture.** Schemas reference the 10 capability buckets, 4 data mixtures, 3-stage QC pipeline, Krippendorff's α tracking, and the Inspect + Cursor/SpecStory evaluation tooling described in the executive summary.
