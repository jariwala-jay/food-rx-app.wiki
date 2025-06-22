The Food Rx application relies on several external services and a serverless backend component to deliver its features.

### Spoonacular API

* **Purpose**: Used as the primary source for recipe data, ingredient information, and nutritional analysis.
* **Integration**: The `SpoonacularRecipeRepository` and `SpoonacularIngredientRepository` handle all API calls.
* **Key Endpoint**: The app heavily uses the `complexSearch` endpoint to find recipes based on a complex set of filters, including diet, intolerances, and available pantry ingredients. The results are sorted by `min-missing-ingredients` to prioritize recipes the user can make.

### MongoDB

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

### Google Cloud Function: `tracker-reset`

* **Location**: `gcloud/functions/tracker-reset/index.js`
* **Purpose**: This is a crucial serverless function designed to be triggered by a Cloud Scheduler (cron job). It performs two main tasks:
    1.  **Reset Trackers**: At the end of each day (for daily goals) and week (for weekly goals), it resets the `currentValue` of `user_trackers` back to zero for all users.
    2.  **Archive Progress**: Before resetting, it takes a snapshot of the completed day's/week's progress and saves it to the `tracker_progress` collection for historical analysis.
* **Trigger**: Intended to be triggered by two separate Pub/Sub topics: `daily-tracker-reset-topic` and `weekly-tracker-reset-topic`.

### Dialogflow

* **Purpose**: Powers the intelligent chatbot feature.
* **Integration**: The `DialogflowService` (`lib/features/chatbot/services/dialogflow_service.dart`) handles the communication. It sends user messages to the Dialogflow agent and processes the intent-based responses. Authentication is handled via a service account JSON key.