# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Full-stack RAG (Retrieval-Augmented Generation) chatbot that answers questions about course materials using semantic search (ChromaDB) and Claude AI. Python/FastAPI backend with a vanilla JS frontend.

## Commands

```bash
# Install dependencies
uv sync

# Run the application (from project root)
./run.sh
# Or manually:
cd backend && uv run uvicorn app:app --reload --port 8000

# Access points
# Web UI: http://localhost:8000
# API docs: http://localhost:8000/docs
```

There are no tests in this repository.

## Architecture

**Backend (`backend/`)** — FastAPI application serving both the API and static frontend files.

- `app.py` — FastAPI routes (`POST /api/query`, `GET /api/courses`, `GET /` for static files). On startup, auto-loads all documents from the `docs/` folder.
- `rag_system.py` — Central orchestrator connecting all components: document processing, vector storage, AI generation, session management, and tool execution.
- `vector_store.py` — ChromaDB wrapper with two collections: `course_catalog` (metadata) and `course_content` (chunks). Uses `all-MiniLM-L6-v2` embeddings. Persistent storage at `backend/chroma_db/`.
- `document_processor.py` — Parses structured course text files into `Course` and `CourseChunk` objects. Chunks by sentences (800 chars, 100 overlap). Detects lesson boundaries via regex.
- `ai_generator.py` — Anthropic Claude integration using tool-use pattern. Claude decides when to call search tools to find relevant content before generating answers. Temperature 0, max 800 tokens.
- `search_tools.py` — Defines `CourseSearchTool` (implements a Tool interface for Claude's tool_use) and `ToolManager` for registering/executing tools and tracking sources.
- `session_manager.py` — Tracks per-session conversation history (max 2 exchanges).
- `models.py` — Pydantic models: `Lesson`, `Course`, `CourseChunk`.
- `config.py` — Loads settings from `.env`. Key config: `ANTHROPIC_API_KEY`, model name, embedding model, chunk sizes, max results.

**Frontend (`frontend/`)** — Vanilla HTML/CSS/JS SPA. Two-column layout with course stats sidebar and chat area. Uses `marked.js` for markdown rendering. Communicates via fetch to `/api/query` and `/api/courses`.

**Documents (`docs/`)** — Course material text files in a structured format: course title/link/instructor, then lessons with `Lesson N: Title` headers.

## Data Flow

User query → FastAPI `/api/query` → RAGSystem.query() → AIGenerator sends query to Claude with search tools → Claude invokes CourseSearchTool → VectorStore semantic search on ChromaDB → results fed back to Claude → Claude generates final answer with sources → response returned with source attribution.

## Environment

- Python 3.13+, managed with `uv`
- Always use `uv` to run commands and manage dependencies — never use `pip` directly
- Requires `ANTHROPIC_API_KEY` in root `.env` file (see `.env.example`)
