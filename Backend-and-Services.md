The MyFoodRx application relies on several external services and a serverless backend component to deliver its features.

## Spoonacular API

* **Purpose**: Used as the primary source for recipe data, ingredient information, and nutritional analysis.
* **Integration**: The `SpoonacularRecipeRepository` and `SpoonacularIngredientRepository` handle all API calls.
* **Key Endpoint**: The app heavily uses the `complexSearch` endpoint to find recipes based on a complex set of filters, including diet, intolerances, and available pantry ingredients. Results are sorted by `min-missing-ingredients` to prioritize recipes the user can make.

## MongoDB

* **Purpose**: Serves as the primary database for storing user data, saved recipes, educational content, pantry items, and health tracking information.
* **Service**: The `MongoDBService` is a singleton that manages the database connection and provides access to various collections.
* **Collections**:
    * `users`: Stores user profiles, credentials, and health data.
    * `pantry_items`: User's pantry inventory.
    * `saved_recipes`: Recipes bookmarked by users.
    * `cooked_recipes`: A log of recipes the user has cooked.
    * `educational_content`: Stores articles.
    * `user_trackers`: The current state of a user's daily and weekly trackers.
    * `tracker_progress`: An archive of historical tracker data, populated by the backend function.
    * `tips`: Stores the daily tips shown on the home page.
    * `rag_response_cache`: MongoDB-backed response cache for the RAG chatbot (keyed by query, plan, intent, and condition).
    * `conversation_state`: Stores guided conversation state for multi-turn chatbot flows.

## FastAPI Backend

* **Purpose**: Serves as the primary backend API between the Flutter app and MongoDB. Also hosts the RAG chatbot pipeline.
* **Key Routers**: `auth`, `chatbot`, `pantry`, `recipes`, `education`, `trackers`, `notifications`, `tips`.
* **RAG Service**: `rag_service.py` handles query classification, ChromaDB retrieval, Gemini embedding and generation, conversation state, and response caching.
* **Docs**: Available at `http://localhost:8000/docs` when running locally.

## Google Gemini

* **Purpose**: Powers the RAG chatbot — embeddings and text generation.
* **Embedding Model**: `models/gemini-embedding-001` — embeds knowledge chunks and user queries for cosine similarity retrieval.
* **Generation Models**: `gemini-2.5-flash` with fallbacks to `gemini-2.0-flash` and `gemini-2.0-flash-lite`.
* **Caching**: Embeddings are stored persistently in ChromaDB — Gemini embedding API is only called once on first startup.

## ChromaDB

* **Purpose**: Persistent vector store for the RAG chatbot knowledge base.
* **Storage**: `backend/app/knowledge/chroma_db/` (gitignored, regenerated on first startup).
* **Collection**: `myfoodrx_chunks` — 177 chunks from 61 documents across 8 health categories.
* **Benefit**: Eliminates cold-start re-embedding on every server restart, saving Gemini API quota.

## Google Cloud Functions

* **tracker-reset** (`gcloud/functions/tracker-reset/index.js`): Triggered by Cloud Scheduler. Resets `currentValue` of `user_trackers` to zero daily/weekly and archives progress to `tracker_progress`.
* **notification-scheduler**: Schedules push notifications for users.
* **notification-delivery**: Delivers push notifications via Firebase.
* **admin-notification**: Triggers admin-level notifications.
* **Triggers**: Pub/Sub topics — `daily-tracker-reset-topic` and `weekly-tracker-reset-topic`.