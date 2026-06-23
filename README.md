# 🧠 Autonomous AI Research Assistant

An AI-powered research system that allows users to upload PDFs and perform intelligent analysis including summarization, comparison, research gap detection, idea generation, and knowledge graph visualization.

---

## 🚀 Features

### 📄 PDF Processing

- Upload multiple research papers
- Automatic text extraction using PyMuPDF
- Chunking + embedding generation
- FAISS-based vector storage

---

### 🤖 AI Capabilities

#### 💬 Ask Questions (RAG)

- Query research papers using natural language
- Uses FAISS + Gemini for context-aware answers

#### 📚 Summarization

- Structured summaries:
  - Problem
  - Methodology
  - Results
  - Limitations

#### ⚖️ Compare Papers

- Compare two selected PDFs
- Outputs structured differences:
  - Approach
  - Performance
  - Strengths / Weaknesses

#### 🧩 Research Gaps

- Identifies:
  - Gaps
  - Limitations
  - Future opportunities

#### 💡 Research Agent

- Generates:
  - Novel idea
  - Hypothesis
  - Methodology
  - Experiment plan

---

### 🕸️ Knowledge Graph

- Extracts entities and relationships from research papers
- Interactive graph visualization using react-force-graph
- Zoom, drag, and explore relationships

---

## 🏗️ Tech Stack

### Backend

- FastAPI
- FAISS (Vector Search)
- Sentence Transformers (Embeddings)
- Google Gemini API
- PyMuPDF (PDF parsing)

### Frontend

- React (Vite)
- Axios
- Tailwind CSS
- react-force-graph-2d

---

## 📂 Project Structure

```id="proj_struct2"
project-root/
│
├── backend/
│   ├── routes/
│   ├── services/
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── package.json
│
└── README.md
```

---

## ⚙️ Setup Instructions

### 🔹 Backend

```bash id="backend_setup2"
cd backend
python -m venv venv
venv\Scripts\activate   # Windows

pip install -r requirements.txt
```

Run backend:

```bash id="run_backend2"
uvicorn main:app --reload
```

---

### 🔹 Frontend

```bash id="frontend_setup2"
cd frontend
npm install
npm install react-force-graph-2d
npm run dev
```

---

## 🧠 How It Works

1. Upload PDFs
2. Text is extracted and split into chunks
3. Chunks converted into embeddings
4. Stored in FAISS vector database
5. Queries processed using RAG pipeline
6. Gemini generates responses

---

## 🔥 Key Highlights

- End-to-end RAG pipeline
- Multi-document intelligence system
- PDF-aware operations (select specific documents)
- Interactive knowledge graph visualization
- Modular backend (services + routes architecture)

---

## 📌 Future Improvements

- Persistent storage for FAISS
- Better graph visualization (tooltips, filtering)
- Chat history memory
- UI/UX enhancements

---
