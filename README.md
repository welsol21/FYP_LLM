# Sequence Pattern Research (English Language / RLE)

Research branch dedicated to structural linguistic pattern extraction, pattern sequences, and cross-domain validation of the **Sequence Pattern Hypothesis** (`observable content → analytical units → abstract patterns → pattern sequences → inference`) in English.

> The production online ELA application (web/PWA/API/media pipeline) lives on the [`master`](../../tree/master) branch.

---

## Research Scope

1. **Recursive Linguistic Elements (RLE) Decomposition**
   - Deterministic `Sentence → Phrase → Word` structural contracts (`ela_pipeline/parse/`, `ela_pipeline/skeleton/`, `ela_pipeline/tam/`, `ela_pipeline/validation/`).
   - JSON Schemas: `schemas/linguistic_contract.schema.json`, `schemas/linguistic_contract_v2_strict.schema.json`.
2. **Pattern Abstraction & Sequence Representations**
   - Grammatical rules, pedagogical taxonomy, CEFR ladders (`ela_pipeline/classifier/`, `ela_pipeline/cefr/`, `ela_pipeline/corpus/`).
   - Note-context templates, contract signatures, and sentence/note patterning (`ela_pipeline/annotate/`, `ela_pipeline/dataset/note_patterning.py`, `ela_pipeline/dataset/sentence_patterning.py`, `ela_pipeline/dataset/contract_signatures.py`).
   - Corpus ingestion and textbook extraction (`UD_English-EWT`, `UD_English-GUM`, `OANC`, `MASC`, `PMC OA`, `Project Gutenberg`, grammar textbooks in `ela_pipeline/dataset/book_extraction/`).
3. **Experimental Evidence & Reports**
   - Paper manuscript & LaTeX source: `docs/paper/article_v1.tex`, `docs/paper/article_v1.pdf`, `docs/paper/references_artifacts.md`.
   - Quantitative evaluation reports: `docs/reports/` (including `tabular_vs_deberta_full_ladder_2026-03-04.json`, `tabular_joint_profile_full_ladder_eval_2026-03-05.json`, `ela_note_id_dynamics_report_2026-04-30.md`, `docs/ela_rle_note_selection_report.pdf`).
   - Experiment & dataset scripts: `scripts/` (including `run_note_id_cardinality_curve.py`, `run_note_id_cardinality_curve_v45_compare.py`, `build_paired_template_signature_dataset.py`).

---

## Repository Layout

```
├── ela_pipeline/
│   ├── parse/         # spaCy parser
│   ├── skeleton/      # Sentence → Phrase → Word RLE builder
│   ├── tam/           # Tense / Aspect / Mood / Voice rules
│   ├── validation/    # Contract & structural-invariance validators
│   ├── classifier/    # Tabular & DeBERTa structural classifiers, corpus ingest
│   ├── annotate/      # Controlled templates, signatures, T5 note rendering
│   ├── dataset/       # Textbook adapters, patterning, dataset builders
│   ├── cefr/          # CEFR prediction
│   ├── corpus/        # Corpus normalization & CEFR validation
│   ├── training/      # T5 generator training & feedback regression
│   └── inference/     # CLI inference & quality control
├── scripts/           # Pattern-curve & dataset experiment runners
├── schemas/           # RLE JSON schemas
├── docs/
│   ├── paper/         # Sequence Pattern Hypothesis manuscript (LaTeX + PDF)
│   ├── reports/       # Evaluation JSON/MD reports
│   └── ...            # Theses, posters, specs
└── tests/             # Research unit tests
```

---

## Quick Verification

```bash
.venv/bin/python -m pytest -q
```
