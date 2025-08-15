# Movie Sentiment Explorer

A hands-on project to explore and model movie review sentiment. Start with TF-IDF + Logistic Regression, then upgrade to DistilBERT.

## Quickstart

### 1) Clone & create environment
```bash
git clone <your-repo-url> movie-sentiment-explorer
cd movie-sentiment-explorer

# macOS/Linux
python3 -m venv .venv && source .venv/bin/activate

# Windows (PowerShell)
# py -3 -m venv .venv; .venv\Scripts\Activate.ps1
```

### 2) Install deps
```bash
pip install -r requirements.txt
```

### 3) Launch Jupyter and run the starter notebook
```bash
jupyter lab  # or: jupyter notebook
```
Open `notebooks/00_eda_baseline.ipynb` and run cells top-to-bottom.
The notebook automatically downloads the IMDB dataset using the `datasets` library.

### Project Structure
```
movie-sentiment-explorer/
├─ data/               # optional: for manual datasets
├─ notebooks/          # EDA + modeling
├─ backend/            # FastAPI app (later step)
├─ frontend/           # React app (later step)
├─ models/             # saved models/vectorizers
├─ requirements.txt
└─ README.md
```

### Notes
- If you want to use Kaggle's IMDB CSV, place files under `data/` and adjust the notebook’s loading cell.
- For BERT fine-tuning later, ensure `transformers` and `torch` are installed appropriately for your system.