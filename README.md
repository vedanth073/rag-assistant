# RAG Expert Assistant

A Retrieval-Augmented Generation (RAG) pipeline built with LangChain, ChromaDB, Google Gemini, and FlashRank. It indexes local documents, reranks retrieved chunks, filters prompt injections and PII, and evaluates output quality using RAGAS.

## How It Works

1. **Ingest & Index (`src/rag_pipeline.py`)**: Loads `.txt` and `.md` files from `data/sample_docs/`, splits them into 512-character chunks (50-char overlap), generates `gemini-embedding-001` embeddings, and upserts them into ChromaDB using content-addressed SHA-256 IDs to prevent duplicate entries on re-runs.
2. **Retrieve & Rerank (`src/rag_pipeline.py`)**: Fetches top-20 candidates via cosine similarity and reranks them locally on CPU with FlashRank (`ms-marco-MiniLM-L-12-v2`) down to the top 5.
3. **Security (`src/security/sanitizer.py`)**: Sanitizes incoming queries against common prompt-injection patterns and redacts PII (email, phone, SSN, credit card) from responses.
4. **Generate (`src/rag_pipeline.py`)**: Answers using `gemini-3.5-flash-lite` (`temperature=0`) with a grounded system prompt requiring `[Source N]` citations and a confidence level.
5. **Evaluate (`src/evaluate.py`, `src/ab_comparison.py`)**: Scores answers with RAGAS (Faithfulness, Answer Relevancy, Context Precision, Context Recall) and compares a Naive baseline against the Optimized pipeline.

## Setup

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file from `.env.example` and add your Gemini API key:

```bash
cp .env.example .env   # Windows: copy .env.example .env
```

Set `GOOGLE_API_KEY` inside `.env`.

## Usage

Run everything through `run.py`:

```bash
# No API key required
python run.py test       # Run all 32 unit and security tests
python run.py security   # Run prompt injection and PII filter checks

# Requires GOOGLE_API_KEY
python run.py pipeline   # Index sample docs and run a sample query
python run.py eval       # Run RAGAS evaluation on the fixed eval set
python run.py ab         # Run Naive vs. Optimized A/B comparison (writes to artifacts/results/ab_comparison.json)
```

## Results

### RAGAS Evaluation (`python run.py eval`)
Measured across 3 runs using `gemini-3.5-flash-lite` as the judge:

| Metric | Scores (3 runs) |
|---|---|
| Faithfulness | `0.938` / `0.938` / `0.938` |
| Answer Relevancy | `0.827` / `0.825` / `0.824` |
| Context Precision | `0.750` / `0.750` / `0.875` |
| Context Recall | `1.000` / `1.000` / `1.000` |

### Naive vs. Optimized A/B (`python run.py ab`)
Measured over 10 questions per arm (3 runs):

| Metric | Naive (1000-char, top-3) | Optimized (512-char, top-20 -> rerank top-5) |
|---|---|---|
| Faithfulness | `0.983` – `1.000` | `0.913` – `0.980` |
| Answer Relevancy | `0.821` – `0.837` | `0.838` – `0.847` |
| Context Precision | `0.950` | `0.950` |
| Context Recall | `0.967` | `1.000` |
| Avg. Runtime | ~55s | ~213s |

*Note: Because the sample corpus is small (4 docs / 9 chunks), top-20 retrieval returns the entire store, so reranking mainly acts as truncation rather than filtering.*

### Tests
- **Unit & Integration (`tests/test_rag.py`)**: 17/17 passing
- **Security (`src/security/test_security.py`)**: 15/15 passing

## Project Structure

```
├── configs/base.yaml              # Chunking, model, and threshold settings
├── data/sample_docs/              # Sample .txt/.md documents
├── notebooks/                     # Exploration notebook
├── src/
│   ├── rag_pipeline.py            # Ingestion, ChromaDB indexing, FlashRank, generation
│   ├── evaluate.py                # RAGAS evaluation script
│   ├── ab_comparison.py           # Naive vs. Optimized A/B comparison
│   └── security/
│       ├── sanitizer.py           # Prompt injection & PII filters
│       └── test_security.py       # Security test suite
├── tests/test_rag.py              # Pipeline & regression tests
└── run.py                         # CLI entry point
```
