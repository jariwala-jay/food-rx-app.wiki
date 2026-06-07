Welcome to the official wiki for the **MyFoodRx Flutter Application**.

MyFoodRx is a comprehensive mobile application designed to provide personalized nutritional guidance for food-insecure adults living with chronic conditions such as diabetes, hypertension, and obesity. It helps users manage their health through tailored diet plans, recipe generation, pantry tracking, and educational content. The app is built with Flutter and leverages a backend stack that includes MongoDB, Spoonacular for food data, and a RAG chatbot powered by Gemini embeddings and ChromaDB.

This wiki serves as a central hub for developers to understand the project's architecture, features, and setup process.

## Key Features

* **User Authentication**: Secure sign-up and login functionality.
* **Multi-Step Onboarding**: A detailed user onboarding process to gather health information, preferences, and goals.
* **Personalized Diet Plans**: The app recommends a Diabetes Plate, DASH, or MyPlate diet based on the user's health conditions and goals.
* **Pantry Management**: Users can add and track food items in their pantry, separated into "Food Pantry" and "Other" categories.
* **Smart Recipe Generation**: Generates recipes based on the user's pantry items, dietary preferences, and health conditions, prioritizing items that are about to expire.
* **Daily & Weekly Health Tracking**: A dashboard to track daily and weekly nutritional goals (e.g., vegetable servings, water intake).
* **Educational Content**: A dedicated section for articles on nutrition and health, with bookmarking functionality.
* **AI Chatbot**: A RAG-powered nutrition chatbot grounded in a curated 61-document knowledge base across 8 health categories. Built with Gemini embeddings, ChromaDB vector storage, and a three-layer safety guard for safe, plan-consistent nutrition guidance written at a 2nd–3rd grade reading level.