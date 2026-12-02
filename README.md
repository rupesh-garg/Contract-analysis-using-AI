# AI Contract Reviewer (Contract Analysis Using AI)

An AI-powered web application for analyzing and reviewing legal contracts. Upload a PDF contract to extract text and receive automated AI-driven analysis powered by Google Gemini.

## Branches

- **`main` (Current):** Cloud API key version powered by the **Google Gemini API** (requires a `GEMINI_API_KEY`).
- **`ollama`:** Local LLM version powered by **Ollama** (runs locally with no external API key required).
## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Google GenAI (`google-genai`), `pypdf`, `python-dotenv`
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS

## Project Structure

```
Contract-analysis-using-AI/
├── backend/
│   ├── main.py              # FastAPI application and API endpoints
│   ├── requirements.txt     # Python dependencies
│   ├── .env.example         # Environment variable template
│   ├── test_api.py          # API tests
│   └── ...
├── frontend/
│   ├── src/                 # Next.js application source
│   ├── package.json         # Node.js dependencies and scripts
│   ├── next.config.ts       # Next.js configuration
│   └── ...
├── .gitignore
└── README.md
```

## Setup Instructions

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- A Google Gemini API key

### Backend Setup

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

4. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and replace `your_gemini_api_key_here` with your actual `GEMINI_API_KEY`.

5. Start the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```
   The backend API will be available at `http://localhost:8000`.

### Frontend Setup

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
