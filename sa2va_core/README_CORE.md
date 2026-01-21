## Core method code (REPA-Global)

This folder contains **a minimal subset** of the Sa2VA training/eval code needed to show our method implementation:

- `projects/sa2va/models/sa2va.py`: REPA-Global distillation loss (global embedding alignment) + optional multi-teacher + `llm_loss_weight`.
- `projects/sa2va/hooks/distill_weight_scheduler.py`: distillation-weight scheduling hook.
- `projects/sa2va/datasets/base.py`: distillation cache loading utilities.
- `projects/sa2va/evaluation/sa2va_eval_ref_vos.py`: reference VOS evaluation entry.
- `projects/sa2va/hf/models/*`: HF runtime pieces used by evaluation (including robust `[SEG]` fallback).
- `projects/sa2va/configs/*`: example KD-on/off configs used in experiments.

Notes:
- This is **not a standalone repo**; it is intended to be dropped into the upstream Sa2VA codebase.
- Model weights and private dataset paths are **not included**.
