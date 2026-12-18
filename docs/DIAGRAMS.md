# DocuMind — Mermaid Diagrams

These diagrams describe the current implementation: React + Vite frontend, Express backend, `groq-sdk`, and browser LocalStorage.

> Mermaid renders natively on GitHub/GitLab. In VS Code, use a Markdown preview extension with Mermaid support.

---

## 1. High-level system architecture

```mermaid
flowchart LR
  User["User"]

  subgraph Browser["Browser - React SPA on port 5173"]
    UI["App.jsx<br/>DocuMind UI"]
    UploadUI["Upload zone<br/>PDF or TXT"]
    Composer["Composer<br/>text + mic"]
    Chat["Chat messages<br/>text + read aloud"]
    Speech["Web Speech API<br/>SpeechRecognition + SpeechSynthesis"]
    LS["LocalStorage<br/>documind_history"]
  end

  subgraph Server["Express backend on port 5000"]
    Routes["API routes<br/>/api/health<br/>/api/upload<br/>/api/ask"]
    Multer["Multer<br/>file validation + memory buffer"]
    Extract["Text extraction<br/>pdf-parse v2 / UTF-8 reader"]
    Store["In-memory document store<br/>documentId to text"]
    Prompt["Grounded prompt builder<br/>context + history + language"]
  end

  Groq["Groq API<br/>groq-sdk<br/>chat.completions"]
  Env[".env<br/>GROQ_API_KEY + GROQ_MODEL"]

  User --> UI
  UploadUI --> UI
  Composer --> UI
  UI --> Speech
  UI -- axios POST --> Routes
  Routes --> Multer
  Multer --> Extract
  Extract --> Store
  Routes --> Prompt
  Store --> Prompt
  Env --> Routes
  Prompt -- API key stays on server --> Groq
  Groq -- answer text --> Routes
  Routes -- JSON --> UI
  UI --> Chat
  UI --> LS
```

---

## 2. Upload and text extraction flow

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant UI as React UI
  participant API as Express /api/upload
  participant Multer as Multer
  participant Extractor as pdf-parse / TXT reader
  participant Store as documents Map

  User->>UI: Drop or select a PDF/TXT file
  UI->>UI: Validate extension (.pdf or .txt)
  UI->>API: axios POST /api/upload (multipart/form-data)
  API->>Multer: Parse single file, max 10MB
  Multer-->>API: file.buffer + metadata

  API->>Extractor: extractText(file)
  alt TXT file
    Extractor-->>API: UTF-8 decoded text
  else PDF file
    Extractor-->>API: PDFParse.getText()
  end

  API->>Store: Save documentId, name, text, chars, uploadedAt
  API-->>UI: documentId, name, chars, preview
  UI->>UI: setDoc(), clear messages, show ready status

  alt Extraction failed
    API-->>UI: JSON error
    UI->>UI: Show error banner and status
  end
```

---

## 3. Ask-question flow, including Groq and speech

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant UI as React UI
  participant Speech as Web Speech API
  participant API as Express /api/ask
  participant Store as documents Map
  participant Prompt as Prompt Builder
  participant Groq as Groq SDK
  participant Storage as LocalStorage

  User->>UI: Type question or click Voice
  opt Voice input
    UI->>Speech: Start SpeechRecognition with selected language
    Speech-->>UI: Transcript fills the question textarea
  end

  UI->>UI: Add user message, set asking=true
  UI->>API: axios POST /api/ask with documentId, question, history, language
  API->>Store: Look up full document text by documentId
  API->>Prompt: Build system rules + previous turns + user prompt
  Note over Prompt: Context capped at 30000 chars,<br/>history limited to last 6 turns
  Prompt-->>API: messages array
  API->>Groq: chat.completions.create(model, messages, temperature=0.2)
  Groq-->>API: Answer text

  alt Success
    API-->>UI: answer
    UI->>UI: Add assistant message, set asking=false
    UI->>Storage: Save conversation unless incognito
    opt Auto-read answers
      UI->>Speech: speechSynthesis.speak(answer, selected language)
    end
  else Error
    API-->>UI: JSON error with status
    UI->>UI: Show error banner + error assistant message
  end
```

---

## 4. Frontend UI composition and state

```mermaid
flowchart TD
  App["App.jsx"]

  subgraph Left["Left panel"]
    Upload["Upload zone"]
    Suggestions["Suggestion prompts"]
    History["History list"]
    Incognito["Incognito toggle"]
  end

  subgraph Main["Main panel"]
    Header["Chat header<br/>language, auto-read, clear"]
    Messages["Messages<br/>user + assistant + typing"]
    Composer["Composer<br/>textarea + voice + send"]
    Status["Status bar"]
  end

  App --> Left
  App --> Main
  Upload --> UploadState["doc<br/>uploading"]
  Suggestions --> QuestionState["question"]
  Composer --> QuestionState
  Composer --> AskState["asking"]
  History --> HistoryState["history<br/>activeHistoryId"]
  Incognito --> HistoryState
  Header --> Prefs["language<br/>autoSpeak"]
  Messages --> SpeechState["speakingMsgId<br/>isPaused"]
  Status --> ErrorState["error<br/>status"]
```

---

## 5. Spoken-answer playback states

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Speaking: speakText()
  Speaking --> Paused: togglePause()
  Paused --> Speaking: togglePause / resume()
  Speaking --> Idle: utterance.onend
  Speaking --> Idle: stopSpeaking()
  Paused --> Idle: stopSpeaking()
  Speaking --> Idle: utterance.onerror
```

---

## 6. Data and persistence model

```mermaid
erDiagram
  DOCUMENT {
    string documentId PK
    string name
    string text
    int chars
    string uploadedAt
  }

  MESSAGE {
    string id PK
    string role
    string content
    string at
    boolean isError
  }

  CONVERSATION {
    string id PK
    string title
    string createdAt
    string updatedAt
  }

  CONVERSATION ||--o{ MESSAGE : contains
  CONVERSATION }o--|| DOCUMENT : references
```

**Storage locations**

- `DOCUMENT` lives only in the Express server's in-memory `Map`; restarting the server clears it.
- `CONVERSATION` and its `MESSAGE` records are saved in browser LocalStorage under `documind_history`.
- When incognito mode is on, new conversations are not persisted.

---

## 7. Security boundary for the Groq API key

```mermaid
flowchart LR
  Client["Browser / React"]

  subgraph ServerBoundary["Trusted server boundary"]
    Express["Express server"]
    Env[".env<br/>GROQ_API_KEY"]
    SDK["groq-sdk"]
  end

  Groq["Groq API"]

  Client -- question and documentId only --> Express
  Env -- loaded at startup --> Express
  Express --> SDK
  SDK --> Groq
  Client -. never receives the key .-> Groq
```
