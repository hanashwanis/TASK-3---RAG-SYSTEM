# 🌊 Underwater Research RAG Assistant

An intelligent **Retrieval-Augmented Generation (RAG)** system that answers questions using research papers on underwater image segmentation, marine debris detection, and semantic segmentation.

Instead of relying only on an LLM's pretrained knowledge, this application retrieves relevant information from ingested research documents using semantic search and generates context-grounded answers with Google Gemini.

## 🎯 Project Overview

The Underwater Research RAG Assistant allows users to ask questions about research papers and receive answers based on the actual document content.

The system uses:
- PDF document extraction
- Token-based text chunking
- Sentence Transformer embeddings
- ChromaDB vector storage
- Semantic similarity search
- Gemini-powered answer generation

It also provides a comparison between a normal LLM response and a RAG-based response.

## ✨ Key Features

- **Document Ingestion:** Ingests real research papers in PDF format.
- **Intelligent Chunking:** Splits documents into approximately 500-token chunks with 80-token overlap.
- **Semantic Embeddings:** Generates vector embeddings using Sentence Transformers.
- **Vector Database:** Stores and manages embeddings using ChromaDB.
- **Semantic Retrieval:** Retrieves the top-k most relevant document chunks based on user queries.
- **Grounded Generation:** Uses retrieved document content as context for Gemini.
- **Source Citations:** Includes source document names and page references in generated answers.
- **RAG vs. Plain LLM:** Compares answers generated with document retrieval against answers generated without document context.
- **Interactive Interface:** Provides a Streamlit-based user interface.

## 🏗️ System Architecture

```text
       Research Documents (PDF)
                 |
                 v
         PDF Text Extraction
                 |
                 v
          Text Chunking
        (500 tokens, 80 overlap)
                 |
                 v
       Sentence Transformer
          Embeddings
                 |
                 v
          ChromaDB
       Vector Database
                 |
                 |
        User Question
                 |
                 v
       Question Embedding
                 |
                 v
       Similarity Search
                 |
                 v
       Top-K Relevant Chunks
                 |
                 v
       Context + User Query
                 |
                 v
          Google Gemini
                 |
                 v
       Grounded Answer
       + Source Citations
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| ChromaDB | Vector database |
| Sentence Transformers | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| Google Gemini API | LLM-based answer generation |
| PyPDF | PDF text extraction |
| Tiktoken | Token-based chunking |
| Python-dotenv | Environment variable management |

## 📚 Research Documents

The project uses three research papers:

1. **SUIM – Semantic Segmentation of Underwater Imagery: Dataset and Benchmark**
   - https://arxiv.org/abs/2004.01241

2. **TrashCan – A Semantically-Segmented Dataset towards Visual Detection of Marine Debris**
   - https://arxiv.org/abs/2007.08097

3. **SegFormer – Simple and Efficient Design for Semantic Segmentation with Transformers**
   - https://arxiv.org/abs/2105.15203

Additional PDF, TXT, and Markdown documents can be added to the `data/` directory.

## 📊 Current Project Results

The initial document ingestion was successfully completed.

| Metric | Result |
|---|---:|
| Research documents | 3 |
| Extractable pages processed | 33 |
| Text chunks generated | 94 |
| Chunk size | 500 tokens |
| Chunk overlap | 80 tokens |
| Retrieved chunks (default top-k) | 4 |
| Vector database | ChromaDB |

**Note:** These are the results of the initial ingestion run. Retrieval and generation quality should be evaluated separately.

## 📁 Project Structure

```text
underwater_rag_project/
│
├── data/
│   └── Research PDFs
│
├── .chroma/
│   └── Local vector database
│
├── app.py
│   └── Streamlit application
│
├── rag_core.py
│   └── Core RAG pipeline
│
├── ingest.py
│   └── Document ingestion and indexing
│
├── download_docs.py
│   └── Research paper downloader
│
├── test_retrieval.py
│   └── Retrieval testing
│
├── requirements.txt
│   └── Python dependencies
│
├── .env.example
│   └── Environment variable template
│
├── .gitignore
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd underwater_rag_project
```

### 2. Create a virtual environment

For Windows:

```powershell
py -3.12 -m venv .venv
```

Activate it:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Download research documents

```bash
python download_docs.py
```

### 5. Configure Gemini API

Create an API key through Google AI Studio:

https://aistudio.google.com/apikey

Create a `.env` file in the project root.

Add:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
GEMINI_MODEL=gemini-3.8-flash
```

Replace the placeholder with your actual API key. Use a model currently available to your API account if this model is unavailable.

**Important:** Never upload your `.env` file or expose your API key publicly.

### 6. Ingest documents

```bash
python ingest.py
```

This process:
1. Extracts text from research PDFs.
2. Splits text into overlapping chunks.
3. Generates embeddings.
4. Stores the vectors in ChromaDB.

To rebuild the vector database:

```bash
python ingest.py --force
```

### 7. Test document retrieval

```bash
python test_retrieval.py
```

This tests retrieval independently of Gemini generation.

### 8. Launch the application

```bash
streamlit run app.py
```

Open the local Streamlit URL displayed in the terminal.

## 🧪 Example Questions

Try asking:

1. What is the SUIM dataset and how is it organized?
2. What are the two versions of the TrashCan dataset?
3. What are the major contributions of the TrashCan dataset?
4. Explain the architecture of SegFormer.
5. What are the challenges involved in underwater image segmentation?

## 🔬 RAG vs. Plain LLM Comparison

The application provides two answer-generation approaches.

**Without RAG:**
- Sends the question directly to Gemini.
- Uses the model's general pretrained knowledge.
- Does not retrieve information from the project documents.

**With RAG:**
- Converts the question into an embedding.
- Retrieves relevant chunks from ChromaDB.
- Supplies retrieved document excerpts to Gemini.
- Instructs the model to answer using the supplied evidence.
- Requests source and page citations.

This comparison demonstrates how document retrieval can improve answers to questions that depend on specific research documents.

## 🔐 Security

- API keys are stored in `.env`.
- `.env` is excluded through `.gitignore`.
- The local ChromaDB directory is excluded from Git.
- Never commit credentials or private documents.

## 🚀 Future Enhancements

- Support for additional research document formats.
- OCR support for scanned research papers.
- Advanced reranking for improved retrieval relevance.
- Hybrid search combining keyword and semantic retrieval.
- Multi-document conversational memory.
- Improved source verification and citation evaluation.
- Cloud deployment for public access.

## 👨‍💻 Author

**Hanash Wanis A F**

B.Tech – Information Technology

Interested in Artificial Intelligence, Machine Learning, Generative AI, and Large Language Models.

---

⭐ If you find this project interesting, consider giving the repository a star!
