# Ask-IT: University Student Help Desk Platform

**Ask-IT** (also known as **CSJMU-Sahayak**) is an AI-powered PDF Retrieval-Augmented Generation (RAG) platform designed for universities to provide instant document-based assistance to students. Administrators upload institutional documents (prospectuses, handbooks, policies, circulars), and students can ask natural-language questions to get accurate, cited answers.

---

## Features

- **Document Upload & Indexing** — Upload PDFs; the system chunks, embeds, and stores them in a Qdrant vector database.
- **Natural Language Q&A** — Students ask questions in plain English; the system retrieves relevant context and generates answers using GPT-4.1-mini.
- **Citations with Page Numbers** — Every answer references specific pages from the source document.
- **Chat History** — Conversation history is preserved during the session.
- **Multi-Document Support** — Process multiple PDFs; each gets its own vector collection.
- **Secure Configuration** — API keys managed via Streamlit secrets or environment variables.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Streamlit |
| LLM | OpenAI GPT-4.1-mini |
| Embeddings | OpenAI text-embedding-3-large |
| Vector DB | Qdrant (Cloud or self-hosted) |
| Document Processing | LangChain (PyPDFLoader, RecursiveCharacterTextSplitter) |
| Orchestration | Docker Compose (for Qdrant) |

---

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Student    │────▶│  Streamlit   │────▶│   OpenAI    │
│  (Browser)  │     │   Dashboard  │     │  (Chat LLM) │
└─────────────┘     └──────┬───────┘     └──────┬──────┘
                           │                    │
                    ┌──────▼───────┐     ┌──────▼──────┐
                    │   Qdrant     │◀───▶│  OpenAI     │
                    │  Vector DB   │     │ Embeddings  │
                    └──────────────┘     └─────────────┘
                           ▲
                    ┌──────┴───────┐
                    │   Admin      │
                    │  (Uploads    │
                    │   PDFs)      │
                    └──────────────┘
```

---

## Quick Start

### Prerequisites
- Python 3.10+
- OpenAI API key
- Qdrant Cloud account (or local Qdrant via Docker)

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd Ask-IT

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Configuration

Create `.streamlit/secrets.toml` (or set environment variables):

```toml
OPENAI_API_KEY = "sk-..."
QDRANT_URL = "https://your-cluster.qdrant.tech"
QDRANT_API_KEY = "your-qdrant-api-key"
```

Or use `.env`:
```env
OPENAI_API_KEY=sk-...
QDRANT_URL=https://your-cluster.qdrant.tech
QDRANT_API_KEY=your-qdrant-api-key
```

### Run Qdrant (Docker)

```bash
docker-compose up -d
# Qdrant available at http://localhost:6333
```

### Launch Application

```bash
streamlit run dashboard.py
```

Open http://localhost:8501 in your browser.

---

## Usage

### For Administrators
1. Open the app → **Upload Your PDF Document**
2. Select a PDF (prospectus, handbook, policy doc, etc.)
3. Click **Process PDF** — the document is chunked, embedded, and indexed
4. Click **Start Chatting!** to test

### For Students
1. After a PDF is processed, the chat interface appears
2. Type questions like:
   - "What are the admission requirements for B.Tech?"
   - "When is the last date to apply for hostel?"
   - "What is the refund policy for course withdrawal?"
3. View answers with page references
4. Access conversation history in the sidebar

---

## Project Structure

```
Ask-IT/
├── dashboard.py              # Main Streamlit application
├── docker-compose.yml        # Qdrant vector database
├── requirements.txt          # Python dependencies
├── .streamlit/
│   └── secrets.toml          # API keys (not committed)
├── .env                      # Environment variables (not committed)
└── .venv/                    # Virtual environment (ignored)
```

---

## Configuration Options

| Variable | Description | Required |
|----------|-------------|----------|
| `OPENAI_API_KEY` | OpenAI API key for embeddings & chat | Yes |
| `QDRANT_URL` | Qdrant cluster URL (e.g., `https://xxx.qdrant.tech`) | Yes |
| `QDRANT_API_KEY` | Qdrant API key | Yes |

---

## Customization

- **Chunk size/overlap**: Modify `RecursiveCharacterTextSplitter` params in `process_pdf()` (default: 1000/400)
- **Retrieval count**: Change `k` in `similarity_search(query, k=4)`
- **LLM model**: Update `model="gpt-4.1-mini"` in `search_and_generate_response()`
- **Embedding model**: Update `model="text-embedding-3-large"` in `get_embedding_model()`

---

## Deployment

### Streamlit Cloud
1. Push to GitHub
2. Connect repo to Streamlit Cloud
3. Add secrets in Streamlit dashboard
4. Deploy

### Docker (Full Stack)
```dockerfile
# Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8501
CMD ["streamlit", "run", "dashboard.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

```bash
docker build -t ask-it .
docker run -p 8501:8501 --env-file .env ask-it
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Missing required configuration" | Verify all three secrets/env vars are set |
| Qdrant connection error | Check `QDRANT_URL` and `QDRANT_API_KEY`; ensure cluster is running |
| OpenAI API error | Verify API key has credits; check model name |
| PDF processing fails | Ensure PDF is not password-protected; try a smaller file |

---

## License

MIT License — feel free to use and modify for your institution.

---

## Contributing

1. Fork the repo
2. Create a feature branch
3. Commit changes
4. Open a Pull Request

---

## Support

For issues or feature requests, open a GitHub issue or contact the maintainers.
