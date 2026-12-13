
# RewindAI – RAG-Based Lecture Q&A System

**Ask questions about YouTube lectures and get context-aware answers using Retrieval-Augmented Generation (RAG).**

## About the Project

RewindAI is a Retrieval-Augmented Generation (RAG) application that allows users to interact with educational video content through natural-language questions.

Users can load YouTube playlists, retrieve relevant transcript information, and ask questions about lecture content instead of manually searching through lengthy videos.

The project started as a workshop build and was extended with a React-based frontend and additional playlist-ingestion functionality.

## Key Features

- **YouTube Playlist Ingestion:** Load lecture content from YouTube playlists.
- **Natural Language Q&A:** Ask questions about lecture content.
- **Hybrid Retrieval:** Combine vector similarity search with keyword-based retrieval.
- **Context-Aware Responses:** Generate answers using retrieved transcript context.
- **Multiple Playlist Support:** Load and query different playlists.
- **Live Ingestion Progress:** Receive real-time progress updates while playlists are being processed.
- **React Frontend:** Interactive frontend for interacting with the application.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Python, FastAPI |
| Embeddings | Sentence Transformers |
| Vector Database | ChromaDB |
| Retrieval | Hybrid Vector + Keyword Search |
| LLM | Groq API |
| Transcript Extraction | youtube-transcript-api |

## How It Works

1. The user provides a YouTube playlist.
2. The backend extracts video transcripts.
3. Transcript content is divided into smaller chunks.
4. Embeddings are generated using Sentence Transformers.
5. Embeddings and associated content are stored in ChromaDB.
6. When a user asks a question, the retrieval system finds relevant transcript chunks using hybrid retrieval.
7. The retrieved context is passed to the language model.
8. The model generates an answer based on the relevant lecture content.

## My Contributions

This project originated as a workshop build. I extended it by:

- Rebuilding the frontend using React.
- Implementing multi-playlist ingestion functionality.
- Integrating live ingestion progress updates from the backend.
- Extending the existing application beyond the original workshop implementation.

## Installation and Setup

### Prerequisites

- Python 3.11+
- Node.js and npm
- Groq API key

### Backend Setup

```bash
cd solution/backend

python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file using `.env.example` and add your API key:

```env
GROQ_API_KEY=your_api_key_here
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

### Frontend Setup

Navigate to the React frontend directory:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by the development server.

> Adjust the frontend directory and commands if your repository uses a different structure.

## Future Improvements

- Timestamp-based citations for answers.
- Improved retrieval evaluation and optimization.
- Conversation history and session management.
- Support for additional learning materials.

---

**Note:** RewindAI is an extension of a workshop project, with additional features and improvements developed independently.
