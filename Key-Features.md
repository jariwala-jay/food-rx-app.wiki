* User Authentication: Secure sign-up and login functionality (`/lib/features/auth/).
* Multi-Step Onboarding: A detailed user onboarding process to gather health information, preferences, and goals (`/lib/features/auth/views/signup/`).
* Personalized Diet Plans: The app recommends either the DASH or MyPlate diet based on the user's health conditions and goals (`/lib/features/auth/views/signup/diet_plan_step.dart`).
* Pantry Management: Users can add and track food items in their pantry, separated into "Food Pantry" and "Other" categories (`/lib/features/pantry/`).
* Smart Recipe Generation: Generates recipes based on the user's pantry items, dietary preferences, and health conditions, prioritizing items that are about to expire (`/lib/features/recipes/application/recipe_generation_service.dart`).
* Daily & Weekly Health Tracking: A dashboard to track daily and weekly nutritional goals (e.g., vegetable servings, water intake) (`/lib/features/tracking/`).
* Educational Content: A dedicated section for articles on nutrition and health, with bookmarking functionality (`/lib/features/education/`).
* AI Chatbot: A Dialogflow-powered chatbot to answer user questions about food and nutrition (`/lib/features/chatbot/`).