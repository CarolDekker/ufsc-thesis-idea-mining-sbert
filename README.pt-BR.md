# Mineração de ideias com SBERT, clusterização e Qdrant

[English](README.md)

Código do Trabalho de Conclusão de Curso (TCC) do **Bacharelado em Tecnologias da Informação e Comunicação** da **Universidade Federal de Santa Catarina (UFSC)**, 2025. O trabalho foi desenvolvido em paralelo a uma bolsa de pesquisa no **RExLab UFSC** e recebeu nota máxima.

**Autora:** Carol Dekker

## O problema

Sites de tendências e inovação publicam milhares de ideias curtas por mês. Ler tudo manualmente para decidir quais ideias importam para um mercado é lento e subjetivo. O TCC propõe um método reprodutível para:

1. coletar ideias de inovação em sites de tendências,
2. representar cada ideia como um vetor semântico,
3. agrupar ideias semelhantes e escolher as mais representativas de cada grupo e
4. usar as ideias selecionadas (e um LLM sobre elas) para apoiar uma **análise SWOT** de mercado.

## Método

```mermaid
flowchart LR
    A["Web scraping<br/>(Selenium, TrendHunter)"] --> B["Bases CSV<br/>data/*.csv"]
    B --> C["Limpeza e composição do texto<br/>(pandas)"]
    C --> D["Embeddings de sentenças SBERT<br/>(paraphrase-MiniLM-L6-v2, 384-d)"]
    D --> E["Banco vetorial Qdrant<br/>(distância cosseno)"]
    D --> F["Remoção de outliers (ECOD)<br/>e clusterização (K-Means)"]
    F --> G["Avaliação<br/>cotovelo, silhueta, Davies-Bouldin,<br/>Calinski-Harabasz, PCA e t-SNE"]
    G --> H["Ideias representativas<br/>(mais próximas de cada centróide),<br/>nuvens de palavras, grafos de busca semântica"]
    E --> I["Perguntas e respostas com LLM<br/>(retriever LangChain, Llama 2 via Ollama,<br/>chave Gemini suportada)"]
    H --> J["Análise SWOT de mercado"]
    I --> J
```

- **Scraping:** scripts Selenium coletam título, resumo, score, referências e categoria das ideias do TrendHunter e das listas de tendências.
- **Embeddings:** cada ideia vira um único texto (categoria, título, link, resumo, data, score, autor) codificado com Sentence-BERT.
- **Clusterização:** o ECOD (PyOD) remove outliers; o método do cotovelo (Yellowbrick) e os gráficos de silhueta orientam a escolha de *k*; o K-Means com *k* = 5 é avaliado pelos índices de silhueta, Davies-Bouldin e Calinski-Harabasz e projetado com PCA (prince) e t-SNE (scikit-learn).
- **Seleção:** as cinco ideias mais próximas de cada centróide representam o cluster; a busca semântica (similaridade de cosseno) gera grafos por consulta e nuvens de palavras por consulta, categoria e cluster.
- **Banco vetorial e Q&A:** embeddings e metadados ficam no Qdrant; uma classe de Q&A responde perguntas de gestão e gera análises no estilo SWOT com Llama 2, e um notebook LangChain monta um retriever sobre a mesma coleção.

## Estrutura do repositório

| Caminho | Conteúdo |
| --- | --- |
| `src/scraping/scrape_trendhunter_ideas.py` | Coleta ideias do feed do TrendHunter em `data/trendhunter_ideas.csv` |
| `src/scraping/scrape_trends.py` | Coleta as ideias de cada lista de tendências de `data/trends_list.csv` em `data/trends_ideas.csv` (multithread, com recuperação de falhas) |
| `src/scraping/scrape_trend_items.py` | Versão alternativa, mais tolerante, do mesmo scraper (mesma entrada e saída) |
| `src/scraping/update_scraped_ideas.py` | Acrescenta referências e categorias a uma planilha de ideias (`data/tcc_excel.xlsx`, não incluída) |
| `src/clustering/kmeans_llm_visualization.py` | Embeddings, outliers, cotovelo e silhueta, K-Means, avaliação, PCA e t-SNE, ideias por centróide, busca semântica, nuvens de palavras e gráficos de categorias |
| `src/vector_db/qdrant_integration.py` | Envia `data/embedding_train.csv` para a coleção `Ideas` |
| `src/vector_db/qdrant_upsert_metadata.py` | Recria a coleção `Ideas` com embeddings e payload de título e texto |
| `src/vector_db/qdrant_update_collection.py` | Gera novamente os embeddings de uma planilha atualizada e faz upsert na coleção `trendhunter` |
| `src/qa/qa_llama2.py` | `IdeaManagementQA`: inclui e busca ideias no Qdrant, análise no estilo SWOT e Q&A com Llama 2 (Ollama) |
| `notebooks/qa_langchain_llm.ipynb` | Retriever LangChain sobre a coleção do Qdrant (embeddings SBERT via HuggingFace) |
| `data/` | `all_ideas.csv` (base consolidada, separada por `;`), `metadata_train.csv`, `trendhunter_ideas.csv`, `trends_list.csv`, `trendhunter_trends.csv` (só cabeçalho) |
| `results/kmeans/` | PCA 2D/3D, t-SNE, gráfico de centróides, principais categorias por cluster, posts por ano e por categoria |
| `results/semantic-search/` | Grafos de consulta e nuvens de palavras por consulta, categoria e cluster |
| `results/silhouette/` | Gráficos de silhueta para *k* = 2 a 9 (`alternate-run/` traz uma segunda execução do mesmo experimento) |

O arquivo `data/embedding_train.csv` (cerca de 66 MB) não é versionado. O script de clusterização o gera novamente (junto com `data/metadata_train.csv`) a cada execução.

## Configuração

Requer Python 3.10 a 3.12 (desenvolvido no 3.12; alguns pacotes científicos podem ainda não ter versão para Pythons mais novos) e Google Chrome (para o scraping).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # Windows: copy .env.example .env
```

Preencha o `.env`:

| Variável | Usada por |
| --- | --- |
| `QDRANT_URL` | `src/vector_db/*`, `src/qa/qa_llama2.py`, notebook |
| `QDRANT_API_KEY` | `src/vector_db/*`, `src/qa/qa_llama2.py`, notebook |
| `GOOGLE_API_KEY` | notebook (Gemini) |
| `LANGCHAIN_API_KEY` | notebook (tracing do LangSmith) |

O `.env` está no `.gitignore`. Nunca faça commit de chaves reais.

## Como executar

Execute todos os scripts **a partir da raiz do repositório**: os caminhos de arquivo são relativos a ela (`data/...`, `results/...`).

1. **Scraping** (opcional, os dados coletados já estão em `data/`). O Selenium Manager baixa o chromedriver compatível automaticamente.
   ```bash
   python src/scraping/scrape_trendhunter_ideas.py
   python src/scraping/scrape_trends.py          # ou scrape_trend_items.py
   python src/scraping/update_scraped_ideas.py   # requer data/tcc_excel.xlsx
   ```
   Atenção: `scrape_trends.py` e `scrape_trend_items.py` encerram processos `chrome.exe` / `chromedriver.exe` abertos antes de criar um novo driver.
2. **Embeddings e clusterização**: lê `data/all_ideas.csv` e grava `data/embedding_train.csv`, `data/metadata_train.csv` e `results/silhouette/silhouette-plot-<k>.png`; os demais gráficos abrem de forma interativa.
   ```bash
   python src/clustering/kmeans_llm_visualization.py
   ```
3. **Carga no Qdrant** (depois do passo 2):
   ```bash
   python src/vector_db/qdrant_upsert_metadata.py   # apaga e recria a coleção "Ideas"
   ```
   `qdrant_integration.py` envia só os vetores; `qdrant_update_collection.py` gera embeddings de `data/tcc_excel_updated.xlsx` (não incluída) na coleção `trendhunter`.
4. **Q&A com LLM**:
   ```bash
   ollama pull llama2
   python src/qa/qa_llama2.py
   ```
   ou abra `notebooks/qa_langchain_llm.ipynb` no Jupyter (o `load_dotenv()` encontra o `.env` na raiz do repositório).

## Resultados de exemplo

| Clusters do K-Means (k = 5) no espaço PCA | Ideias mais próximas de cada centróide |
| --- | --- |
| ![Projeção PCA 2D dos cinco clusters](results/kmeans/pca-2d-1.png) | ![As 5 ideias mais próximas de cada centróide](results/kmeans/centroid.png) |

| Gráfico de silhueta, k = 5 | Grafo de busca semântica para "Smartwatch" |
| --- | --- |
| ![Gráfico de silhueta para k = 5](results/silhouette/silhouette-plot-5.png) | ![Grafo de busca semântica para a consulta Smartwatch](results/semantic-search/graph-smartwatch.png) |

## Observações

- Os comentários do código e parte dos rótulos dos gráficos estão em português, como no TCC original.
- As seções de K-Means e busca semântica foram adaptadas do artigo "Mastering Customer Segmentation with LLM" (Towards Data Science); o notebook segue o tutorial de RAG do LangChain.
- O conteúdo coletado pertence aos editores originais e está incluído apenas para fins de pesquisa.

## Licença

[MIT](LICENSE)
