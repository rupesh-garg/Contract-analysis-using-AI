# AI Contract Reviewer (Contract Analysis Using AI)

An AI-powered web application for analyzing and reviewing legal contracts. Upload a PDF contract to extract text and receive automated AI-driven analysis powered by a local **Ollama** LLM (`gemma3:4b`).

## Branches

- **`main`:** Cloud API key version powered by the **Google Gemini API** (requires a `GEMINI_API_KEY`).
- **`ollama` (Current):** Local LLM version powered by **Ollama** (`gemma3:4b`), running completely locally with no external API key required.

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Ollama (`gemma3:4b`), `requests`, `pypdf`, `python-dotenv`
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS

## Project Structure

```
Contract-analysis-using-AI/
├── backend/
│   ├── main.py             # FastAPI application and API endpoints
│   ├── requirements.txt    # Python dependencies
│   ├── .env.example        # Environment variable notes
│   ├── test_api.py         # API tests
│   └── ...
├── frontend/
│   ├── src/                # Next.js application source
│   ├── package.json        # Node.js dependencies and scripts
│   ├── next.config.ts      # Next.js configuration
│   └── ...
├── .gitignore
└── README.md
```

## Setup Instructions

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- [Ollama](https://ollama.com/) installed locally

### 1. Ollama Setup

1. Install Ollama from [ollama.com](https://ollama.com/).
2. Pull the required model:
   ```bash
   ollama pull gemma3:4b
   ```
3. Ensure the Ollama service is running locally (default: `http://localhost:11434`):
   ```bash
   ollama serve
   ```

### 2. Backend Setup

1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. *(Optional)* No external API key is required for the `ollama` branch. See `backend/.env.example` for details.

5. Start the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```
   The backend API will be available at `http://localhost:8000`.

### 3. Frontend Setup

1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser to use the application.
