# Software Requirements Specification (SRS)
## Project: AIVI PRO (Artificial Intelligence Virtual Interviewer)

---

## 1. Introduction

### 1.1 Purpose
The purpose of this document is to specify the complete functional and non-functional requirements for the **AIVI PRO (Artificial Intelligence Virtual Interviewer)** system. AIVI PRO is a multi-modal web application designed to automate, monitor, and assess technical interviews. It serves as a modern tool for candidates seeking realistic mock interviews and for academic or corporate entities seeking automated proctored technical evaluations.

### 1.2 Scope
AIVI PRO uses advanced Generative AI and Computer Vision to simulate an end-to-end interview experience. The software:
*   Allows users to register, log in securely, and view their historical performance dashboard.
*   Extracts skills from uploaded PDF resumes.
*   Generates customized, foundational questions relevant to the extracted skills.
*   Supports a hybrid execution model: a standard **Text-Based** mode and a **Live Video/Voice** mode.
*   Leverages real-time visual proctoring using computer vision to detect physical movement and candidate focus.
*   Uses speech-to-text (STT) and text-to-speech (TTS) engines for voice-driven conversations.
*   Performs highly critical, LLM-based technical answer evaluations, generating a rigorous final score and qualitative feedback.

### 1.3 Definitions, Acronyms, and Abbreviations
*   **SRS**: Software Requirements Specification
*   **SDLC**: Software Development Life Cycle
*   **TTS**: Text-to-Speech (Speech Synthesis)
*   **STT**: Speech-to-Text (Speech Recognition)
*   **CV**: Computer Vision (OpenCV)
*   **LLM**: Large Language Model (Gemini / Groq)
*   **Bcrypt**: A password-hashing function based on the Blowfish cipher.
*   **ORM**: Object-Relational Mapping (SQLAlchemy)

---

## 2. Overall Description

### 2.1 Product Perspective
AIVI PRO is a self-contained, lightweight Flask web application that acts as a mock technical interviewer. It integrates cloud-based AI models (Google Gemini and Groq Llama) with local OS hardware devices (Webcam and Microphone) via Python modules to deliver a comprehensive, proctored evaluation environment.

### 2.2 Product Functions
AIVI PRO provides the following key business features:
1.  **User Identity Management**: Registering new accounts and logging in securely.
2.  **Dashboard & Portfolio Trackers**: Reviewing historical evaluations, tracking average scores, viewing detailed performance reports, and deleting selected records.
3.  **Resume Processor**: Parsing PDF files to extract textual data and identifying pre-defined technical skills.
4.  **AI Question Generator**: Creating relevant, foundational interview questions based on the candidate's exact resume content.
5.  **Interactive Assessment Engines**:
    *   *Text Interview Interface*: Traditional Q&A text boxes.
    *   *Live Video & Voice Portal*: Real-time webcam stream with moving bounding boxes, Microsoft Edge-TTS voice playback for questions, and microphone audio-to-text transcription.
6.  **Visual Proctoring**: Analyzing video frames dynamically for movement alerts.
7.  **AI Evaluator**: A strict, senior-engineer persona evaluating candidate responses against technical facts and producing a JSON response containing an overall score and comprehensive feedback.

### 2.3 User Classes and Characteristics
*   **Candidates / Students**: Users preparing for technical job interviews. They require a user-friendly, responsive interface that simulates real interview conditions, tests their skills realistically, and gives constructive feedback.
*   **Evaluators / Administrators**: Academic or corporate supervisors looking at dashboard results to assess a candidate's readiness and examine their proctoring logs.

### 2.4 Design and Implementation Constraints
*   **Hardware Dependencies**: The application requires access to a local camera and microphone.
*   **API Limits**: The AI services rely on external endpoints (Gemini API & Groq API). A stable network connection is required.
*   **Database Constraints**: The app uses SQLite for local relational storage, suitable for single-user desktop deployments or prototype validation.

### 2.5 Assumptions and Dependencies
*   It is assumed that the candidate has a modern browser supporting media devices (webcam/microphone) and JavaScript.
*   The system assumes uploaded resumes are in valid PDF format containing readable digital text (non-scanned images).

---

## 3. System Features / Functional Requirements

### 3.1 User Authentication System
*   **FR-1.1**: The system shall allow users to register with a unique username, email address, and password.
*   **FR-1.2**: Passwords must be hashed using Bcrypt before saving to the database.
*   **FR-1.3**: The system shall validate user credentials on login and establish a secure session using Flask-Login.
*   **FR-1.4**: Unauthenticated users trying to access main routes (Dashboard, Start, Live, Submit, Reports) shall be redirected automatically to the login page.

### 3.2 Resume Parser & Skill Analyzer
*   **FR-2.1**: The system shall accept PDF file uploads representing candidate resumes.
*   **FR-2.2**: The system shall extract raw text from the uploaded PDF using PyPDF2.
*   **FR-2.3**: The system shall run a lookup scanner against a pre-defined DB of skills (e.g., Python, SQL, ML, React, Django) to identify key technical competencies.

### 3.3 Dynamic Question Generation
*   **FR-3.1**: The system shall pass the parsed resume text to the AI model to generate 5 to 7 foundational interview questions.
*   **FR-3.2**: The system shall direct the AI model to maintain an HR/Recruiter persona asking basic, relevant, and non-convoluted questions.
*   **FR-3.3**: The system shall fall back to generic, high-quality interview questions (e.g., "Tell me about yourself") if the AI generator fails.

### 3.4 Hybrid Interview System (Text vs. Live Video & Voice)
*   **FR-4.1**: Candidates shall select their preferred interview mode (Text vs. Live) before initiating the session.
*   **FR-4.2**: In **Text Mode**, the page shall render a card-based questionnaire with text areas for written answers.
*   **FR-4.3**: In **Live Mode**, the system shall open a split-pane layout rendering a live camera stream on one side and the Interviewer Console on the other.
*   **FR-4.4**: In **Live Mode**, the system shall synthesize the text of each question into audio using Edge-TTS and play it to the candidate.
*   **FR-4.5**: Once the question audio finishes, the system shall activate the microphone and capture the candidate's speech, converting it to text via SpeechRecognition.

### 3.5 Real-Time Visual Proctoring
*   **FR-5.1**: The system shall stream the webcam feed as an MJPEG multipart response from the backend.
*   **FR-5.2**: The proctoring system shall compare sequential frames in grayscale to identify structural changes (movements).
*   **FR-5.3**: Significant movements shall trigger green bounding boxes around moving areas and overlay a red "Movement Detected" warning onto the video feed.

### 3.6 Strict AI Evaluation & Grading
*   **FR-6.1**: On submission or premature termination, the system shall compile all Q&A pairs and submit them to the LLM.
*   **FR-6.2**: The evaluator shall act as a strict Lead Engineer, awarding low scores (e.g., 0) for invalid/empty responses and a maximum of 30/100 for vague answers.
*   **FR-6.3**: The evaluator shall respond in strict JSON structure consisting of `score` and `feedback`.
*   **FR-6.4**: If the evaluation fails, the system shall default the candidate's score to 0 to prevent grading inflation.

### 3.7 Mission Control Dashboard & Report Management
*   **FR-7.1**: The dashboard shall display metrics: Total Interviews, Average Score, and Active Skills.
*   **FR-7.2**: The dashboard shall render a chronological log of all historical sessions.
*   **FR-7.3**: The system shall allow users to open detailed reports for any session showing the full Q&A transcript and comprehensive qualitative reviews.
*   **FR-7.4**: The system shall allow users to delete any individual interview record from the database.

---

## 4. Non-Functional Requirements

### 4.1 Security
*   All user sessions must be managed with unique cryptographic cookies.
*   Database credentials and API secret keys must be loaded from external, git-ignored environmental files (`.env`).
*   Passwords must never be stored in plain text.

### 4.2 Performance & Responsiveness
*   Audio playback for Edge-TTS synthesis should start within 2 seconds of transition.
*   Webcam rendering should perform smoothly at a minimum of 15 frames per second on standard hardware.
*   Database read/write operations must complete in less than 100ms.

### 4.3 Usability & Design
*   The UI must implement custom Glassmorphism CSS styles, a unified dark theme, and standard Google Inter typography.
*   Buttons must provide distinct hover and click animations to indicate interactive state.
*   All forms must have validation prompts for missing inputs.

### 4.4 Reliability & Fallback
*   If the primary API (Gemini 1.5 Flash) encounters rate limits or errors, the system must seamlessly fall back to Groq Llama 3.3 (70B) without interrupting the user.
