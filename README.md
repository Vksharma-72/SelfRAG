# Self+Web RAG Agent

A lightweight RAG agent that decides whether to answer from general knowledge, retrieve from your PDFs (FAISS), or fall back to web search (Tavily).

![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg) ![LangGraph](https://img.shields.io/badge/langgraph-agents-green.svg) ![FastAPI](https://img.shields.io/badge/fastapi-api-009688.svg) ![Streamlit](https://img.shields.io/badge/streamlit-UI-FF4B4B.svg) ![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)

---

## Overview

The agent follows a 3-path flow:

1. **General knowledge** — if no external info needed
2. **FAISS vector store** — retrieve from your indexed PDF documents
3. **Tavily web search** — fallback when no relevant docs are found

---

## Quick Start

```bash
git clone <your-repo-url>
cd <your-repo-name>
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Create `.env` with your API keys:

```env
OPENAI_API_KEY=sk-your-key
TAVILY_API_KEY=tvly-dev-your-key
```

Run:

```bash
./start.sh
```

or start separately:
- Backend: `uvicorn app.main:app --port 8000`
- Frontend: `streamlit run frontend/streamlit_app.py --port 8501`

Visit: `http://localhost:8000/query` (API) or `http://localhost:8501` (UI).

---

## Usage

```python
import requests
resp = requests.post("http://localhost:8000/query", json={"q": "Your question"})
print(resp.json()["answer"])
```

The agent automatically chooses the best path: direct answer, PDF retrieval, or web search.

---

## Project Structure (key files)

```
app/         # FastAPI backend, agents, services
DOCS/        # Source PDF for FAISS vector store
frontend/    # Streamlit chat UI
start.sh     # One-command startup
```

---

## Tech Stack

- **Orchestration**: LangGraph, LangChain
- **LLM**: OpenAI gpt-4o-mini
- **Embeddings**: text-embedding-3-large
- **Vector Store**: FAISS (local)
- **Web Search**: Tavily
- **Backend**: FastAPI
- **Frontend**: Streamlit
- **Language**: Python 3.11+

---

## License

MIT. See [LICENSE](LICENSE) for details.
