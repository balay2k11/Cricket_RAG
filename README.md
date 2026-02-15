# 🏏 Cricket RAG -- AI Team Generator & Match Scheduler

AI-powered Cricket Tournament Automation using **Streamlit + FAISS (RAG
Architecture)**.

Upload a player list (PDF/DOCX) → Automatically generate:

-   ✅ Balanced Teams\
-   ✅ Match Schedule\
-   ✅ Vector Search (RAG Player Query)\
-   ✅ JSON Export

------------------------------------------------------------------------

## 🧠 Architecture Overview

### High-Level Flow

Upload PDF/DOCX\
→ Text Extraction (pdfplumber / python-docx)\
→ Player Parsing (Name, Role, Rating)\
→ FAISS Vector Store (Embeddings + Metadata)\
→ Team Generator (Snake Draft)\
→ Match Scheduler (Round Robin / BO3)\
→ JSON Export

------------------------------------------------------------------------

## 🧩 Mermaid Architecture Diagram

``` mermaid
flowchart TD

A[Upload PDF/DOCX] --> B[Text Extraction]
B --> C[Player Parsing]
C --> D[Structured Player JSON]

D --> E[Embedding Model<br>SentenceTransformers]
E --> F[FAISS Vector Store]

F --> G[RAG Search]
F --> H[Team Generator]

H --> I[Match Scheduler]
I --> J[Export JSON]

G --> J
```

------------------------------------------------------------------------

## 📂 Project Structure

    Cricket_RAG/
    │
    ├── streamlit_app.py
    ├── requirement.txt
    │
    ├── modules/
    │   ├── extract_text.py
    │   ├── parse_players.py
    │   ├── rag_store.py
    │   ├── team_builder.py
    │   └── scheduler.py
    │
    └── data/
        ├── uploads/
        └── store/
            ├── players.faiss
            └── players_meta.json

------------------------------------------------------------------------

## 🚀 Installation

``` bash
git clone <your-repo-url>
cd Cricket_RAG
python -m venv crick_rag
crick_rag\Scripts\activate
pip install -r requirement.txt
streamlit run streamlit_app.py
```

------------------------------------------------------------------------

## 🔍 Features

-   PDF & DOCX Upload
-   Automatic Player Extraction
-   FAISS Vector Search (RAG)
-   Balanced Team Generation
-   Match Scheduling
-   JSON Export
-   Persistent Vector Storage

------------------------------------------------------------------------

## 📌 Author

Balamurugan\
AI Offline Class -- Cricket RAG POC
