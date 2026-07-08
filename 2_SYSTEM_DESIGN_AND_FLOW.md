# System Design and Program Flow
## Project: AIVI PRO (Artificial Intelligence Virtual Interviewer)

---

## 1. High-Level System Architecture

AIVI PRO is constructed on a modular, decoupled Architecture utilizing the **App Factory Pattern** and **Flask Blueprints**. The system is divided into four main layers:

```
┌────────────────────────────────────────────────────────┐
│                   Presentation Layer                   │
│         (Jinja2 Templates, Custom Glassmorphism,        │
│          JavaScript Interactivity, Audio Playback)     │
└───────────────────────────┬────────────────────────────┘
                            │ HTTP Request / Response
┌───────────────────────────▼────────────────────────────┐
│                    Application Layer                   │
│             (Flask App Blueprints: main, auth)         │
└───────────────────────────┬────────────────────────────┘
                            │ Python API / Calls
┌───────────────────────────▼────────────────────────────┐
│                  Business Services Layer                │
│    (ai_service, voice_service, video_service, resume)  │
└─────────────┬──────────────────────────────┬───────────┘
              │ ORM Actions                  │ API Requests
┌─────────────▼─────────────┐  ┌─────────────▼───────────┐
│     Persistence Layer     │  │       External AI       │
│  (SQLite & SQLAlchemy DB) │  │  (Gemini & Groq APIs)   │
└───────────────────────────┘  └─────────────────────────┘
```

---

## 2. Database Schema

The database is built on **SQLite** managed through **SQLAlchemy**. It tracks user credentials, interview sessions, and individual question-answer logs.

### 2.1 Entity Relationship Diagram (ERD) Model

```mermaid
erDiagram
    USER ||--o{ INTERVIEW : conducts
    INTERVIEW ||--|{ INTERVIEW_QUESTION : contains

    USER {
        int id PK
        string username
        string email
        string password
    }

    INTERVIEW {
        int id PK
        int user_id FK
        datetime date
        int score
        text feedback
        string skills
    }

    INTERVIEW_QUESTION {
        int id PK
        int interview_id FK
        text question_text
        text answer_text
    }
```

---

## 3. API Endpoints & Route Map

### 3.1 Authentication Blueprint (`routes/auth.py`)
*   `GET /register`: Serves the registration form page.
*   `POST /register`: Processes new user accounts, hashes passwords, and saves to database.
*   `GET /login`: Serves the user authentication page.
*   `POST /login`: Validates password hashes and logs user in.
*   `GET /logout`: Terminate user session.

### 3.2 Main Portal Blueprint (`routes/main.py`)
*   `GET /`: Directs users to login if unauthenticated, or redirects to dashboard.
*   `GET /dashboard`: Gathers active metrics (avg score, active skills) and history, rendering the workspace.
*   `GET /start`: Displays the resume upload dropzone.
*   `POST /upload`: Handles PDF file receipt, parsing, DB entries creation, and sends the user to the selected interview template.
*   `GET /live_interview/<int:interview_id>`: Initiates the real-time split-screen dashboard.
*   `GET /video_feed`: Streams webcam MJPEG frames with proctoring layers.
*   `POST /speak_question`: Receives text, writes a dynamic MP3 using Edge-TTS, and returns its URL.
*   `POST /listen_answer`: Opens microphone, records voice, processes transcribing, and yields textual translation.
*   `POST /submit/<int:interview_id>`: Gathers answer arrays, triggers AI grading, updates DB records, and directs to the results screen.
*   `GET /report/<int:interview_id>`: Serves the historical feedback report card.
*   `POST /delete_interview/<int:interview_id>`: Removes interview entries and dependent Q&As from the database.

---

## 4. System Flow Diagrams

### 4.1 End-to-End User Experience Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Flask Server
    participant DB as SQLite DB
    participant AI as Gemini/Groq API

    User->>App: Upload Resume & Select Mode
    App->>App: Extract Text & Identify Skills
    App->>AI: Generate Foundational Qs (based on Resume Text)
    AI-->>App: Return 5 Questions
    App->>DB: Save Interview Record & Questions
    App-->>User: Display Interview Page (Text or Live)
    
    rect rgb(240, 240, 240)
        note over User, App: Interview execution (Interactive Q&A loop)
    end
    
    User->>App: Submit Responses (or Quit)
    App->>AI: Perform Rigorous Grading (Strict Lead Engineer Persona)
    AI-->>App: Return Evaluation JSON (Score, Feedback)
    App->>DB: Commit Score & Feedback details
    App-->>User: Render Result Page (Scorecard & Summary)
```

### 4.2 Dual-AI Provider Integration Flow (High Availability)

```mermaid
graph TD
    A[Start AI Request] --> B{Try Gemini 1.5 Flash}
    B -- Success --> C[Return Response]
    B -- Exception / Rate Limit --> D[Log Warning to Console]
    D --> E{Try Groq Llama 3.3 Fallback}
    E -- Success --> F[Return Response]
    E -- Exception --> G[Return Execution Error String]
    C --> H[End]
    F --> H
    G --> H
```

### 4.3 Real-Time Visual Proctoring Flow

```mermaid
graph TD
    Start[Capture Frame from Camera] --> Gray[Convert to Grayscale & Apply Gaussian Blur]
    Gray --> Check{Is First Frame?}
    Check -- Yes --> Save[Set as baseline/last_frame] --> Next[Return original frame]
    Check -- No --> Diff[Calculate absolute difference from last_frame]
    Diff --> Thresh[Apply Binary Thresholding & Dilate]
    Thresh --> Contour[Find Contours / Areas of difference]
    Contour --> Loop{Is Contour Area > 500 px?}
    Loop -- Yes --> Box[Draw Bounding Box on Frame] --> Text[Add Warning: Movement Detected]
    Loop -- No --> NextFrame[Process next frame]
    Box --> Update[Set current frame as last_frame]
    NextFrame --> Update
    Update --> Next
```

---

## 5. Technical Solutions to Core Challenges

### 5.1 Stricter Evaluation & Grading Realism
*   **Challenge**: Standard LLM integrations often default to high average scores (e.g., 70-80%) regardless of answer quality, making evaluations useless for job readiness assessments.
*   **Solution**:
    1.  *Persona Enforcement*: The prompt configures the AI as a critical "Lead Engineer" rather than a helpful helper.
    2.  *Hard Boundaries*: The instructions strictly restrict grades: incorrect/empty answers are rated 0, vague/short inputs are capped at 30.
    3.  *Safe Parsing*: The backend parses the raw output via regex to capture specific JSON blocks. If parsing fails entirely, the score falls back to **0** instead of a passing grade.

### 5.2 Dynamic Voice Interaction Synchronization
*   **Challenge**: Web-based speech-to-text and text-to-speech elements can cause page-freeze or async block mismatches.
*   **Solution**:
    1.  *Segmented REST API*: Audio playback is driven by a Javascript loop fetching transient files. Questions are spoken sequentially, and the voice recorder acts *only* when the audio player fires the `onended` event.
    2.  *Dynamic Audio Garbage Collection*: System audio files are named with unique timestamps (`q_TIMESTAMP.mp3`) and placed in dynamic subdirectories, preventing file collisions.
