# 🦷 Dental Clinic Voice Assistant

## Overview

**Dental Clinic Voice Assistant** is an AI-powered FastAPI project that simulates a friendly voice assistant for managing dental appointments at SmileCare Dental Clinic. It enables patients to schedule, reschedule, cancel appointments, and ask questions about services, pricing, insurance, and preparation instructions using natural language.

The project was developed and maintained by **Amir Mahdi Asadi**, showcasing modern Python, FastAPI, and AI integration practices.

---

## Features

* **AI Chat Endpoint**: Handles user queries through `/chat/completions` with AI-powered conversation.
* **Appointments Management**: Create, check, reschedule, and cancel appointments seamlessly.
* **Available Slots**: Fetch real-time available slots for different dental services.
* **Streaming Responses**: Server-Sent Events (SSE) provide real-time output for a smoother user experience.
* **Extensible Architecture**: Easy to add new tools, services, and assistant behaviors.

---

## Architecture

The project follows a **modular structure** for maintainability and clarity:

```
project-root/
├─ api/
│  ├─ routes.py          # FastAPI routes (endpoints only)
│  ├─ chat_logic.py      # Handles chat requests and streaming logic
│  ├─ tool_handler.py    # Dispatches tool calls like appointments or slots
│  └─ utils.py           # Utility functions (e.g., loading clinic info)
├─ core/
│  └─ config.py          # MongoDB and OpenAI client configuration
├─ services/
│  └─ ...                # Appointment and slot management business logic
├─ clinic_info.txt       # Clinic information context for the AI
├─ main.py               # FastAPI application entrypoint
├─ requirements.txt      # Python dependencies
├─ .env.example          # Example environment variables
├─ .gitignore            # Ignored files
└─ README.md
```

The modular architecture was designed and implemented by **AmirMahdi Asadi**, enabling a clean separation between endpoints, AI logic, and business services.

---

## Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/voice-agent-project.git
cd voice-agent-project
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
MONGODB_URI=mongodb://localhost:27017
OPENAI_API_KEY=your-openai-api-key
```

> Note: If you don’t have an OpenAI API key, the project can still run, but AI-powered endpoints may return mock responses.

### 5. Run the Application

```bash
uvicorn main:app --reload
```

API is accessible at [http://127.0.0.1:8000/](http://127.0.0.1:8000).

---

## Usage

### Chat Completions

```
POST /chat/completions
```

**Request Body**: JSON with `messages`, `model`, `temperature`, `max_tokens`.

Example with `curl`:

```bash
curl -X POST "http://127.0.0.1:8000/chat/completions" \
-H "Content-Type: application/json" \
-d '{
  "model": "gpt-4o-mini",
  "messages": [{"role":"user","content":"I want to book a dental appointment tomorrow morning."}],
  "temperature": 0.2,
  "max_tokens": 500
}'
```

> SSE-compatible clients required for real-time streaming output.

---

## Development Notes

* **Async MongoDB (Motor)** ensures high concurrency.
* `lifespan` events handle startup tasks, like creating database indexes.
* `clinic_info.txt` provides AI context for natural responses.
* Tool handling, chat logic, and endpoints are **cleanly separated** for maintainability.
* Example: Tool calls like `check_user_appointments` or `get_available_slots` are dispatched through `tool_handler.py` by **Amir Mahdi Asadi**.

---

## Goals

* Provide a **friendly and calm AI assistant** for dental patients.
* Prevent duplicate bookings and make rescheduling seamless.
* Offer a real-time, AI-driven conversational experience with accurate appointment management.

