# CulinAIry

Where AI meets cuisine. Turn the ingredients you already have into a recipe, save the ones you like, and lay them out as a simple meal plan.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![Node.js 18+](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)](https://nodejs.org/)

CulinAIry is a small full-stack cooking assistant by [Humza Butt](https://github.com/Hum2a). The React app asks an Express API for recipe text from OpenAI, and stores accounts and saved recipes in Firebase.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [API](#api)
- [Deployment](#deployment)
- [Ideas](#ideas)
- [Contributing](#contributing)
- [Support](#support)
- [Security](#security)
- [Licence](#licence)
- [Contact](#contact)

## Features

- **Recipes from ingredients.** Submit a list of ingredients and optional diet notes. The API asks GPT-4 for steps and measurements.
- **Accounts.** Register or sign in with email and password, or with Google, through Firebase Authentication.
- **Saved recipes.** Signed-in users can store a generated recipe in Cloud Firestore and open it later.
- **Meal plans.** Pick how many days and meals per day. The API fills the grid by choosing at random from the recipes you have saved. This step does not call OpenAI.
- **Profile.** Update the display name stored on your user document.
- **Responsive layout.** Shared navbar and footer, with styles in CSS plus Tailwind.

Public pages are Home and About. Profile, saved recipes, and the meal planner require a signed-in user. Unknown paths render a 404 page. Navigation uses hash URLs (`/#/about`).

Screenshots are not included here. Generate one locally after `npm start` if you want images in a fork.

## Tech stack

| Area | Choices |
| --- | --- |
| UI | React 18, Create React App, React Router 7 (`HashRouter`), React Helmet |
| Components and style | Material UI, Tailwind CSS, React Icons, page-level CSS |
| HTTP | Axios |
| Accounts and data | Firebase Authentication and Cloud Firestore (web SDK in the client, Admin SDK for one API read) |
| API | Node.js, Express, CORS, dotenv |
| Recipes | OpenAI Node SDK, chat model `gpt-4` |

A PostgreSQL pool (`pg`) and a Firebase Data Connect package are in the server tree. Current pages and routes do not use them. See [docs/architecture.md](docs/architecture.md).

## Project structure

```
├── client/                 # React frontend
│   ├── public/             # Icons, manifest, index.html
│   ├── src/
│   │   ├── components/     # Navbar, footer, forms, route guard
│   │   ├── context/        # Auth context
│   │   ├── pages/          # Home, login, planner, saved recipes, profile
│   │   ├── styles/
│   │   ├── firebase.js     # Web SDK configuration
│   │   └── utils/          # Reserved for shared helpers (api.jsx is empty)
│   └── package.json
├── server/
│   ├── server.js           # Express entry
│   ├── src/
│   │   ├── controllers/    # Recipe, storage, meal plan
│   │   ├── routes/
│   │   ├── configs/        # OpenAI client
│   │   ├── firebase/       # Admin SDK used at runtime
│   │   └── models/         # Unused Postgres pool
│   ├── dataconnect/        # Unused Data Connect schema
│   └── package.json
└── docs/                   # Architecture, local development, deployment
```

## Getting started

### Prerequisites

- Node.js 18 or newer, and npm
- A Firebase project with Email/Password and Google sign-in, plus Firestore
- An OpenAI API key

### Install

```bash
git clone https://github.com/Hum2a/CulinAIry.git
cd CulinAIry
cd server && npm install
cd ../client && npm install
```

### Environment variables

Do not commit real values. Both `.env` files are gitignored.

**`server/.env`**

```
PORT=5000
OPENAI_API_KEY=your_openai_api_key
```

The saved-recipe API loads Firebase Admin from a service-account JSON on disk (`server/src/firebase/firebaseAdmin.js`). Place your own key where that file expects it, or adjust the path locally, and keep the JSON out of git. Details are in [docs/development.md](docs/development.md).

**`client/.env`**

```
REACT_APP_FIREBASE_API_KEY=your_firebase_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
REACT_APP_FIREBASE_PROJECT_ID=your_firebase_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
REACT_APP_FIREBASE_APP_ID=your_firebase_app_id
REACT_APP_FIREBASE_MEASUREMENT_ID=your_firebase_measurement_id
```

`REACT_APP_FIREBASE_MEASUREMENT_ID` may be left blank. Restart `npm start` after changing these; Create React App only reads them when the dev server starts.

Recipe requests in the client are hardcoded to `https://culinairy-server.onrender.com`. A local `npm run dev` server is not used until those URLs point at `http://localhost:5000`.

### Run

```bash
# terminal 1
cd server
npm run dev

# terminal 2
cd client
npm start
```

Open http://localhost:3000.

## Scripts

| Location | Command | Purpose |
| --- | --- | --- |
| `server/` | `npm run dev` | API with nodemon on port 5000 (or `PORT`) |
| `server/` | `npm start` | API with `node server.js` (use this in production) |
| `server/` | `npm test` | No tests yet; the script exits with an error |
| `client/` | `npm start` | Dev server at http://localhost:3000 |
| `client/` | `npm run build` | Static production build in `client/build` |
| `client/` | `npm test` | CRA test runner |

Create React App's own script notes live in [`client/README.md`](client/README.md).

## API

| Method | Path | Body or params | Result |
| --- | --- | --- | --- |
| `POST` | `/api/recipes/generate` | `{ ingredients: string[], preferences?: { diet, customDiet } }` | `{ recipe }` from GPT-4 |
| `GET` | `/api/recipes/saved/:uid` | Firebase user id | `{ recipes }` from Firestore |
| `POST` | `/api/meal-planner/generate` | `{ savedRecipes, mealsPerDay, days }` | `{ mealPlan }` as a random grid |

`ingredients` must be a non-empty array. Meal planning returns 400 when `savedRecipes` is missing or empty.

## Deployment

Build the client with the Firebase variables set in the environment, publish `client/build`, and run the API with `npm start`, `PORT`, `OPENAI_API_KEY`, and a mounted service-account file. [docs/deployment.md](docs/deployment.md) has the host layout. [docs/architecture.md](docs/architecture.md) describes request flow.

## Ideas

These are not implemented:

- Sharing a recipe with someone else
- Nutrition facts
- Stricter dietary filters than the free-text prompt
- A shopping list from a meal plan
- A native mobile app

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## Support

Setup help and where to ask questions: [SUPPORT.md](SUPPORT.md).

## Security

Report vulnerabilities privately. See [SECURITY.md](SECURITY.md).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — GitHub [@Hum2a](https://github.com/Hum2a) — repository [Hum2a/CulinAIry](https://github.com/Hum2a/CulinAIry).
