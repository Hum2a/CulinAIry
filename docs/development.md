# Development

## Prerequisites

- Node.js 18 or newer, and npm
- An OpenAI API key (recipe generation)
- A Firebase project with Authentication (Email/Password and Google) and Cloud Firestore
- A Firebase Admin service-account JSON for the API's saved-recipe endpoint

PostgreSQL is not used by the routes that ship today. `server/src/models/db.js` can open a pool if `DATABASE_URL` is set, and nothing calls it.

## Install

From the repository root:

```bash
cd server && npm install
cd ../client && npm install
```

## Environment

Create `server/.env` (gitignored):

```
PORT=5000
OPENAI_API_KEY=your_openai_api_key
```

`OPENAI_API_KEY` is read by `server/src/configs/openaiConfig.js`.

The file `server/src/firebase/firebaseAdmin.js` loads a service-account JSON from a fixed path on the host (the path used in deployment). For local API calls to `GET /api/recipes/saved/:uid`, point that file at a service-account JSON you downloaded from Firebase, and keep the JSON out of git. `server/.gitignore` already ignores the service-account filename used in development notes.

`FIREBASE_PROJECT_ID` is only read by the unused `server/src/configs/firebaseConfig.js`. `DATABASE_URL` is only read by the unused Postgres pool.

Create `client/.env` (gitignored). Create React App inlines variables prefixed with `REACT_APP_` at build time:

```
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Copy the values from the Firebase console (Project settings → Your apps). `measurementId` is optional; Analytics is not initialised in `client/src/firebase.js`, but the field is passed through if you set it.

The client does not read `REACT_APP_API_URL`. Recipe and meal-plan requests are sent to `https://culinairy-server.onrender.com` from `InputForm.jsx` and `MealPlanner.jsx`. To use a local API, change those URLs in a development branch.

## Run

Two terminals:

```bash
# API
cd server
npm run dev
```

```bash
# UI
cd client
npm start
```

- UI: http://localhost:3000
- API: http://localhost:5000

Sign-in, profile, and saving a recipe work against Firebase from the browser even when the API is stopped. Generating a recipe and loading the meal planner need the API (and, for the meal planner, saved recipes).

## Scripts

### `client/`

| Script | Command | What it does |
| --- | --- | --- |
| start | `npm start` | Dev server on port 3000 with reload |
| build | `npm run build` | Production bundle in `client/build` |
| test | `npm test` | Jest via Create React App (`App.test.js` renders without crashing) |
| eject | `npm run eject` | Copies the CRA config into the project. One way; avoid it unless you intend to own the toolchain |

The stock Create React App notes remain in `client/README.md`.

### `server/`

| Script | Command | What it does |
| --- | --- | --- |
| dev | `npm run dev` | `nodemon server.js` |
| start | `npm start` | `node server.js` |
| test | `npm test` | Placeholder that prints an error and exits 1 |

`server/test-openai.js` is a manual OpenAI smoke script. It is not wired to `npm test`. Run it only with your own key in the environment, and do not commit output that contains account data.

## Layout

```
client/src/
  components/   Navbar, Footer, InputForm, RecipeDisplay, ProtectedRoute
  context/      AuthContext
  pages/        Home, About, Login, Profile, SavedRecipes, MealPlanner, NotFound
  styles/       Page CSS (Tailwind is also configured)
  firebase.js   Web SDK init from REACT_APP_* variables
server/
  server.js     Express app, CORS, JSON body parser, route mounts
  src/controllers   OpenAI recipe prompt; Firestore list; random meal plan
  src/routes        /api/recipes and /api/meal-planner
  src/firebase      Admin SDK bootstrap used at runtime
  src/configs       OpenAI client; alternate Admin init (not mounted)
  src/models        Unused PostgreSQL pool
```
