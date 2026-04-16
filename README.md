# GreenRetrieval

GreenRetrieval is a notebook-first plant disease diagnosis project built around a single Colab workflow in [run_colab.ipynb](/home/adriz/workspace/GreenRetrieval/run_colab.ipynb).

It combines:
- a PlantVillage-trained EfficientNetB0 classifier for leaf-image prediction
- an EPPO-grounded retrieval and validation pipeline for disease verification
- a Groq-hosted `openai/gpt-oss-120b` model for farmer- and gardener-facing guidance

The end-to-end goal is practical: upload a leaf image, predict a disease label, verify that label against EPPO, and return a useful diagnosis with management guidance.

## Current Pipeline

```text
Leaf image
  ↓
EfficientNetB0 classifier
  ↓
CV confidence gate (50%)
  ↓
Label formatting + normalization
  ↓
SQLite retrieval over EPPO codes
  ↓
EPPO API facts (overview + names + hosts)
  ↓
Host/symptom validation
  ↓
Groq generation with openai/gpt-oss-120b
  ↓
Farmer-facing diagnosis and next steps
```

## Notebook Structure

The notebook currently has 25 cells and is the source of truth for the whole project.

- Part 1: CV pipeline
  - install dependencies
  - load PlantVillage
  - train or load EfficientNetB0
  - run image inference helpers
- Part 2: RAG pipeline
  - install RAG dependencies
  - load the EPPO SQLite database
  - configure secrets and API keys
  - load the retrieval / validation / generation pipeline
  - launch a Step 5 Gradio demo app
  - generate the 6 paper figures in the final cell

There is no separate `src/` application package in the current repo.

## Current Configuration

```python
CV_CONFIDENCE_THRESHOLD = 0.50
CONFIDENCE_THRESHOLD = 0.45
GROQ_MODEL = "openai/gpt-oss-120b"
```

The RAG stage uses:
- the local EPPO SQLite database first
- EPPO API endpoints for `overview`, `names`, and `hosts`
- disk caching for EPPO responses
- stricter host and symptom validation before assigning an EPPO code

## Retrieval And Validation Improvements

The current notebook version includes the retrieval fixes discussed during development:

- host, symptom, location, and disease-phrase evidence are scored separately
- weak host-only matches are much less likely to pass
- validation requires stronger symptom support, not just broad token overlap
- noisy PlantVillage labels are normalized more carefully
- label aliases such as `grape ↔ grapevine` and `orange ↔ citrus` are handled
- the displayed RAG score is capped for presentation

This is intended to reduce wrong EPPO matches such as:
- `Grape Black rot` drifting away from the correct grape disease code
- `Rice leaf blast` drifting toward unrelated rice pathogens

## Step 5 Demo App

Step 5 is now a notebook-launched Gradio app inside [run_colab.ipynb](/home/adriz/workspace/GreenRetrieval/run_colab.ipynb).

It provides a presentation-ready interface with:
- leaf image upload
- CV top-3 predictions
- pipeline status
- verified EPPO code and scores
- a formatted farmer-facing diagnosis
- a run summary panel

The app is temporary and notebook-scoped, but it makes the project much easier to present without leaving Colab.

## Research Paper Figures

The final code cell in [run_colab.ipynb](/home/adriz/workspace/GreenRetrieval/run_colab.ipynb) generates the six figures referenced by [confidence_gated_agricultural_diagnostics.tex](/home/adriz/workspace/GreenRetrieval/paper/confidence_gated_agricultural_diagnostics.tex).

It writes them to:

```text
paper/generated_figures/
```

The generated files are:
- `figure_1_pipeline_overview.png`
- `figure_2_cv_dataset_summary.png`
- `figure_3_normalization_examples.png`
- `figure_4_retrieval_rankings.png`
- `figure_5_confidence_gates.png`
- `figure_6_case_study.png`

## Files

```text
GreenRetrieval/
├── run_colab.ipynb
├── eppocodes_all.sqlite
├── docs/
│   └── index.html
├── paper/
│   └── confidence_gated_agricultural_diagnostics.tex
├── context/
│   ├── EPPO_API-Global–Database_context.yaml
│   └── groq_api_context.md
├── requirements.txt
├── README.md
└── CLAUDE.md
```

## How To Run

Use Google Colab and run the notebook top to bottom.

Recommended sequence:
1. Run the CV setup and dataset cells.
2. Train the model once, or load the saved model.
3. Run the RAG dependency, database, and API-key cells.
4. Run the main RAG pipeline cell.
5. Run Step 5 to launch the Gradio demo app.
6. Run the final paper-figure cell if you need the research figures.

## Scope Note

The final diagnosis is EPPO-verified and LLM-written.

That means:
- disease matching is constrained by retrieval and validation first
- the final answer is written for practical use by farmers and gardeners
- the advice section is intended as applied guidance, not a literal dump of EPPO fields

That is the intended design of the project.

## Links

- Notebook: [run_colab.ipynb](/home/adriz/workspace/GreenRetrieval/run_colab.ipynb)
- Project flow page: [docs/index.html](/home/adriz/workspace/GreenRetrieval/docs/index.html)
- EPPO Global Database: https://gd.eppo.int
- EPPO API: https://data.eppo.int
- Groq Console: https://console.groq.com
