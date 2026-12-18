# DocuMind — AI-Powered Document Assistant

A mini hackathon project that lets you upload a **PDF or TXT** document and ask questions about its contents. Answers are grounded in the uploaded document, displayed as text, and can be read aloud.

Built to match the **Hackathon 13OBH (DocuMind)** requirements.

## Features (core)
- **Upload & process**: Upload PDF/TXT files; backend extracts readable text (Multer + pdf-parse / TXT reading).
- **Ask questions**: Type a question or use voice input (Web Speech API).
- **AI answers grounded in the document**: The document text + your question are sent to Groq from the backend using `groq-sdk`; answers are instructed to use only the document.
- **Text + speech**: Answers are shown in chat and can be read aloud (play/pause/stop, auto-read toggle).
- **Backend security**: The LLM API key is stored in `server/.env` and never exposed to the frontend.

## Bonus features included
- **Multilingual**: Choose an answer/voice language (English, Hindi, Spanish, French, German, Tamil, Telugu).
- **Chat history**: Conversations saved in LocalStorage (can be revisited).
- **Incognito mode**: Toggle to keep a session out of history.
- **Document insights**: Quick suggestion prompts for summaries, action items, roles/responsibilities, deadlines.
- **Voice controls**: Mic input, Read aloud, Pause/Resume, Stop, auto-read toggle.

## Tech stack
- **Frontend:** React + Vite (vanilla CSS)
- **Backend:** Node.js + Express
- **File handling:** Multer + pdf-parse + TXT buffer reading
- **LLM:** Groq (`groq-sdk`), called only from backend
- **Speech:** Web Speech API (SpeechRecognition + SpeechSynthesis)

## Project structure
```text
task/
  client/   # React (Vite) frontend
  server/   # Express backend (LLM + file extraction)
  README.md
```

## Diagrams

Architecture, upload, ask-question, speech, and data-flow diagrams are in [`docs/DIAGRAMS.md`](docs/DIAGRAMS.md).

## Setup

### 1. Prerequisites
- Node.js 18+ (tested with Node 24)
- A Groq API key: https://console.groq.com/keys

### 2. Configure the backend
```bash
cd server
npm install
copy .env.example .env
```
Edit `server/.env` and set your key:
```env
PORT=5000
GROQ_API_KEY=your_real_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

### 3. Install frontend deps
```bash
cd ../client
npm install
```

## Run (development)
Open **two terminals**.

**Terminal 1 — backend (http://localhost:5000):**
```bash
cd server
npm run dev
```

**Terminal 2 — frontend (http://localhost:5173):**
```bash
cd client
npm run dev
```

Then open http://localhost:5173 in your browser.

> The Vite dev server proxies `/api/*` to the backend, so the frontend talks to the backend without exposing your key.

## How to use
1. Upload a `.pdf` or `.txt` document.
2. Ask a question by typing, or click **Voice** to speak your question.
3. Read the answer in chat and/or click **Read aloud** (or enable **Auto-read answers**).
4. Use **Incognito** to avoid saving the conversation to history.

## API (backend)
- `GET /api/health` — health check
- `POST /api/upload` — multipart form field `file` (PDF/TXT). Returns `{ documentId, name, chars, preview }`.
- `POST /api/ask` — JSON `{ documentId, question, history, language }`. Returns `{ answer }`.

## Notes / limits
- Max upload size: 10 MB (configurable in `server/index.js`).
- Document context sent to the model is capped (to keep requests reliable). Very large docs are truncated for the prompt.
- In-memory document store: uploaded documents are kept in server memory (restart clears them). This is intentional for a simple hackathon demo.
- Speech recognition support depends on the browser (Chrome/Edge recommended).

## Security
- The Groq API key is loaded from `server/.env` on the backend only.
- The frontend never calls Groq directly; it calls `/api/*` on the backend.
