This page provides a more detailed look into the core features of the MyFoodRx application.

## Authentication & Onboarding

The `auth` feature handles user sign-up and login. A key component is the multi-step registration process managed by `SignupProvider` and the `SignupPage`, which collects:

1. Basic Info: Name, email, password, and profile photo.
2. Health Info: Date of birth, sex, height, weight, and existing medical conditions.
3. Preferences: Food allergies, activity level, and health goals.

Based on the collected data, the app assigns a diet plan (Diabetes Plate, DASH, or MyPlate) to the user's profile using a deterministic matrix in `diet_assignment_matrix.json`.

## Pantry & Ingredient Management

The `pantry` feature allows users to manage their food inventory.

* **Categorization**: Items are split into "Food Pantry Items" (e.g., canned goods, grains) and "Other Pantry Items" (e.g., fresh produce, dairy).
* **Adding Items**: Users can select from a list of common ingredients for each category (`PantryCategoryPicker`) or search for specific items. The `PantryItemPickerProvider` uses `SpoonacularIngredientRepository` to fetch and autocomplete ingredients.
* **Data Models**: `PantryItem` stores item details, including quantity, unit, and expiration date, while `Ingredient` represents the food item's general information from Spoonacular.

## Recipe Generation

The `recipes` feature provides personalized meal ideas.

* **Generation Service**: `RecipeGenerationService` orchestrates the process. It takes user filters (`RecipeFilter`) and the current list of `pantryItems` to find suitable recipes.
* **API Integration**: It primarily uses the `complexSearch` endpoint from `SpoonacularRecipeRepository`, sorting results by the minimum number of missing ingredients (`min-missing-ingredients`).
* **Logic**: The service enhances results by cross-referencing with the user's pantry to determine `usedIngredientCount` and `missedIngredientCount`, displayed on the `RecipeCard`.
* **Diet Constraints**: `DietConstraintsService` applies plan-specific filters (sodium limits, glycemic index) to ensure recipes match the user's assigned diet plan.

## RAG Nutrition Chatbot

The `chatbot` feature provides on-demand, personalized nutrition guidance.

* **Architecture**: Flutter UI (`ChatbotPage`) → `POST /chatbot/chat` (FastAPI) → `rag_service.py` (RAG pipeline) → Gemini + MongoDB.
* **Knowledge Base**: 61 curated nutrition documents across 8 categories — Sleep, Exercise, Hydration, Hypertension, Pre-Diabetes, Diabetes, Obesity, and General. Sourced from CDC, NIH, AHA, ADA, USDA, FDA, and Harvard T.H. Chan School of Public Health.
* **Three-Layer Safety Guard**:
    * Layer 1: Regex/rule-based classification — routes emergency, medical, and off-topic queries to fixed safe responses.
    * Layer 2: ChromaDB retrieval with cosine similarity gating and topic-aware thresholds.
    * Layer 3: Gemini generation under a hardened, plan-aware system prompt at a 2nd–3rd grade reading level.
* **Personalization**: Every response is conditioned on the user's resolved diet plan, conditions, pantry inventory, and bounded conversation history.
* **Vector Store**: ChromaDB persists 177 embeddings locally — no re-embedding on restart.

## Health Tracking

The `tracking` feature helps users monitor their nutritional intake against their dietary goals.

* **Trackers**: The `TrackerProvider` manages a list of `TrackerGoal` objects for daily and weekly targets, defined based on the user's assigned diet plan (MyPlate or DASH).
* **Backend Reset**: The `tracker-reset` Google Cloud Function runs on a schedule (daily and weekly) to archive the user's progress into the `tracker_progress` collection and reset `currentValue` to 0.
* **UI**: The `TrackerGrid` on the `HomePage` displays `TrackerCard` widgets for each goal, providing a quick visual summary of progress.