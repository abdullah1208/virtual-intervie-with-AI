# SDLC Lifecycle Documentation
## Project: AIVI PRO (Artificial Intelligence Virtual Interviewer)

---

## 1. SDLC Methodology Selection: Agile (Scrum)
The development of **AIVI PRO** utilizes the **Agile Software Development Life Cycle** to ensure flexibility, quick feedback integration, and high quality. The project was broken down into iterations (Sprints) focusing on core feature delivery:

*   **Sprint 1: Core Setup & Auth**: Creating application factory pattern, user models, database, registration, and login portals.
*   **Sprint 2: Resume Parser & AI Q-Gen**: Integrating PyPDF2 parser and Gemini/Groq question generation engines.
*   **Sprint 3: Interview Portals (Text & Live)**: Constructing text interviews, integrating Edge-TTS and Speech-to-Text scripts.
*   **Sprint 4: Computer Vision Proctoring**: Coding the OpenCV frame differentiator and overlaying motion bounding boxes.
*   **Sprint 5: Rigorous Evaluator & History**: Building the Lead Engineer grading persona, report card generator, and database deletion routines.

---

## 2. Phase-by-Phase Execution Details

```
  ┌─────────────────────────────────────────────────────────────┐
  │ 1. Planning & Analysis   ─►   2. System Design              │
  ├─────────────────────────────────────────────────────────────┤
  │ 3. Development           ─►   4. Integration & Testing      │
  ├─────────────────────────────────────────────────────────────┤
  │ 5. Deployment            ─►   6. Maintenance                │
  └─────────────────────────────────────────────────────────────┘
```

### Phase 1: Planning and Requirement Analysis
*   **Feasibility Study**: Explored feasibility of browser-controlled microphone and camera integrations via a Flask backend. Determined that backend-driven MJPEG and local pyaudio-based speech capturing are highly compatible with lightweight local execution.
*   **Resource Mapping**: Designated Google Gemini as the cost-efficient primary generator, and Groq's high-speed endpoint (Llama 3.3 70B) as a redundant failover to prevent rate limits or outages during evaluations.
*   **Output Scope**: Defined the bounds of a "Major Project" for university review: secure storage of history, visual movement tracking, spoken responses, and realistic strict assessment reports.

### Phase 2: System Design
*   **Modular Architecture**: Implemented the **App Factory Pattern** (`create_app()` in `app_factory.py`) to prevent global variable namespace conflicts and allow scaling database engines or blueprint configurations easily.
*   **Database Schema**: Designed three normalized relational entities (`User`, `Interview`, and `InterviewQuestion`) in `models.py` with foreign keys and cascade deletions.
*   **Service Decoupling**: Decoupled system components into isolated files in the `services/` directory:
    *   `ai_service.py` handles direct LLM network calls.
    *   `resume_service.py` manages text parsing and extraction.
    *   `video_service.py` deals with OpenCV operations.
    *   `voice_service.py` performs audio writing and listening.

### Phase 3: Development and Implementation
*   **Authentication & Hashing**: Used `Flask-Bcrypt` for robust passwords encryption. Login sessions are managed securely in browser cookies.
*   **Advanced Prompt Engineering**: Structured prompt guidelines for the grading LLM utilizing JSON output templates, avoiding free-form conversational prefixes to ensure database parsing robustness.
*   **Proctoring Engine**: Programmed frame-to-frame diffing. By subtracting pixel values of subsequent blurred frames and analyzing contour areas, noise is ignored while significant candidate movement is flagged.
*   **TTS / STT Loop**:
    1.  Microsoft Edge-TTS writes a distinct `.mp3` containing the interview question text.
    2.  Front-end javascript reads this file and fires the audio block.
    3.  On termination of audio, javascript calls `/listen_answer` to capture voice answers.
    4.  The system uses Google Speech Recognition engine to convert vocal audio to a text string.

### Phase 4: Integration and Testing
The project implemented a multi-stage testing methodology:
1.  **Unit Testing**: Compiled test cases verifying individual helper modules (e.g. `resume_parser.py`, `utils.py`). Tested boundary values of skill matching algorithm.
2.  **Integration Testing**: Validated database commits during user sign-ups and interview generation sequences. Tested relationship constraints to ensure deleting an interview wipes associated questions.
3.  **System Testing**: Ran complete End-to-End trials:
    *   *Case A*: Empty or gibberish answers (e.g., "asdf") submitted. Result: AI grading returned 0% score and critical warnings (Expected Behavior).
    *   *Case B*: Camera active with physical movements. Result: Bounding box drawn, "Movement Detected" text rendered on screen (Expected Behavior).
4.  **Performance Testing**: Verified API response limits. If Gemini timed out, Groq immediately completed the evaluation task within 1.5 seconds.

### Phase 5: Deployment and Configuration
*   **Environment Isolation**: Sensitive credentials (`GEMINI_API_KEY`, `GROQ_API_KEY`) are stored in `.env` and locked out from version control systems using `.gitignore`.
*   **Dependency Locking**: Configured dependencies in `requirement.txt` (including `flask`, `flask-sqlalchemy`, `flask-bcrypt`, `flask-login`, `edge-tts`, `SpeechRecognition`, `opencv-python`, `pyaudio`, `google-generativeai`, `groq`, `PyPDF2`, `scikit-learn`).
*   **Local Setup Deployment**:
    1.  Cloning repository.
    2.  Initializing Python virtual environment.
    3.  Installing locked requirements.
    4.  Setting `.env` keys.
    5.  Running Flask server on default host (`127.0.0.1:5000`).

### Phase 6: Maintenance and Operations
*   **Error Monitoring**: Added console logging for service failures (Gemini, Groq, PyPDF2).
*   **Asset Management**: Implemented auto-generation folders (`uploads/` and `static/audio/`) with validation checking to prevent filesystem directory errors during initialization.
*   **Scale Upgrades**: Future iterations will migrate from SQLite to PostgreSQL for multi-user cloud hosting, and replace pyaudio with HTML5 Web Audio API to support client-side recording without local microphone drivers.
