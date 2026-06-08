This guide will walk you through setting up the MyFoodRx project on your local machine for development.

## Prerequisites

* An understanding of Flutter and Dart.
* Flutter SDK installed (version >=3.35.3 <4.0.0).
* An IDE like VS Code or Android Studio with the Flutter plugin.
* Python 3.10+ and pip3 (for the backend).
* Access to:
    * A MongoDB instance (Atlas or local)
    * A Spoonacular API key (`RAPID_API_KEY`)
    * A Google Gemini API key (`GEMINI_API_KEY`) — required for the RAG chatbot
    * A Groq API key (`GROQ_API_KEY`) — optional; only needed to run RAG evaluation

## 1. Clone the Repository

Clone the project to your local machine:

```bash
git clone https://github.com/jariwala-jay/food-rx-app.git
cd food-rx-app
```

## 2. Install Flutter Dependencies

Install the required Dart packages as defined in `pubspec.yaml`:

```bash
flutter pub get
```

## 3. Configure Environment Variables

The application uses environment variables to manage sensitive keys and configuration details.

1. Create a file named `.env` in the root directory of the project.
2. Copy the contents of `.env.example` and fill in the values:

```env
# Backend API
API_BASE_URL=http://127.0.0.1:8000        # local dev
# API_BASE_URL=http://10.0.2.2:8000       # Android emulator
# API_BASE_URL=http://localhost:8000       # iOS simulator

# MongoDB
MONGODB_URL="mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority"
SECRET_KEY=<your-secret-key-at-least-32-characters>

# API Keys
GEMINI_API_KEY="your-gemini-api-key"
GROQ_API_KEY="your-groq-api-key"       # optional — LLM-as-judge RAG evaluation only
RAPID_API_KEY="your-spoonacular-rapidapi-key"

# Email service
GMAIL_USER="your-gmail@gmail.com"
GMAIL_APP_PASSWORD="your-16-char-app-password"

# Feature flags
SHOW_SCALING_CONVERSION=false
MANDATORY_PLAN_VIDEO=false
```

> **Security Note**: The `.env` file is included in `.gitignore` and should never be committed to version control.

## 4. Backend Setup

Install Python dependencies and start the FastAPI backend:

```bash
cd backend
pip3 install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

On first startup, the RAG service embeds all 177 knowledge chunks and stores them in ChromaDB (`backend/app/knowledge/chroma_db/`). Subsequent startups load from ChromaDB instantly with no API calls.

API docs available at: `http://localhost:8000/docs`

## 5. Run the Application

With the backend running, start the Flutter app on a connected device or simulator:

```bash
flutter run
```

## 6. Run with Docker (optional)

To run the backend in a container with persistent ChromaDB storage:

```bash
docker-compose up --build    # first run — builds image and embeds chunks
docker-compose up            # subsequent runs — loads from ChromaDB volume
docker-compose down          # stop
docker-compose down -v       # stop and delete ChromaDB volume (forces re-embed)
```