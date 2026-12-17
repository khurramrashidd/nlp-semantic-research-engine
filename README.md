> **This notebook has grown into PaperGalaxy.**
> PaperGalaxy is a free Streamlit app by [Ibtidaa Tech](https://ibtidaatech.com) that maps any research topic from
> arXiv, OpenAlex, Semantic Scholar, PubMed, Europe PMC, Crossref, DOAJ and CORE (or your own PDFs / BibTeX) with the
> same MiniLM + UMAP + K-means idea, plus semantic search, trends, research gaps, Q&A with citations, a literature
> review writer and an MCP server, in English, Hindi and Urdu.
>
> - Live app: https://papergalaxy.streamlit.app
> - New repository: https://github.com/khurramrashidd/PaperGalaxy
>
> This repository keeps the original Colab notebook and is no longer updated.

---

# 🌌 NLP Semantic Landscape Engine: UMAP & Transformer Clustering

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
[![Library: Sentence-Transformers](https://img.shields.io/badge/NLP-Sentence--Transformers-orange)](https://sbert.net/)

## 📌 Project Overview
This project steps away from basic NLP (like sentiment analysis or keyword extraction) and demonstrates a highly advanced **Unsupervised Semantic Search and Clustering Pipeline**. 

The engine dynamically ingests unstructured scientific literature directly from the **arXiv API**. It utilizes a Hugging Face transformer model to convert paragraphs of text into dense mathematical vectors (embeddings), mapping the deep contextual meaning of the research. Finally, it employs advanced manifold learning (UMAP) and unsupervised clustering to automatically group thousands of documents into distinct academic sub-fields, rendering them as a fully interactive 3D semantic galaxy.

## 🛠️ Core Technologies & Algorithms
* **Unstructured Data Ingestion:** Parsing complex XML web endpoints via Python's `urllib` and `ElementTree`.
* **Dense Vector Embeddings:** Deploying `sentence-transformers` (`all-MiniLM-L6-v2`) to capture deep semantic representations, moving beyond outdated Bag-of-Words/TF-IDF limitations.
* **Manifold Dimensionality Reduction:** Utilizing **UMAP (Uniform Manifold Approximation and Projection)** to compress 384-dimensional vector space into 3D space. UMAP is prioritized over PCA or t-SNE due to its superior preservation of global topological structure.
* **Unsupervised Discovery:** Implementing `K-Means` clustering algorithms to automatically find boundaries in the dense vector space without human-labeled training data.
* **Lexical Keyword Extraction:** Using classical NLP (`TfidfVectorizer`) purely as an auxiliary tool to dynamically generate human-readable labels for the AI-discovered clusters.
* **Interactive Data Visualization:** Using `Plotly` to build a professional, dark-mode 3D scatter plot that allows users to physically rotate, zoom, and explore the semantic groupings via hover tooltips.

## 🏗️ Pipeline Execution Flow
1. **Fetch:** Pulls 400 recent papers related to a complex topic (e.g., "Quantum Machine Learning").
2. **Embed:** Transforms each paper's abstract into a 384-length float array.
3. **Compress:** Reduces the 384D mathematical space into X, Y, Z coordinates.
4. **Cluster:** Finds the 5 densest groupings in the math space.
5. **Label:** Scans the text of those clusters to determine *why* the AI grouped them together (e.g., "Oh, this cluster is all about *Neural Networks and Optimization*").
6. **Render:** Outputs the interactive 3D WebGL graph.

## 🚀 How to Run the Project
1. Open a blank environment within **Google Colab**.
2. Run **Cell 1** to install the requisite mathematical libraries (`sentence-transformers`, `umap-learn`, `plotly`).
3. Run **Cell 2**. Watch the terminal output as the script pings the arXiv servers, downloads the latest research, vectorizes the language, and renders the 3D galaxy directly in your browser.
