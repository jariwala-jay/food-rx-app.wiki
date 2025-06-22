This page provides a more detailed look into the core features of the Food Rx application.

### Authentication & Onboarding

The `auth` feature handles user sign-up and login. A key component is the multi-step registration process managed by `SignupProvider` and the `SignupPage`, which collects:
1.  **Basic Info**: Name, email, password, and profile photo.
2.  **Health Info**: Date of birth, sex, height, weight, and existing medical conditions.
3.  **Preferences**: Food allergies, activity level, and health goals.

Based on the collected data, the app assigns a `dietType` ('DASH' or 'MyPlate') to the user's profile.

### Pantry & Ingredient Management

The `pantry` feature allows users to manage their food inventory.

* **Categorization**: Items are split into "Food Pantry Items" (e.g., canned goods, grains) and "Other Pantry Items" (e.g., fresh produce, dairy).
* **Adding Items**: Users can select from a list of common ingredients for each category (`PantryCategoryPicker`) or search for specific items. The `PantryItemPickerProvider` uses `SpoonacularIngredientRepository` to fetch and autocomplete ingredients.
* **Data Models**: `PantryItem` stores item details, including quantity, unit, and expiration date, while `Ingredient` represents the food item's general information from Spoonacular.

### Recipe Generation

The `recipes` feature is the heart of the app, providing personalized meal ideas.

* **Generation Service**: `RecipeGenerationService` orchestrates the process. It takes user filters (`RecipeFilter`) and the current list of `pantryItems` to find suitable recipes.
* **API Integration**: It primarily uses the `complexSearch` endpoint from `SpoonacularRecipeRepository`, which sorts results by the minimum number of missing ingredients (`min-missing-ingredients`).
* **Logic**: The service enhances the results by cross-referencing with the user's pantry to determine `usedIngredientCount` and `missedIngredientCount`, which are displayed on the `RecipeCard`.

### Health Tracking

The `tracking` feature helps users monitor their nutritional intake against their dietary goals.

* **Trackers**: The `TrackerProvider` manages a list of `TrackerGoal` objects for daily and weekly targets. These are defined based on the user's assigned diet plan (MyPlate or DASH).
* **Backend Reset**: A critical piece of the architecture is the `tracker-reset` Google Cloud Function. This function runs on a schedule (daily and weekly) to archive the user's progress into the `tracker_progress` collection and reset the `currentValue` of their trackers to 0. This ensures that tracking starts fresh for each new period.
* **UI**: The `TrackerGrid` on the `HomePage` displays `TrackerCard` widgets for each goal, providing a quick visual summary of the user's progress.