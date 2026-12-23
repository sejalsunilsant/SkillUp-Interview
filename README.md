<div align="center">

# 🎯 SkillUp Interview

**An AI-powered mock interview coach with adaptive questioning, browser-side facial emotion analysis, animated HR avatar, and holistic performance reviews.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq_API-F55036?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Embeddings-Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Deploy-Docker_%26_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## ✨ Why SkillUp Interview?

Most mock-interview tools just throw static prompts at a chat box. **SkillUp Interview** simulates a structured, end-to-end interview room:

- 🧠 **4-Stage Adaptive Interview Engine** — Progresses naturally through **Introduction** (Q1–2) → **Resume Deep-Dive** (Q3–5) → **Technical** (Q6–8) → **Situational / HR** (Q9+), tailored to your job description, resume, and chosen difficulty (`easy`, `medium`, `hard`).
- 📄 **Lightweight Cloud RAG on Your Resume** — Splits your uploaded PDF/text resume into chunks and ranks relevance with **Gemini Cloud Embeddings** (`models/gemini-embedding-001`) + NumPy cosine similarity — keeping server memory lean without local PyTorch/TensorFlow models.
- 🎭 **Real-Time Facial Expression Tracking in the Browser** — Runs `face-api.js` (`tiny_face_detector`, `face_landmark_68`, `face_expression`) directly on the client to capture emotional stability and dominant expressions alongside your answers, saving server RAM.
- 🗣️ **Animated HR Assistant** — Features an interactive speaking/listening HR visual avatar (`Speaking.mp4` / `listening.png`) paired with speech-to-text interview capture.
- 📊 **Comprehensive Final Evaluation** — Synthesizes your full Q&A transcript, body-language/emotion summary, strengths, improvement areas, HR-expected ideal answers, a `/10` score, and a clear hiring recommendation (`Move Forward` / `Hold` / `Reject`).
- 💬 **Grounded HR Career Coach** — Built-in HR assistant (`/api/hr-chat`) answers coaching questions strictly using your stored interview scores, feedback history, and resume context.
- 🔥 **Streaks, Progress Analytics & Admin Portal** — Tracks daily practice limits and user streaks, visualizes session history, and includes a role-based admin approval dashboard.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["Browser UI\n(Avatar + face-api.js + Speech)"] -->|HTTPS| N["Nginx / Gunicorn"]
    N --> F["Flask App (app.py)"]
    F -->|Auth, History, Stateless State| DB[("MySQL\n(Aiven / Local)")]
    F -->|Generate & Evaluate| G["InterviewGenratSession\n(Services/Genrator.py)"]
    G -->|Chat Completions| GROQ["Groq API\n(openai/gpt-oss-20b)"]
    G -->|Resume Chunk Embeddings| GEM["Gemini API\n(gemini-embedding-001)"]
    G -->|Heavy Traffic Fallback| R[("Redis Queue")]
    R --> W["RQ Worker\n(Services/worker.py)"]
    W --> GROQ
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.11, Flask 3.1, Gunicorn, Flask-Compress, Flask-CORS |
| **LLM & Embeddings** | `langchain-groq` (`openai/gpt-oss-20b`), `langchain-google-genai` (`models/gemini-embedding-001`), NumPy cosine similarity |
| **Frontend** | HTML/Jinja2, Vanilla JS, `face-api.js`, `marked.min.js`, Phosphor Icons |
| **Database & Queue** | MySQL (`mysql-connector-python` connection pool + SSL support), Redis + RQ (`rq`) |
| **Resume Parsing & Auth** | `PyPDF2`, `bcrypt`, cookie sessions |
| **Observability** | `sentry-sdk` (Flask integration), `prometheus-flask-exporter` |
| **CI/CD & Hosting** | GitHub Actions (`flake8` + Docker Buildx), Docker Compose, Render |

---

## 📁 Project Structure

```text
SkillUp Interview/
├── app.py                      # Main Flask application, auth, interview & admin routes
├── database_con.py             # Pooled MySQL connection & persistence helpers
├── setup_db.py                 # Database & table initializer (supports SSL CA)
├── pre_download_models.py      # Build-time verification for Gemini cloud embeddings
├── requirements.txt            # Production Python dependencies
├── Dockerfile                  # Python 3.11-slim + Gunicorn container
├── docker-compose.yml          # Multi-container stack: web, worker, redis, nginx
├── Procfile                    # Process entry for PaaS deployments
├── Services/
│   ├── Genrator.py             # GroqChatService (semaphore + RQ) & InterviewGenratSession
│   ├── worker.py               # Redis RQ worker for heavy-traffic LLM fallback
│   └── promote_admin.py        # CLI script to promote a user to admin
├── templates/                  # Jinja2 pages (login, dashboard, interview, feedback, progress, chatbot, admin)
├── static/
│   ├── js/                     # Client logic, face-api.js, markdown rendering, charts/UI
│   ├── models/                 # Pre-packaged face-api.js expression & landmark weights
│   ├── images/                 # Avatar media (Speaking.mp4, listening.png, guides)
│   └── css/                    # Application stylesheets
└── .github/workflows/          # CI/CD pipeline (main.yml) & Render keep-alive (keep_alive.yml)
```

---

## 🚀 Getting Started

### 1. Prerequisites

- Python **3.11+** (or Docker & Docker Compose)
- **MySQL** database (local or managed cloud MySQL like Aiven)
- **Redis** (optional — if unavailable, `GroqChatService` gracefully falls back to local semaphore execution)
- API keys for **Groq** and **Google Gemini**

### 2. Environment Variables

Create a `.env` file in the project root:

```env
# AI Providers
groq_Api=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
# Optional model overrides:
# GROQ_MODEL=openai/gpt-oss-20b
# GEMINI_EMBEDDING_MODEL=models/gemini-embedding-001

# Flask Security
FLASK_SECRET_KEY=replace_with_a_strong_random_secret
FLASK_DEBUG=0
# FLASK_ENV=production
# ALLOWED_ORIGINS=https://your-domain.com

# MySQL Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_db_password
DB_NAME=interview_tracker
# DB_SSL_CA=/app/certs/ca.pem

# Redis & Monitoring (Optional)
REDIS_URL=redis://localhost:6379
# SENTRY_DSN=https://your_sentry_dsn
```

### 3. Run Locally

```bash
# Create & activate a virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate

# Install dependencies
pip install --no-cache-dir -r requirements.txt

# Initialize MySQL tables
python setup_db.py

# Start the Flask server (http://localhost:5000)
python app.py
```

*(Optional)* Start the background Redis worker in another terminal for overflow LLM jobs:

```bash
python Services/worker.py
```

### 4. Run with Docker Compose

Starts `web`, `worker`, `redis`, and `nginx` (port `80`):

```bash
docker compose up --build -d
```

To promote an existing user to admin:

```bash
python Services/promote_admin.py user@example.com
```

---

## 🔌 Key Routes

| Route | Method | Description |
| :--- | :--- | :--- |
| `/` | `GET` | Login & registration page |
| `/dashboard` | `GET` | Candidate home dashboard & streak status |
| `/interview` | `GET` | Live mock interview room with HR avatar & camera tracking |
| `/hr-questions` | `POST` | Generates the next stage-aware interview question |
| `/submit-answer` | `POST` | Saves candidate transcript and `face-api.js` posture/emotion metrics |
| `/finish-interview` | `POST` | Compiles final multi-question evaluation, score, and hiring decision |
| `/feedback/<session_id>` | `GET` | Detailed feedback & ideal HR answer review page |
| `/progress-dashboard` | `GET` | Historical scores and session review dashboard |
| `/api/hr-chat` | `POST` | Grounded AI HR coaching chat |
| `/api/profile/resume` | `GET` / `POST` | Fetch or upload candidate resume (PDF / text) |
| `/admin/dashboard` | `GET` | Admin metrics & pending admin-access approvals |
| `/health` | `GET` | Container / uptime health check endpoint |

---

## 🔄 CI/CD & Resilience

- **GitHub Actions ([main.yml](.github/workflows/main.yml))**: Runs `flake8` syntax/lint checks on `main`/`master` pushes and PRs, then builds and pushes the Docker image to GitHub Container Registry (`ghcr.io`).
- **Fallback Question Bank**: If an LLM call fails during an active interview, `InterviewGenratSession` automatically serves unasked questions from the `generated_questions` MySQL table or built-in difficulty defaults so the candidate's session never crashes mid-interview.
- **Stateless Session Recovery**: Active interview state is serialized to the `session_metadata` table on every turn, allowing multi-worker Gunicorn deployments to stay stateless.
