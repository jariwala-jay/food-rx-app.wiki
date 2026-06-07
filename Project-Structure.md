The project follows a feature-first architecture, organizing code by feature to enhance scalability and maintainability.

* `lib/`
    * `core/`: Shared code used across multiple features.
        * `auth/`: Biometric sign-in helpers.
        * `constants/`: App-wide constants (pantry categories, tour constants).
        * `models/`: Core data models (`UserModel`, `PantryItem`, `Ingredient`).
        * `services/`: Singleton services — API client, diet constraints, personalization, recipe scaling, nutrition content loader, pantry     
           deduction, notifications, and more.
        * `utils/`: Utility helpers — colors, typography, logging, email validation.
        * `widgets/`: Shared UI widgets — form fields, cached images, zoomable assets.
    * `features/`: Individual app features, each with `controller`, `views`, `models`, `repositories`.
        * `auth/`: User authentication and multi-step signup.
        * `chatbot/`: RAG-powered nutrition chatbot UI — chat bubbles, suggestion chips, glossary highlighting.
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
    * `app/routers/chatbot.py`: POST /chatbot/chat endpoint and conversation flows.
    * `app/knowledge/food_knowledge.py`: 61-document, 8-category nutrition knowledge base.
    * `evaluation/run_ragas.py`: RAGAS evaluation script — 40 questions, 8 categories.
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
* `docs/XCODE_CLOUD.md`: Xcode Cloud CI setup guide.
* `android/`, `ios/`, `linux/`, `macos/`, `windows/`, `web/`: Platform-specific configuration files.