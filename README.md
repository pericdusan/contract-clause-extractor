# 📄 Contract Clause Extractor

Hey! 👋 Welcome to the **Contract Clause Extractor**.

This is a backend web service that leverages Large Language Models (LLMs) to automatically extract specific clauses and metadata (like parties involved, dates, etc.) from legal documents in PDF and DOCX formats.

It exposes a clean, fast API built with **FastAPI**, stores the structured data in **SQLite**, and uses **DeepSeek's API** under the hood for reliable JSON-based context extraction. Whether you're looking to automate contract review or just poking around the code to see how it works, you've come to the right place.

## ✨ Features

- **Multi-Format Support**: Upload `.pdf` or `.docx` files seamlessly.
- **AI-Powered Extraction**: Uses the `openai` Python SDK (pointing to DeepSeek) to intelligently identify and pull clauses and metadata.
- **Structured Output**: Guarantees strict JSON schema responses using Pydantic and LLM provider JSON-mode features.
- **Clean Architecture**: Designed with a clear separation of concerns (Routers -> Services -> Repositories).
- **Docker-Ready**: Fully containerized for instant, zero-hassle deployment.

## 🛠️ Tech Stack

- **Framework**: FastAPI (Python 3.9+)
- **Database**: SQLite (async via `aiosqlite`)
- **Data Validation**: Pydantic v2
- **AI Integration**: OpenAI SDK (configured for DeepSeek)
- **Document Parsing**: `pypdf`, `python-docx`
- **Testing**: `pytest`

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.9+ installed. You'll also need a DeepSeek API key.

### Local Development

1. **Clone & Virtual Environment**

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

2. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Environment**
   Create a `.env` file in the project root:

   ```env
   DB_PATH=./data.db
   DEEPSEEK_API_KEY=your_api_key_here
   ```

4. **Run the App**
   ```bash
   uvicorn main:app --port 8001
   ```
   The API will be available at `http://localhost:8001`. The database (`data.db`) and its tables are automatically initialized on startup!

### Docker

Prefer containers? You can run the entire app via Docker:

```bash
docker build -t contract-clause-extractor .
docker run -e DB_PATH=data.db -e DEEPSEEK_API_KEY=your_api_key_here -p 80:80 contract-clause-extractor
```

## 🎮 Trying it out (End-to-End Demo)

If you just want to see it in action without manually firing API requests, use the provided demo scripts:

```bash
# Ensure your API is running first (locally on 8001 or via Docker on 80)
# Then run:
python demo_e2e.py path/to/sample.pdf --api http://localhost:8001
```

The script will upload the document, print the extracted LLM payload, list extractions, and try to fetch one by its ID.

## 📡 API Overview

Here's a quick look at the main endpoints.

- **`POST /api/extract`**
  Upload a document (`multipart/form-data`) to extract clauses.

  ```bash
  curl -X POST -F "document=@sample.pdf" http://localhost:8001/api/extract
  ```

- **`GET /api/extractions?pageNum=1&pageSize=10`**
  Fetch a paginated list of all extractions.

- **`GET /api/extractions/{document_id}`**
  Retrieve all extracted data associated with a specific document.

## 🏗️ Architecture & Design Decisions

I built this with a strong focus on maintainability, modularity, and testability. Here are some of the key architectural choices:

- **Repository & Service Layers**: Instead of bloated routers, the business logic is encapsulated in the Service layer, which orchestrates calls to the Repository layer. The repositories handle the raw SQL queries. This decoupled approach makes unit testing and future migrations much easier.
- **Pydantic Validation**: Pydantic v2 handles all our data validation and normalization at the model layer before it ever touches the database.
- **Async Database**: Using `aiosqlite` leverages FastAPI's async capabilities natively, ensuring local API calls stay fast and non-blocking.
- **JSON Storage for Metadata**: Metadata (like "parties involved") is stored as JSON in a SQLite `TEXT` column. This avoids unnecessary relational complexity for flexible fields while keeping database queries localized.

### Architecture Flow

```mermaid
flowchart TD
    Client["Client\n(Browser/CLI)"] -- "POST (Upload)" --> Router["FastAPI Router\n/api/extract"]
    Router -- "Extract Text" --> Parser["Parser\n(pypdf / python-docx)"]
    Router -- "Prompt LLM" --> LLM["LLM API\n(DeepSeek)"]
    Router -- "Save Payload" --> Service["Service Layer\n(Orchestration)"]
    Service --> Repos["Repository Layer\n(SQL queries)"]
    Repos --> DB[("SQLite DB\n(aiosqlite)")]

    Client_Get["Client"] -- "GET" --> Get_Router["FastAPI Router\n/api/extractions"]
    Get_Router --> Service
```

## 🧪 Testing

The test suite skips external APIs by monkeypatching the LLM functionality and extraction services, ensuring they run fast, deterministically, and don't cost tokens. They also run entirely against an ephemeral, in-memory SQLite database.

```bash
pytest -q
```

## 🔮 Future Improvements

If I were to expand this further, here is what I would tackle next:

- **Production-Ready DB**: Swap SQLite for PostgreSQL (with an async driver and robust migrations like Alembic).
- **Advanced Text Parsing**: Implement OCR integration for scanned PDFs and more complex document layouts.
- **Performance & Observability**: Introduce API rate limiting, caching, and comprehensive logging/metrics for LLM requests.
- **Query Optimization**: Add DB indexing on text vectors or metadata fields for faster advanced searching.
