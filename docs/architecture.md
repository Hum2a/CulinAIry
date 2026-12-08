# Architecture

CulinAIry is two Node projects in one repository.

```
client/   Create React App (React 18)
server/   Express API
```

The browser talks to Firebase directly for accounts and saved recipes, and to the Express API for recipe text and meal-plan assembly.

## Client routes

Routing uses `HashRouter` (`client/src/App.js`), so paths look like `/#/meal-planner`.

| Path | Page | Auth |
| --- | --- | --- |
| `/` | Ingredient form and generated recipe | Public |
| `/about` | Short project description | Public |
| `/login` | Email/password and Google sign-in, plus registration | Public |
| `/profile` | Display name stored on the user document | Signed in |
| `/saved-recipes` | Recipes stored for the current user | Signed in |
| `/meal-planner` | Plan built from saved recipes | Signed in |
| anything else | 404 page | Public |

`ProtectedRoute` sends anonymous visitors to `/login`.

## Recipe generation

`InputForm` posts JSON to `POST /api/recipes/generate`:

```json
{
  "ingredients": ["eggs", "rice"],
  "preferences": { "diet": "vegetarian", "customDiet": "" }
}
```

`recipeController` checks that `ingredients` is a non-empty array, builds a prompt, and calls the OpenAI Chat Completions API with model `gpt-4` (`max_tokens` 300). The response body is `{ "recipe": "<text>" }`.

Saving is not an API call. When a user is signed in, the client writes the recipe text to Firestore at `users/{uid}/savedRecipes/{timestamp}`.

## Saved recipes and meal plans

The saved-recipes page reads that Firestore collection in the browser.

The meal planner loads the same recipes through the API:

- `GET /api/recipes/saved/:uid` reads `users/{uid}/savedRecipes` with the Firebase Admin SDK and returns `{ recipes: [...] }`.
- `POST /api/meal-planner/generate` accepts `{ savedRecipes, mealsPerDay, days }` and fills each day by picking recipes at random. It does not call OpenAI.

`saveRecipe` is imported in `server/src/routes/recipes.js` but is not exported by the storage controller and is not registered as a route. Persistence of new recipes is the Firestore write in the client.

## Firebase modules on the server

Two Admin setup files exist:

- `server/src/firebase/firebaseAdmin.js` is what `server.js` and the storage controller load. It initialises Admin from a service-account JSON file on the machine.
- `server/src/configs/firebaseConfig.js` is an alternate that uses application default credentials and `FIREBASE_PROJECT_ID`. Nothing in the request path imports it.

`server/src/models/db.js` creates a PostgreSQL pool from `DATABASE_URL`. No route imports that pool, so a database is not required to run the current API.

`server/dataconnect/` and `server/dataconnect-generated/` are Firebase Data Connect scaffolding. The running client and API do not call that connector.

## API surface

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/recipes/generate` | Generate recipe text with OpenAI |
| `GET` | `/api/recipes/saved/:uid` | List a user's saved recipes from Firestore |
| `POST` | `/api/meal-planner/generate` | Build a random plan from the recipes in the body |

There is no health-check route. CORS is open (`cors()` with defaults). The server listens on `PORT` or 5000, on the default interface Express binds.
