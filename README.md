# Curate

Curate is an AI art docent system for browsing artworks and asking context-grounded questions about them. It combines a Flask + Waitress REST backend, a static multi-page frontend, curated artwork metadata in SQLite, and a fine-tuned Flan-T5 model to generate short answers grounded in artwork context.

## What Changed

- The frontend now lives under `frontend/` instead of flat top-level files.
- The backend lives in `backend/` and loads the selected fine-tuned checkpoint (`./docent-flan-t5-finetuned-final` by default via `DOCENT_MODEL_PATH`).
- Evaluation now includes BLEU alongside ROUGE and perplexity.
- The repo includes updated notebooks, curated datasets, and the artwork database used for the current model.

## System Architecture & Repository Layout

Curate uses a decoupled client-server architecture:
- **Frontend (`frontend/`)**: Static HTML/CSS/Vanilla JS pages served separately (e.g., via Python `http.server` or Live Server). `index.html` redirects to `hero-section.html`, which links to `gallery-section.html`, `artwork-view.html`, and `about_us-section.html`.
- **Backend (`backend/`)**: API-only Flask application served with Waitress on `0.0.0.0:5000` with `CORS(app)` enabled. It reads artwork records from `backend/artworks.db` and runs inference through `QAReader` (`backend/qa_reader.py`).

```text
Curate/
├── .gitignore
├── README.md
├── backend/
│   ├── app.py                              # Flask API routes + Waitress server & response checks
│   ├── qa_reader.py                        # Fine-tuned Flan-T5 loader & guarded generation
│   ├── build_artwork_db.py                 # Rebuilds artworks.db from artwork_data.csv
│   ├── context-variate.py                  # Context variation helper script
│   ├── evaluation_metrics.py               # Model evaluation metrics script
│   ├── requirements.txt                    # Python dependencies
│   ├── artworks.db                         # SQLite artwork metadata & context database
│   ├── artwork_data.csv                    # Canonical artwork metadata CSV
│   ├── *.csv                               # Curated training/evaluation datasets
│   ├── docent-flan-t5-finetuned-final/     # Default fine-tuned Flan-T5 checkpoint
│   └── docent-flan-t5-finetuned-tweaked1/  # Alternate fine-tuned checkpoint
│
├── frontend/
│   ├── index.html                          # Entry redirect to hero-section.html
│   ├── hero-section.{html,css,js}          # Landing/hero page and featured carousel
│   ├── gallery-section.{html,css,js}       # Filterable/searchable masonry gallery
│   ├── artwork-view.{html,css,js}          # Artwork detail page + AI Docent chat panel
│   ├── about_us-section.{html,css,js}      # Project overview & team ("Meet the Curators")
│   └── assets/                             # Artwork images, icons, and curator portraits
│
└── notebooks/
    ├── curate_baseline.ipynb
    ├── curate_fine_tuned_final.ipynb
    ├── curate_fine_tuned_tweaked1.ipynb
    └── curate_fine_tuned_tweaked2.ipynb
```

## Overview & Credits

Curate answers visitor questions about artworks using the artwork context stored in the SQLite database (`backend/artworks.db`) and a fine-tuned text-to-text model (`Flan-T5`). The system is designed to keep responses grounded in the artwork metadata instead of producing free-form hallucinated answers.

**Curators / Project Team** (credited in [about_us-section.html](file:///c:/Users/PC%20User/Curate/frontend/about_us-section.html)):
- **Kurt Allen R. Alorro** — UI/UX Designer, Front-End Developer, Researcher
- **Duke Salfred B. Bocala** — Researcher
- **Jethro Roland T. Dañocup** — Back-End Developer, Head of AI Training
- **Christine Joy D. Maravilla** — Documentation Lead, Researcher
- **Jazylle Mae B. Senibalo** — Presentation Design Lead, Researcher

## Main Features

- Artwork browsing in the masonry gallery UI (`gallery-section.html`) with era filtering, search, pagination, and session state restoration.
- Artwork detail pages (`artwork-view.html`) with dynamic ambient color theming, artist/date/medium/movement metadata, overview, and reference links.
- Slide-in AI Docent chat panel backed by `QAReader` in `backend/qa_reader.py`.
- Backend verification and fallback logic in `backend/app.py` (canonical docent refusal, truncation/malformed-start checks, and extractive context fallback).
- Curated datasets and notebooks for retraining or comparing checkpoints.

## Tech Stack & Dependencies

- **Backend & Server**: Python 3, Flask (`3.1.3`), Flask-CORS (`6.0.2`), Waitress (WSGI server imported in `app.py`), SQLite3
- **AI / NLP & ML**: PyTorch (`2.11.0+cpu`), Hugging Face Transformers (`5.8.0`), SentencePiece (`0.2.1`), Accelerate (`1.13.0`), Datasets (`4.8.5`), NumPy (`2.4.3`), scikit-learn (`1.8.0`)
- **Evaluation & Semantic Scoring**: `evaluate==0.4.6`, `sentence-transformers==5.4.1`, `rouge_score==0.1.2`, `nltk==3.9.4`
- **Database Build Script**: `pandas` (used in `backend/build_artwork_db.py`)
- **Frontend**: Vanilla HTML5, CSS3, ES6+ JavaScript, Google Fonts (`IBM Plex Mono`, `Playfair Display`)

## Model and Data

- Default model checkpoint in `backend/qa_reader.py`: `backend/docent-flan-t5-finetuned-final/`
- Alternate local checkpoint: `backend/docent-flan-t5-finetuned-tweaked1/`
- Canonical artwork metadata: `backend/artwork_data.csv` and `backend/artworks.db`
- Training/evaluation datasets: CSV files in `backend/` (including `curate_dataset_final.csv` and `curate_dataset_updated.csv`)

The backend reads the model path from the `DOCENT_MODEL_PATH` environment variable if set; otherwise it defaults to `./docent-flan-t5-finetuned-final` relative to `backend/qa_reader.py` and loads weights offline (`local_files_only=True`).

## Evaluation Summary

The training and comparison notebooks were used to compare the baseline and updated checkpoints with the following metrics:

| Metric | Purpose |
| --- | --- |
| Exact Match / Accuracy | Checks whether the prediction matches the reference answer after normalization |
| Precision / Recall / F1 | Measures token overlap with the reference answer |
| ROUGE-1 / ROUGE-2 / ROUGE-L | Measures lexical overlap and phrase similarity |
| BLEU | Measures n-gram precision for generated answers |
| Perplexity | Derived from the evaluation loss; lower is better |
| Verification Pass Rate | Measures how often the answer passes grounding checks against artwork context |

The current selected checkpoint is the final fine-tuned model because it produced the best overall balance of grounding, answer quality, and evaluation scores.

## Backend API & Frontend

The backend is an API-only Flask app (`backend/app.py`) served by Waitress on `0.0.0.0:5000` with these routes:

- `GET /artworks` — Returns all artwork records from `artworks.db`
- `GET /artwork_metadata?image_filename=<filename>` — Returns metadata for a single artwork record
- `POST /chat` — Accepts `{ question, image_filename, artwork_context }` and returns `{ answer, evidence }`

The UI in `frontend/` is a static multi-page site built with plain HTML, CSS, and JavaScript:
- `index.html` (redirects to `hero-section.html`)
- `hero-section.html` (landing page and featured carousel)
- `gallery-section.html` (gallery browsing, search, and era filtering)
- `artwork-view.html` (artwork detail view and AI Docent chat)
- `about_us-section.html` (project overview and curator credits)

## Prerequisites & Installation

1. **Prerequisites**: Python 3.10+ (with `pip` and `venv`), plus local model files inside `backend/docent-flan-t5-finetuned-final/`.

2. **Create and activate a virtual environment** from the `backend/` folder:

   ```powershell
   cd backend
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
   *(On Command Prompt use `venv\Scripts\activate.bat`; on macOS/Linux use `source venv/bin/activate`.)*

3. **Install dependencies**:

   ```powershell
   pip install -r requirements.txt
   pip install waitress
   ```
   > **Note:** `waitress` is imported in `backend/app.py` at startup but is not currently pinned in `backend/requirements.txt`. If you also plan to run `build_artwork_db.py`, install `pandas` (`pip install pandas`).

4. *(Optional)* **Rebuild the artwork database** if `backend/artworks.db` is missing or `artwork_data.csv` changed:

   ```powershell
   python build_artwork_db.py
   ```

## Run Instructions

1. **Start the backend** (in Terminal 1, from `backend/` with your virtual environment activated):

   ```powershell
   cd backend
   python app.py
   ```
   Wait until `Backend fully initialized and ready!` and `Starting server with Waitress on http://0.0.0.0:5000 ...` appear.

2. **Start the frontend** (in Terminal 2, from `frontend/`):

   ```powershell
   cd frontend
   python -m http.server 8000
   ```
   *(Or open `frontend/index.html` using VS Code Live Server.)*

3. **Open the application** in your browser:
   - Local: `http://localhost:8000`
   - LAN / Wi-Fi: `http://<your-local-ip>:8000`

## Notes

- **Hardcoded Backend URL**: `frontend/gallery-section.js` (line 7) and `frontend/artwork-view.js` (lines 98 and 274) currently point to `http://192.168.86.45:5000`. If your local Wi-Fi IP changes or you run purely on `localhost`, update those URLs (or refactor them to use a shared/dynamic host).
- **Large Model Folders**: Model checkpoint directories (`docent-flan-t5-finetuned-final/`, `docent-flan-t5-finetuned-tweaked1/`) are meant to stay local and are ignored from Git.
- **Custom Checkpoint**: If you move the model checkpoint, set `DOCENT_MODEL_PATH` before starting `python app.py`.
- **Reproducibility**: The `notebooks/` directory preserves the model training and comparison workflow.
