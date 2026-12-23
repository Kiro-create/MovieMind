<div align="center">

# 🎬 MovieMind

### Discover movies through natural language.

**An Arabic-focused conversational movie discovery system powered by Natural Language Processing and Hybrid Information Retrieval.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-7C3AED?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge)
![Arabic](https://img.shields.io/badge/Language-Arabic-16803C?style=for-the-badge)

[Overview](#-overview) • [Features](#-key-features) • [Architecture](#-system-architecture) • [Getting Started](#-getting-started)

</div>

---

## 🍿 Overview

Live demo: https://73ffc832431f807ac6.gradio.live/

Finding the right movie should be as simple as describing what you want to watch.

**MovieMind** is an NLP-based conversational movie discovery system that helps users search for movies using natural-language queries in Arabic. Instead of relying exclusively on exact keyword matches, it combines lexical and semantic retrieval techniques to find relevant movies based on their descriptions and metadata.

The project covers an end-to-end NLP workflow, from dataset preparation and machine translation to text representation, hybrid ranking, retrieval evaluation, and an interactive chatbot.

## ✨ Key Features

- **Arabic natural-language search** — discover movies using conversational queries.
- **Bilingual movie data** — English movie information enriched with Arabic translations and search aliases.
- **Arabic NLP preprocessing** — normalization, tokenization, stop-word removal, and stemming.
- **Hybrid retrieval** — combines traditional lexical representations with semantic embeddings.
- **Conversational interface** — interact with the movie discovery system through Gradio.
- **Retrieval evaluation** — compare retrieval approaches using labeled evaluation queries.
- **Standalone notebook** — the main chatbot notebook embeds the required catalogue and supporting data.

## 📊 Dataset at a Glance

<div align="center">

| 🎥 Movie records | 🔎 Evaluation queries | 🏷️ Name and title alias candidates |
| :---: | :---: | :---: |
| **9,364** | **305** | **23,098** |

</div>

The catalogue contains movie descriptions and metadata, enriched with Arabic translations and alternative name and title representations to support more flexible search.

## 🧠 What's Implemented

| Component | Implementation |
| --- | --- |
| Data preparation | Dataset cleaning, validation, and language detection |
| Machine translation | NLLB and OPUS-MT translation pipelines |
| Arabic preprocessing | Text normalization, tokenization, stop-word removal, stemming, and digit normalization |
| Lexical retrieval | Bag of Words (BoW) and TF-IDF |
| Semantic retrieval | FastText and E5 embeddings |
| Hybrid ranking | Combining retrieval signals to rank relevant movies |
| Evaluation | Labeled queries and retrieval performance comparison |
| User interface | Interactive conversational chatbot using Gradio |

## 🏗 System Architecture

```mermaid
flowchart TD
    A[Original Movie Dataset] --> B[Data Preparation and Validation]
    B --> C[Arabic Translation and Metadata Enrichment]
    C --> D[Prepared Movie Catalogue]
    D --> E[Text Preprocessing]
    E --> F[Lexical Retrieval: BoW and TF-IDF]
    E --> G[Semantic Retrieval: FastText and E5]
    U[User Query] --> Q[Query Processing]
    Q --> F
    Q --> G
    F --> H[Hybrid Ranking]
    G --> H
    H --> I[Relevant Movie Results]
    I --> J[Conversational Gradio Interface]
```

## 💬 Example Queries

Examples of natural-language movie searches:

| Arabic query | Search intent |
| --- | --- |
| اقترح لي أفلام خيال علمي | Science fiction movies |
| عايز فيلم عن السفر عبر الزمن | Movies about time travel |
| أفلام أكشن من التسعينات | Action movies from the 1990s |
| أفلام عن الفضاء والمغامرات | Space and adventure movies |

*Illustrative queries, not recorded chatbot outputs.*

## 📁 Repository Structure

```text
MovieMind/
├── data_cleaned/       # Cleaned datasets
├── milestone 1/        # Initial dataset preparation and project work
├── milestone 2/        # Advanced NLP and chatbot development
├── video/              # Demo video
├── MovieMind_Final_Project_Report.pdf 
└── README.md
```

### Main Notebooks

| Notebook | Purpose |
| --- | --- |
| `Moviemind_Chatbot.ipynb` | Main standalone retrieval and conversational chatbot pipeline |
| `MovieMind_Data_Preparation_and_Preprocessing.ipynb` | Original dataset preparation, translation, preprocessing, and quality validation |

The preparation notebook documents the original data-building workflow. Selected outputs from that workflow are embedded in the main chatbot notebook, so the preparation notebook does not need to be executed before every chatbot session.

## 🚀 Getting Started

1. Clone or download this repository.

   ```bash
   git clone https://github.com/Kiro-create/MovieMind.git
   ```

2. Open `Moviemind_Chatbot.ipynb` in [Google Colab](https://colab.research.google.com/).
3. Select a GPU runtime if available, to accelerate model inference.
4. Select **Runtime → Run all** to initialize the pipeline.
5. Open the Gradio interface generated by the notebook and enter a movie query.

> **Note:** The main notebook includes the required movie data. An internet connection may be needed to install dependencies and download pretrained models. Initialization time depends on the runtime and available hardware.

## 🛠 Technology Stack

| Area | Technologies |
| --- | --- |
| Development | Python, Jupyter Notebook, Google Colab |
| NLP | Arabic text preprocessing, BoW, TF-IDF |
| Translation | NLLB, OPUS-MT |
| Embeddings | FastText, E5 |
| Retrieval | Lexical search, semantic search, hybrid ranking |
| Interface | Gradio |

## 🎓 Academic Context

Developed as part of the **Natural Language Processing course at Egypt University of Informatics (EUI)**.

MovieMind demonstrates how linguistic preprocessing, machine translation, vector representations, and information retrieval can be integrated into a practical conversational application.

---

<div align="center">

**MovieMind — Find your next movie, one conversation at a time.**

⭐ If you find this project interesting, consider starring the repository.

</div>
