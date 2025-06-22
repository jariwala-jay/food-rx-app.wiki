The project follows a feature-first architecture, organizing code by feature to enhance scalability and maintainability.

* `lib/`
    * `core/`: Contains shared code used across multiple features.
        * `models/`: Core data models (e.g., `UserModel`, `PantryItem`).
        * `services/`: Singleton services for tasks like database connection (`MongoDBService`), unit conversion, and image caching.
        * `widgets/`: Common UI widgets like custom form fields (`form_fields.dart`).
        * `constants/`: App-wide constants, such as pantry categories.
    * `features/`: Contains the individual features of the app, each with its own `controller`, `views`, `models`, and `repositories`.
        * `auth/`: User authentication and multi-step signup.
        * `chatbot/`: Dialogflow integration.
        * `education/`: Articles and educational content.
        * `home/`: The main landing page, including daily tips.
        * `navigation/`: The main app shell with the custom bottom navigation bar.
        * `pantry/`: Pantry and shopping list management.
        * `profile/`: User profile screen.
        * `recipes/`: Recipe discovery, generation, and details.
        * `tracking/`: Daily and weekly nutrition trackers.
    * `data/`: Global notifiers and data sources.
    * `main.dart`: The main entry point of the application, responsible for initializing providers and setting up routing.
* `assets/`: Static assets like images, icons, fonts, and the Dialogflow auth key.
* `gcloud/`: Contains backend code, specifically Google Cloud Functions.
    * `functions/tracker-reset/`: A Node.js function (`index.js`) designed to be deployed as a cron job. It connects to MongoDB to reset daily/weekly trackers and archive progress.
* `android/`, `ios/`, `linux/`, `macos/`, `windows/`, `web/`: Platform-specific configuration files.