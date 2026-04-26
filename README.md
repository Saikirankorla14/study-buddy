# Study Buddy — AI-Powered Study App

Built with **FastAPI** + **Groq (LLaMA 3.3 70B)** + Vanilla HTML/CSS/JS.
The Groq API key lives only on the server — never exposed to the browser.

---

## Project Structure

```
study-buddy/
├── backend/
│   ├── main.py           # FastAPI app
│   ├── requirements.txt  # Python dependencies
│   └── .env              # Your API key goes here (never commit this!)
└── frontend/
    └── index.html        # Full frontend (no API key)
```

---

## Setup

### 1. Get a free Groq API Key
Go to https://console.groq.com/keys → Sign up → Create key

### 2. Configure the backend
```bash
cd backend
```
Open `.env` and replace the placeholder:
```
GROQ_API_KEY=gsk_your_actual_key_here
```

### 3. Install dependencies & run the backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```
Backend runs at: http://localhost:8000
API docs at:     http://localhost:8000/docs

### 4. Open the frontend
Just open `frontend/index.html` in your browser.
- Set Backend URL to `http://localhost:8000`
- Click "Test connection" → dot turns green
- Paste notes → generate flashcards, quiz, or chat!

---

## API Endpoints

| Method | Endpoint       | Description                  |
|--------|----------------|------------------------------|
| GET    | /              | Health check                 |
| POST   | /flashcards    | Generate flashcards from notes |
| POST   | /quiz          | Generate quiz from notes     |
| POST   | /chat          | Chat with context from notes |

---

## Security

- API key is stored in `.env` — only the server reads it
- Add `.env` to `.gitignore` before pushing to GitHub
- For production, set `allow_origins` in CORS to your frontend domain

---

## Resume Description

> Built a full-stack AI study assistant with a Python FastAPI backend and Groq LLaMA 3.3 70B integration, featuring secure server-side API key management, flashcard generation, adaptive MCQ quizzes with scoring, and context-aware chat — all with zero-exposure architecture.
