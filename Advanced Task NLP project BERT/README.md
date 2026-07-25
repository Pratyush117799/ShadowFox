# AI-Driven NLP Project — BERT Across Four Tasks

## Overview
This project explores **BERT** and two of its fine-tuned variants across four core NLP tasks:

1. Masked Language Modeling (`bert-base-uncased`)
2. Sentiment Analysis (`distilbert-base-uncased-finetuned-sst-2-english`)
3. Named Entity Recognition (`dslim/bert-base-NER`)
4. Semantic Similarity via `[CLS]` embeddings (`bert-base-uncased`)

Each task is tested on both straightforward examples and deliberately harder inputs (sarcasm, negation, code-mixed text, medical jargon, and a long repetitive input) to surface where the model actually struggles, not just where it looks good.

## Why BERT over GPT-3?
BERT is open-source, free to run, and doesn't need an API key or paid usage — unlike GPT-3, which requires an OpenAI account and billing. This makes the notebook fully reproducible on a free Google Colab instance.

## Files
- `NLP_Project_BERT.ipynb` — the main notebook with all experiments
- `requirements.txt` — Python dependencies
- `README.md` — this file

## How to Run

### Option A: Google Colab (recommended, no setup)
1. Go to [colab.research.google.com](https://colab.research.google.com) and upload `NLP_Project_BERT.ipynb` (File → Upload notebook).
2. Run the first cell (`!pip install ...`) — Colab already has internet access, so model downloads from Hugging Face Hub will work automatically.
3. Run all remaining cells top to bottom (Runtime → Run all).
4. A GPU runtime is **not required** for these models (they're small), but if you want one anyway: Runtime → Change runtime type → GPU.

### Option B: Local Jupyter
```bash
pip install -r requirements.txt
jupyter notebook NLP_Project_BERT.ipynb
```

## What You Still Need to Do
The notebook is fully coded and ready to run, but two sections are intentionally left for you to complete **after** you see the actual output, since they depend on results generated at runtime:

- **Section 6 (Research Questions)** — five questions are already defined; add your own 2–3 observations under each, based on what you actually see printed.
- **Section 8 (Conclusion and Insights)** — a structure/outline is provided; fill it in with your genuine takeaways once you've run everything.

This is intentional — a good internship submission should reflect your own analysis of the outputs, not a pre-written conclusion.

## Notes
- All models are downloaded automatically the first time you run the notebook (a few hundred MB total); this needs an internet connection.
- No API keys are required anywhere in this notebook.
