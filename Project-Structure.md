The project follows a feature-first architecture, organizing code by feature to enhance scalability and maintainability.

* `lib/`
    * `core/`: Shared code used across multiple features.
        * `auth/`: Biometric sign-in helpers.
        * `constants/`: App-wide constants (pantry categories, tour constants).
        * `models/`: Core data models (`UserModel`, `PantryItem`, `Ingredient`).
        * `services/`: Singleton services — API client, diet constraints, personalization, recipe scaling, nutrition content loader, pantry deduction, notifications, and more.
        * `utils/`: Utility helpers — colors, typography, logging, email validation.
        * `widgets/`: Shared UI widgets — form fields, cached images, zoomable assets.
    * `features/`: Individual app features, each with `controller`, `views`, `models`, `repositories`.
        * `auth/`: User authentication and multi-step signup.
        * `chatbot/`: RAG-powered nutrition chatbot UI — chat bubbles, suggestion chips, glossary highlighting (`rag_chatbot_service.dart` → FastAPI backend).
        * `education/`: Articles and educational content with bookmarking.
        * `home/`: Main landing page and daily tips.
        * `navigation/`: App shell with custom bottom navigation bar.
        * `notifications/`: Push notification views.
        * `pantry/`: Pantry and shopping list management.
        * `profile/`: User profile screen.
        * `recipes/`: Recipe discovery, generation, scaling, and details.
        * `tracking/`: Daily and weekly nutrition trackers.
    * `data/`: Global notifiers.
    * `main.dart`: App entry point — initializes providers and routing.
* `backend/`: FastAPI backend serving the RAG chatbot and app APIs.
    * `app/services/rag_service.py`: Full RAG pipeline — query classification, ChromaDB retrieval, Gemini generation.
    * `app/routers/chatbot.py`: POST `/chatbot/chat` endpoint and conversation flows.
    * `app/knowledge/food_knowledge.py`: 61-document, 8-category nutrition knowledge base.
    * `app/knowledge/chroma_db/`: Persistent ChromaDB vector store (177 chunk embeddings; gitignored, regenerated on first startup).
    * `evaluation/run_rag_eval.py`: LLM-as-judge RAG evaluation script — 40 questions, 8 categories (Groq scorer; same ChromaDB retrieval as production).
    * `evaluation/test_questions.json`: Held-out evaluation question set.
    * `evaluation/reports/`: Evaluation output JSON reports (gitignored).
    * `clear_rag_cache.py`: Clears ChromaDB vector store and MongoDB response cache.
    * `tests/`: Python unit tests (149 tests).
    * `Dockerfile`: Container definition for the backend.
    * `requirements.txt`: Python dependencies.
* `assets/`: Static assets — fonts, icons, images, nutrition JSON data.
* `test/unit/`: Flutter unit tests (134 passing, 11 skipped).
* `gcloud/functions/`: Google Cloud Functions.
    * `tracker-reset/`: Cron job to reset daily/weekly trackers in MongoDB.
    * `notification-scheduler/`: Scheduled notification delivery.
    * `notification-delivery/`: Push notification handler.
    * `admin-notification/`: Admin notification trigger.
* `docker-compose.yml`: Runs the backend with a persistent ChromaDB volume.
* `.env.example`: Environment variable template (copy to `.env` at repo root).
* `docs/XCODE_CLOUD.md`: Xcode Cloud CI setup guide.
* `android/`, `ios/`, `linux/`, `macos/`, `windows/`, `web/`: Platform-specific configuration files.