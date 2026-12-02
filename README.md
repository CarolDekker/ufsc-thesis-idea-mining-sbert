# Idea mining with SBERT, clustering and Qdrant

[Português (Brasil)](README.pt-BR.md)

Code for the undergraduate thesis (TCC) of the **Bachelor in Information and Communication Technology** at the **Universidade Federal de Santa Catarina (UFSC)**, 2025. The work was carried out alongside a research scholarship at **RExLab UFSC** and received the maximum final grade.

**Author:** Carol Dekker

## The problem

Trend and innovation sites publish thousands of short idea posts every month. Reading them by hand to decide which ideas matter for a given market is slow and subjective. The thesis proposes a reproducible method to:

1. collect innovation ideas from trend sites,
2. represent each idea as a semantic vector,
3. group similar ideas and pick the most representative ones per group, and
4. use the selected ideas (and an LLM over them) to support a market **SWOT analysis**.

## Method

```mermaid
flowchart LR
    A["Web scraping<br/>(Selenium, TrendHunter)"] --> B["CSV datasets<br/>data/*.csv"]
    B --> C["Cleaning and text compilation<br/>(pandas)"]
    C --> D["SBERT sentence embeddings<br/>(paraphrase-MiniLM-L6-v2, 384-d)"]
    D --> E["Qdrant vector database<br/>(cosine distance)"]
    D --> F["Outlier removal (ECOD)<br/>and clustering (K-Means)"]
    F --> G["Evaluation<br/>elbow, silhouette, Davies-Bouldin,<br/>Calinski-Harabasz, PCA and t-SNE"]
    G --> H["Representative ideas<br/>(closest to each centroid),<br/>word clouds, semantic search graphs"]
    E --> I["LLM Q&A<br/>(LangChain retriever, Llama 2 via Ollama,<br/>Gemini key supported)"]
    H --> J["Market SWOT analysis"]
    I --> J
```

- **Scraping:** Selenium scripts collect idea titles, summaries, scores, references and categories from TrendHunter idea pages and trend lists.
- **Embeddings:** each idea is compiled into one text (category, title, link, summary, date, score, author) and encoded with Sentence-BERT.
- **Clustering:** ECOD (PyOD) removes outliers; the elbow method (Yellowbrick) and silhouette plots guide the choice of *k*; K-Means with *k* = 5 is evaluated with silhouette, Davies-Bouldin and Calinski-Harabasz scores and projected with PCA (prince) and t-SNE (scikit-learn).
- **Selection:** the five ideas closest to each centroid represent their cluster; semantic search (cosine similarity) builds query graphs and word clouds per query, category and cluster.
- **Vector database and Q&A:** embeddings and metadata are stored in Qdrant; a Q&A class answers management questions and writes SWOT-style analyses with Llama 2, and a LangChain notebook builds a retriever over the same collection.

## Repository structure

| Path | Contents |
| --- | --- |
| `src/scraping/scrape_trendhunter_ideas.py` | Scrapes ideas from the TrendHunter home feed into `data/trendhunter_ideas.csv` |
| `src/scraping/scrape_trends.py` | Scrapes the ideas of every trend list in `data/trends_list.csv` into `data/trends_ideas.csv` (multi-threaded, with crash recovery) |
| `src/scraping/scrape_trend_items.py` | Alternative, more tolerant version of the trend-list scraper (same input and output) |
| `src/scraping/update_scraped_ideas.py` | Adds references and categories to an existing spreadsheet of ideas (`data/tcc_excel.xlsx`, not included) |
| `src/clustering/kmeans_llm_visualization.py` | Embeddings, outliers, elbow and silhouette, K-Means, evaluation, PCA and t-SNE, centroid ideas, semantic search, word clouds and category charts |
| `src/vector_db/qdrant_integration.py` | Uploads `data/embedding_train.csv` to the `Ideas` collection |
| `src/vector_db/qdrant_upsert_metadata.py` | Recreates the `Ideas` collection with embeddings plus title and text payload |
| `src/vector_db/qdrant_update_collection.py` | Re-embeds an updated spreadsheet and upserts it into the `trendhunter` collection |
| `src/qa/qa_llama2.py` | `IdeaManagementQA`: add and search ideas in Qdrant, SWOT-style analysis and Q&A with Llama 2 (Ollama) |
| `notebooks/qa_langchain_llm.ipynb` | LangChain retriever over the Qdrant collection (HuggingFace SBERT embeddings) |
| `data/` | `all_ideas.csv` (consolidated dataset, `;`-separated), `metadata_train.csv`, `trendhunter_ideas.csv`, `trends_list.csv`, `trendhunter_trends.csv` (header only) |
| `results/kmeans/` | PCA 2D/3D, t-SNE, centroid plot, top categories per cluster, posts per year and per category |
| `results/semantic-search/` | Query graphs and word clouds per query, category and cluster |
| `results/silhouette/` | Silhouette plots for *k* = 2 to 9 (`alternate-run/` holds a second run of the same experiment) |

`data/embedding_train.csv` (about 66 MB) is not versioned. The clustering script regenerates it (together with `data/metadata_train.csv`) on every run.

## Setup

Requires Python 3.10 to 3.12 (developed on 3.12; some scientific packages may not ship wheels for newer versions yet) and Google Chrome (for scraping).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # Windows: copy .env.example .env
```

Fill in `.env`:

| Variable | Used by |
| --- | --- |
| `QDRANT_URL` | `src/vector_db/*`, `src/qa/qa_llama2.py`, notebook |
| `QDRANT_API_KEY` | `src/vector_db/*`, `src/qa/qa_llama2.py`, notebook |
| `GOOGLE_API_KEY` | notebook (Gemini) |
| `LANGCHAIN_API_KEY` | notebook (LangSmith tracing) |

`.env` is git-ignored. Never commit real keys.

## How to run

Run every script **from the repository root**: all file paths are relative to it (`data/...`, `results/...`).

1. **Scraping** (optional, the collected data is already in `data/`). Selenium Manager downloads a matching chromedriver automatically.
   ```bash
   python src/scraping/scrape_trendhunter_ideas.py
   python src/scraping/scrape_trends.py          # or scrape_trend_items.py
   python src/scraping/update_scraped_ideas.py   # needs data/tcc_excel.xlsx
   ```
   Note: `scrape_trends.py` and `scrape_trend_items.py` kill running `chrome.exe` / `chromedriver.exe` processes before opening a new driver.
2. **Embeddings and clustering**: reads `data/all_ideas.csv`, writes `data/embedding_train.csv`, `data/metadata_train.csv` and `results/silhouette/silhouette-plot-<k>.png`; the other charts open interactively.
   ```bash
   python src/clustering/kmeans_llm_visualization.py
   ```
3. **Load Qdrant** (after step 2):
   ```bash
   python src/vector_db/qdrant_upsert_metadata.py   # deletes and recreates the "Ideas" collection
   ```
   `qdrant_integration.py` uploads vectors only; `qdrant_update_collection.py` re-embeds `data/tcc_excel_updated.xlsx` (not included) into the `trendhunter` collection.
4. **LLM Q&A**:
   ```bash
   ollama pull llama2
   python src/qa/qa_llama2.py
   ```
   or open `notebooks/qa_langchain_llm.ipynb` with Jupyter (`load_dotenv()` finds the `.env` in the repository root).

## Sample results

| K-Means clusters (k = 5) in PCA space | Ideas closest to each centroid |
| --- | --- |
| ![PCA 2D projection of the five clusters](results/kmeans/pca-2d-1.png) | ![Top 5 ideas closest to each centroid](results/kmeans/centroid.png) |

| Silhouette plot, k = 5 | Semantic search graph for "Smartwatch" |
| --- | --- |
| ![Silhouette plot for k = 5](results/silhouette/silhouette-plot-5.png) | ![Semantic search graph for the query Smartwatch](results/semantic-search/graph-smartwatch.png) |

## Notes

- Code comments and some chart labels are in Portuguese, as in the original thesis.
- The K-Means and semantic search sections are adapted from the article "Mastering Customer Segmentation with LLM" (Towards Data Science); the notebook follows the LangChain RAG tutorial.
- Scraped content belongs to its original publishers and is included for research purposes only.

## License

[MIT](LICENSE)
